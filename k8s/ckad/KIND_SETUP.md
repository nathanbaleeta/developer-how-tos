## Setup a multi-node Kubernetes cluster in kind (Kubernetes in Docker)
By default, running kind create cluster only bootstraps a single-node cluster that acts as both the control-plane and worker. Here is the step-by-step guide to deploying a multi-node cluster.


### 1. Create a Configuration File

Create a file named `kind-config.yaml` on your machine. In this file, define your desired control-plane and worker nodes:
```
# kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```
**N.B:** You can add or remove - role: worker lines depending on how many worker nodes you want.


### 2. Provision the Cluster

Run the `kind create cluster` command, passing the configuration file using the `--config` flag. You can also give your cluster a custom name with the `--name` flag:
```
kind create cluster --name multi-node-cluster --config kind-config.yaml
```

### 3. Verify the Cluster

Once the provisioning is complete, verify that your multi-node topology is up and running using kubectl:
```
kubectl get nodes
```
**Expected output:**
```
NAME                                 STATUS   ROLES           AGE   VERSION
multi-node-cluster-control-plane     Ready    control-plane   1m    v1.32.2
multi-node-cluster-worker            Ready    <none>          1m    v1.32.2
multi-node-cluster-worker2           Ready    <none>          1m    v1.32.2
```


### 4. Cleaning Up

When you are done testing, you can tear down the cluster and all its associated container nodes with a single command:
```
kind delete cluster --name multi-node-cluster
```
