Credentials to manage remotely expire after a week. This can be avoided by installing doctl, Digital Ocean's command line tool.

1. `snap install dolt`

1. If creating a new cluster, generate an auth token from the API section. If using an existing one, get the auth token from your sys admin.

1. Use `doctl auth init` to add the token.

1. Download the k8s config file, add to `~/.kube/config`

kubectl commands should no work.
