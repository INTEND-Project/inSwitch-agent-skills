# inSwitch: temporary Dell cluster deployment

This chart installs the Helm release `inswitch`. It runs the EVS agent and
dashboard in one Pod on the master node. The application Service is `inswitch`,
and the optional VPN-facing Service is `inswitch-dashboard`. The agent gets the
OpenAI key from the existing `evs-uc-openai` Kubernetes Secret.

## 1. Build and push images

Run from the repository root. Choose a unique tag rather than relying on
`latest`. Set `PLATFORM` to the architecture of the target node (`linux/amd64`
for x86-64, or `linux/arm64` for ARM64); check `uname -m` on that node.
The base image is needed to build the EVS image locally; only the EVS agent and
dashboard images need to be pushed for this deployment. The Compose override
sets the build platform for both services.

```bash
export TAG=evs-uc-1
export PLATFORM=linux/amd64
docker login
docker compose -f docker-compose.yaml \
  -f evs-uc/build-platform.compose.yaml build agent
docker compose -f evs-uc/docker-compose.yaml \
  -f evs-uc/build-platform.compose.yaml build
docker compose -f evs-uc/docker-compose.yaml \
  -f evs-uc/build-platform.compose.yaml push
```

Use registry names you can push to and that the cluster can pull from; override
`agent.image` and `dashboard.image` at install time if they differ. For a private
registry, configure an image pull secret on the target namespace's ServiceAccount.

## 2. Prepare the master node

The chart's default `hostRoot` is `/home/ubuntu/inSwitch`. Put the three
directories directly under it on `intend-cluster01-master`:

```text
/home/ubuntu/inSwitch/workspace
/home/ubuntu/inSwitch/logs
/home/ubuntu/inSwitch/credentials
```

Copy the **contents** of `evs-uc/workspace`, `evs-uc/logs`, and
`evs-uc/credentials` into those respective directories. Do not leave them only
under `/home/ubuntu/inSwitch/evs-uc/` unless you set
`hostRoot=/home/ubuntu/inSwitch/evs-uc` during installation. All three
directories must exist. The Pod writes to `workspace` and `logs`, and mounts
`credentials` read only. Its `dell-cluster` kubeconfig must refer to
certificate/key files using paths valid inside `/credentials`.

Check the directories on the master node before installing:

```bash
for dir in workspace logs credentials; do
  test -d "/home/ubuntu/inSwitch/$dir" || echo "Missing: $dir"
done
```

Find the node's exact Kubernetes hostname label:

```bash
kubectl get nodes -L kubernetes.io/hostname
```

The `nodeName` Helm value must equal that label's value for the node containing
the copied directories. The chart tolerates the common control-plane and legacy
master `NoSchedule` taints. Check for additional taints if the Pod stays Pending.

## 3. Create the API key Secret

Run the remaining `kubectl` and `helm` commands from a machine with Dell
cluster access. It also needs a copy of `evs-uc/chart`; copy that directory to
the master node if that is where you run Helm. Set `KUBECONFIG` to a usable
client config if it is not already the current context.

Create the namespace first if it does not exist:

```bash
kubectl create namespace intend-infrastructure
```

Skip that command if the namespace already exists.

Create a local file containing just `OPENAI_API_KEY=<key>` (do not commit it),
then run:

```bash
kubectl -n intend-infrastructure create secret generic evs-uc-openai \
  --from-env-file=/path/to/openai.env
```

If you already have a suitable Secret, set `openaiSecretName` to its name. The
Secret must have a key named `OPENAI_API_KEY`.

## 4. Install

On the server, use the chart path that exists there. These tags match the
earlier deployment example; change either one if you pushed a different tag:

```bash
CHART=./chart
test -d "$CHART" || CHART=./evs-uc/chart
AGENT_TAG=evs-uc-1
DASHBOARD_TAG=evs-uc-2
HOST_ROOT=/home/ubuntu/inSwitch

helm template inswitch "$CHART" \
  --namespace intend-infrastructure \
  --set-string nodeName=intend-cluster01-master \
  --set-string hostRoot="$HOST_ROOT" \
  --set-string agent.tag="$AGENT_TAG" \
  --set-string dashboard.tag="$DASHBOARD_TAG" \
  --set service.dashboardNodePort.enabled=true \
  > /tmp/inswitch-rendered.yaml
```

If the folders are instead under `/home/ubuntu/inSwitch/evs-uc`, set
`HOST_ROOT=/home/ubuntu/inSwitch/evs-uc` before these commands. Once the template renders
successfully, remove the old release before starting `inswitch` so two agents
do not write the same trace database at once:

```bash
helm uninstall evs-uc -n intend-infrastructure --wait
helm upgrade --install inswitch "$CHART" \
  --namespace intend-infrastructure \
  --set-string nodeName=intend-cluster01-master \
  --set-string hostRoot="$HOST_ROOT" \
  --set-string agent.tag="$AGENT_TAG" \
  --set-string dashboard.tag="$DASHBOARD_TAG" \
  --set service.dashboardNodePort.enabled=true \
  --wait
```

The existing `evs-uc-openai` Secret and host directories stay in place. Check
the result with:

```bash
kubectl -n intend-infrastructure get pods -o wide
kubectl -n intend-infrastructure logs deploy/inswitch -c agent
```

## 5. Open the dashboard

From a laptop that has `kubectl` access to the Dell cluster:

```bash
kubectl -n intend-infrastructure port-forward svc/inswitch 8085:8085 8086:8086
```

Then open `http://localhost:8086`. Forward both ports if using the original
dashboard image, which calls `http://localhost:8085`. Keep the command running
while using the dashboard.

If `kubectl` access is only available on the master node, run the port-forward
there, then create an SSH tunnel from your laptop in another terminal:

```bash
ssh -L 8085:127.0.0.1:8085 -L 8086:127.0.0.1:8086 ubuntu@<master-address>
```

This deployment grants the agent access to the mounted kubeconfig and Helm
charts. Restrict access to the forwarded API and dashboard accordingly.

## VPN access without port forwarding

The initial dashboard image uses `http://localhost:8085` in browser code. To
open the dashboard at a VPN address, build a new dashboard image with a relative
API path. The bundled Nginx configuration forwards `/api/` to the agent in the
same Pod.

On the machine with Docker, from the repository root:

```bash
export TAG=evs-uc-2
export PLATFORM=linux/amd64
export VITE_API_BASE_URL=/api
docker compose -f evs-uc/docker-compose.yaml \
  -f evs-uc/build-platform.compose.yaml build dashboard
docker compose -f evs-uc/docker-compose.yaml \
  -f evs-uc/build-platform.compose.yaml push dashboard
```

Copy the updated chart directory to the server. After the `inswitch` release
exists, upgrade it while retaining its node and host path values:

```bash
helm upgrade inswitch "$CHART" -n intend-infrastructure \
  --reuse-values \
  --set-string dashboard.tag=evs-uc-2 \
  --set service.dashboardNodePort.enabled=true \
  --wait
```

The VPN Service is `inswitch-dashboard` on NodePort `32324`. Open
`http://<VPN-reachable-node-IP>:32324` in your browser. NodePort is available on
node addresses where cluster networking permits it; the VPN and firewall must
allow TCP 32324. The dashboard proxies requests to an agent with cluster
credentials, so allow access only to trusted VPN users.
