```
brew install kind

kind create cluster --config=config.yaml

kind get clusters

kubectl config use-context kind-demo-cluster

kind delete cluster --name=demo-cluster
```
