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
