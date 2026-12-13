# HashiCorp Vault Sandbox

Practise running a two-tier secrets hierarchy on one Linux host, with two 3-node Vault clusters on Docker Compose, each behind an HAProxy load balancer:

| Cluster | Unsealed by | Holds |
|---|---|---|
| **Foundation Vault** (`foundation-vault/`) | Unseal keys held by people | What it takes to rebuild everything else, including the Workload Vault's KMS credentials when it uses a cloud KMS |
| **Workload Vault** (`workload-vault/`) | A seal beside each node that answers Vault's transit API: [vault-seal-dev](https://github.com/zinrai/vault-seal-dev) (a key file, development only), or [SAKURA Cloud KMS](https://cloud.sakura.ad.jp/products/kms/) through [vault-seal-sakura-kms](https://github.com/zinrai/vault-seal-sakura-kms) | The secrets applications use. People hold its recovery keys |

```mermaid
flowchart TB
    people["Holders and operators"]

    subgraph foundation["Foundation Vault"]
        flb["HAProxy"] --> fnodes["3 nodes, Raft"]
    end

    subgraph workload["Workload Vault"]
        wlb["HAProxy"] --> wnodes["3 nodes, Raft"]
        wnodes -->|"transit API"| seal["seal beside each node"]
    end

    people -->|"vault CLI"| flb
    people -->|"unseal keys"| fnodes
    people -->|"vault CLI"| wlb
    people -->|"recovery keys"| wnodes
    fnodes -.->|"KMS credentials"| seal
    seal --> dev["vault-seal-dev: key file"]
    seal -.-> kms["SAKURA Cloud KMS"]
```

Keys reach the nodes through vault-ceremony; dashed lines apply only with SAKURA Cloud KMS, whose credentials an operator provisions from the Foundation Vault. The two clusters are on separate networks: the Workload Vault never reaches the Foundation Vault at runtime. How each part connects is in [docs/architecture.md](docs/architecture.md).

The ceremonies are run with [vault-ceremony](https://github.com/zinrai/vault-ceremony); everything else with the `vault` CLI. One shell plays every person: `pgp-personas decrypt --as <name>` is that person's own decryption, piped between two vault-ceremony commands, and `vault-ceremony status --as <name>` shows what they do next.

## Prerequisites

- Linux, with Docker and Docker Compose V2, and [mkcert](https://github.com/FiloSottile/mkcert) (`apt install mkcert`)
- For SAKURA Cloud KMS instead of the development seal: a KMS key, and an API key that can use it

## Start

Put the [vault-ceremony](https://github.com/zinrai/vault-ceremony/releases), [pgp-personas](https://github.com/zinrai/pgp-personas/releases) and [vault-seal-dev](https://github.com/zinrai/vault-seal-dev/releases) release binaries in `bin/` as `vault-ceremony`, `pgp-personas` and `vault-seal-dev`, and [vault-seal-sakura-kms](https://github.com/zinrai/vault-seal-sakura-kms/releases) as `vault-seal-sakura-kms` to use SAKURA Cloud KMS. Then take the `vault` CLI out of the image, and set up the shell:

```bash
$ docker run --rm --entrypoint cat hashicorp/vault:2.1.1 /bin/vault > bin/vault && chmod +x bin/vault
$ . sandbox/env.sh
```

### Foundation Vault

The people's keys, then from the cluster's CA in `ca/`, which mkcert makes the first time, each node's certificate for its own address and the load balancer's. vault-ceremony reads the CA as `ca/root.crt`.

```bash
$ cd foundation-vault && . ./env
$ for p in alice bob carol safe-hq safe-dc2; do pgp-personas person --name $p --pubkey pubkeys/$p.gpg; done
$ for n in 0 1 2; do d=tls/foundation-vault-$n; mkdir -p $d && mkcert -ecdsa -cert-file $d/server.crt -key-file $d/server.key 172.28.0.1$n 172.28.0.5 && chmod 0640 $d/server.key && cp ca/rootCA.pem $d/ca.crt; done
$ cp ca/rootCA.pem ca/root.crt
$ docker compose --profile foundation-vault up -d --wait
$ vault-ceremony init
$ for h in alice bob carol; do vault-ceremony key --as $h | pgp-personas decrypt --as $h | vault-ceremony unseal --node foundation-vault-0 --as $h; done
$ for h in alice bob carol; do vault-ceremony key --as $h | pgp-personas decrypt --as $h | vault-ceremony unseal --as $h; done
$ vault-ceremony initial-root-token --as alice | pgp-personas decrypt --as alice | vault-ceremony bootstrap --as alice
```

Log in as alice with their initial password:

```bash
$ pgp-personas decrypt --as alice < state/passwords/alice.asc
$ vault login -method=userpass username=alice
$ vault secrets enable -path=secret kv-v2
```

### Workload Vault

With the development seal, the Workload Vault needs nothing from the Foundation Vault, and can be stood up alone, as a Vault for [hashicorp-vault-lab](https://github.com/zinrai/hashicorp-vault-lab) to run on. Then skip the Foundation Vault, and start from the sandbox's directory, after `. sandbox/env.sh`:

```bash
$ cd workload-vault
```

Provision its seal. The development seal's key is made here, as a file:

```bash
$ cd ../workload-vault && . ./env
$ pgp-personas secret-key --name 'workload-vault development seal' --out seal-key/key.gpg
$ chmod 0640 seal-key/key.gpg
```

Or, with SAKURA Cloud KMS, store its credentials in the Foundation Vault, while still logged in there, and provision them from it: the credentials for the seals, and in `.env`, which Docker Compose reads, the seal to run and the key ID for the nodes.

```bash
$ vault kv put secret/platform/sakura-kms \
    access_token=<access token> access_token_secret=<secret> key_id=<KMS key resource ID>
$ kms() { vault kv get -field="$1" secret/platform/sakura-kms; }
$ (umask 077
   printf 'SAKURA_ACCESS_TOKEN=%s\nSAKURA_ACCESS_TOKEN_SECRET=%s\nSAKURA_KMS_KEY_ID=%s\n' \
     "$(kms access_token)" "$(kms access_token_secret)" "$(kms key_id)" > ../workload-vault/seal.env
   printf 'WORKLOAD_SEAL=vault-seal-sakura-kms\nWORKLOAD_SEAL_KEY_NAME=%s\n' "$(kms key_id)" > ../.env)
$ cd ../workload-vault && . ./env
```

Then start it, and initialize it. The seal unseals every node:

```bash
$ for p in alice bob carol safe-hq safe-dc2; do pgp-personas person --name $p --pubkey pubkeys/$p.gpg; done
$ for n in 0 1 2; do d=tls/workload-vault-$n; mkdir -p $d && mkcert -ecdsa -cert-file $d/server.crt -key-file $d/server.key 172.29.0.1$n 172.29.0.5 && chmod 0640 $d/server.key && cp ca/rootCA.pem $d/ca.crt; done
$ cp ca/rootCA.pem ca/root.crt
$ docker compose --profile workload-vault up -d --wait
$ vault-ceremony init
$ vault-ceremony initial-root-token --as alice | pgp-personas decrypt --as alice | vault-ceremony bootstrap --as alice
```

Log in as alice with their initial password:

```bash
$ pgp-personas decrypt --as alice < state/passwords/alice.asc
$ vault login -method=userpass username=alice
```

`cd <cluster> && . ./env` switches between the two clusters; log in again after switching.

### Applications

To put applications on the Workload Vault, clone [hashicorp-vault-lab](https://github.com/zinrai/hashicorp-vault-lab) here, set up the shell for it, and follow its README from there:

```bash
$ cd ../workload-vault && . ./env
$ vault login -method=userpass username=alice
$ export VAULT_NETWORK=hashicorp-vault-sandbox_workload-vault
$ cd ../hashicorp-vault-lab
```

## Practise

Failover, ceremonies, restore and the rest are in [docs/scenarios.md](docs/scenarios.md).

## Taking It to Production

To set up the same two tiers on Debian hosts, use [hashicorp-vault-ansible](https://github.com/zinrai/hashicorp-vault-ansible).

## License

This project is licensed under the [MIT License](./LICENSE).
