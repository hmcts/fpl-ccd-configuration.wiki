> alias k=kubectl

> az aks get-credentials --resource-group aat-00-rg --name aat-00-aks --subscription DCD-CFTAPPS-STG --overwrite (replace the values with the one you can connect to, can be found in Portal Azure Kubernets Service)

> k config set-context --current --namespace=family-public-law 

> k config use-context aat-00-aks (jump between contexts)

    k get pods 
    k get pods -n admin (can see flux pods) 
    k logs (pod name) (might require to add -n admin if you want different namespace) 
    k describe pod (pod name)
    k delete pod

> helm install / upgrade
> helm list 
> helm install --dry-run --debug fpl-case-service --generate-name -f fpl-case-service/values.yaml > output.yaml



