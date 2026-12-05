# arora-api

Create the `redis-auth` secret with:

```sh
kubectl create secret generic redis-auth -n <namespace> --from-literal=redis-password=<redis_password>
```

Create the `auth-keys` secret with:

```sh
kubectl create secret generic auth-keys -n <namespace> --from-file=private.key=private.key --from-file=public.key=public.key
```

Create the `roblox-auth` secret with:

```sh
kubectl create secret generic roblox-auth -n <namespace> --from-literal=api-key='<key>'
```

Create the `roblox-oauth` secret with:

```sh
kubectl create secret generic roblox-oauth -n <namespace> --from-literal=client-id='<id>' --from-literal=client-secret='<secret>' --from-literal=redirect-uri='<uri>'
```

Install/upgrade with:

```sh
helm upgrade --install --debug --atomic -f charts/arora-api/values.yaml -n <namespace> arora-api charts/arora-api --set=ingressHost=<url>
```

The initial installation has to be done with the migration job disabled, add `--set hooks.dbMigrate.enabled=false`.

The `config` ConfigMap overrides the application and cron config. Set the Roblox group ID per environment by adding `--set config.groupId=<group_id>` to the install/upgrade command (default `1018818`); every upgrade without it resets the group ID to the default. The rank lists (`config.skippedRanks` etc.) can be overridden the same way, and pods restart automatically when the config changes.

The CloudNativePG cluster `postgres-cnpg` generates its own credentials in the `postgres-cnpg-app` secret.
Get the username and password with:

```sh
kubectl get secret postgres-cnpg-app -n <namespace> -o jsonpath='{.data.username}' | base64 -d
kubectl get secret postgres-cnpg-app -n <namespace> -o jsonpath='{.data.password}' | base64 -d
```

Port forward to the PostgreSQL service using:

```sh
kubectl port-forward -n <namespace> svc/postgres-cnpg-rw <host_port>:5432
```

Database restore instructions can be found at the [`postgres-backup` documentation](https://github.com/guidojw/maia/tree/main/postgres-backup).
