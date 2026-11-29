# k3s bootstrap

## Control plane (one-time, manual)
The control plane cannot be rebuilt (scarce cx33 instance type, stable IP),
so it does not use cloud-init. tofu renders the install script instead:

```sh
tofu output -raw control_plane_bootstrap | ssh root@$(tofu output -raw control_plane_public_ipv4) bash
```

The rendered script:
- pins the hostname to the server name (required by the Hetzner CCM),
- writes `/etc/rancher/k3s/config.yaml` (embedded etcd via `cluster-init`,
  node IP `10.0.1.10` on the private network, external cloud provider for
  the CCM, secrets encryption, server + agent tokens, control-plane
  `NoSchedule` taint so app workloads stay on workers),
- installs the pinned k3s release, waits for the node to become Ready.

Tokens live in the encrypted OpenTofu state. The output is marked
sensitive; they are only rendered through `-raw`.

The API dials TLS over the public IP plus `var.k3s_api_domain` (--tls-san).

## Workers

Worker nodes are managed by OpenTofu, but the k3s agent bootstrap is run
manually: Hetzner `user_data` is ForceNew for existing servers, so changing it
would replace a node rather than rebuild it in place.

For `k3s-worker-2`, after the server has been rebuilt with Debian 12 and its
private network interface is attached:

```sh
tofu output -raw worker_2_bootstrap \
  | ssh root@$(tofu output -raw worker_2_public_ipv4) bash
```

The bootstrap joins the agent to `https://10.0.1.10:6443` using the agent
token, pins the hostname and node IP, and configures the Hetzner cloud
controller integration. Verify with `kubectl get nodes -o wide` and wait for
the CCM to set the provider ID before treating the node as ready.
