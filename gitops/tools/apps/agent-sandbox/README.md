# agent-sandbox

[kubernetes-sigs/agent-sandbox](https://github.com/kubernetes-sigs/agent-sandbox) —
Sandbox CRD + controller for isolated, stateful, singleton workloads (AI agent
runtimes). Pinned to **v1.0.12** (`v1beta1` only, no conversion webhook).

## Layout

- `upstream/sandbox-with-extensions.yaml` — verbatim release artifact: all four CRDs,
  namespace, RBAC, service and the controller Deployment with `--extensions`.
- `gvisor-runtimeclass.yaml` — `runsc` RuntimeClass, scheduled to homelab-04.
  Inert until the `siderolabs/gvisor` system extension is on that node.
- `sandboxes-namespace.yaml`, `python-sandbox-template.yaml` — a `sandboxes`
  namespace with a starter Python runtime SandboxTemplate pinned to homelab-04
  via `nodeSelector`.

## Upgrading

1. Download `sandbox-with-extensions.yaml` from the new release tag into `upstream/`,
   keeping the header comment.
2. `kubectl kustomize gitops/tools/apps/agent-sandbox | kubectl apply --dry-run=server -f -`

CRDs sync with `Replace=true` (kustomization patch).

## gVisor isolation

The `siderolabs/gvisor` system extension is installed on homelab-04 (via the
gpu Workers block in `cluster/talos/omni/phillips-homelab/template.yaml`;
extension changes there apply via `omnictl cluster template sync`, which
reboots the node). The `python` SandboxTemplate runs sandboxes under the
`gvisor` RuntimeClass. To verify a pod is actually sandboxed, `uname -r`
inside it reports gVisor's emulated kernel, not the Talos host kernel.
Keep GPU workloads on the `nvidia` RuntimeClass — gvisor and nvidia coexist
on the node but a single pod can't use both.

## Smoke test

```bash
kubectl -n agent-sandbox-system get pods
cat <<'EOF' | kubectl apply -f -
apiVersion: agents.x-k8s.io/v1beta1
kind: Sandbox
metadata:
  name: smoke
  namespace: sandboxes
spec:
  podTemplate:
    spec:
      nodeSelector:
        kubernetes.io/hostname: homelab-04
      containers:
      - name: shell
        image: busybox:1.36
        command: ["sh", "-c", "sleep infinity"]
EOF
kubectl -n sandboxes get sandbox smoke -o wide && kubectl -n sandboxes delete sandbox smoke
```
