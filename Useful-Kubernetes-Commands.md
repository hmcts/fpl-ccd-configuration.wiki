### Reduce typing:
```sh
alias k=kubectl
```

### Access different clusters using
```sh
az aks get-credentials --resource-group aat-00-rg --name aat-00-aks --subscription DCD-CFTAPPS-STG --overwrite
```
Replace the values with the one you can connect to, can be found in Portal Azure Kubernetes Service

### Setting the namespace of the current context
```sh
k config set-context --current --namespace=family-public-law
```

### Switching between contexts (clusters)
```sh
k config use-context CONTEXT
```

### Inspecting pods
```sh
k get pods
k get pods -n admin # can see flux pods
k logs POD_NAME # might require to add -n admin if you want different namespace
k describe pod # pod name
k delete pod
```

### Helm
```sh
helm {install|upgrade}
helm {uninstall|delete}
helm list
helm install --dry-run --debug fpl-case-service --generate-name -f fpl-case-service/values.yaml > output.yaml
```

### Useful tools
A [handy utility](https://github.com/ahmetb/kubectx) to make switching between namespaces and contexts easier

Kubernetes can be set up to be integrated with IntelliJ following [this guide](https://www.jetbrains.com/help/idea/kubernetes.html)