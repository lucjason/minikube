## Links

https://minikube.sigs.k8s.io/docs/start/?arch=%2Fmacos%2Farm64%2Fstable%2Fbinary+download

## Requirements for minikube

- 2 CPUs or more
- 2GB of free memory
- 20GB of free disk space
- Internet connection
- Container or virtual machine manager, such as Docker

## Steps

Install

```bash
brew install minikube
```

Start

```bash
minikube start
```

Open dashboard

```bash
minikube dashboard
```

Stop

```bash
minikube stop
```

Create a deployment and expose

```bash
kubectl create deployment hello-minikube --image=kicbase/echo-server:1.0
```
```bash
kubectl expose deployment hello-minikube --type=NodePort --port=8080
```

Show service

```bash
kubectl get services hello-minikube
```

Access service

```bash
minikube service hello-minikube
```

Get deployments

```bash
kubectl get deployments
```

Get pods

```bash
kubectl get pods
```

Get logs

```bash
kubectl logs hello-minikube-bbcb89c6c-dbvjf
```

Stop service

```bash
kubectl delete service hello-minikube
```

Delete deployment

```bash
kubectl delete deployment hello-minikube
```

Scale deployment

```bash
kubectl scale deployment hello-minikube --replicas=2
```


## Notes

- Container: kicbase/echo-server:1.0
- Pod: hello-minikube-bbcb89c6c-dbvjf
- Deployment: hello-minikube
- To make the Container accessible from outside the Kubernetes virtual network, you have to expose the Pod as a Kubernetes Service.

- Wenn du kubectl expose ... --type=NodePort nutzt, öffnet Kubernetes zwar einen Port im Cluster, aber nicht automatisch auf deinem Host-System (deinem PC).
- Der Befehl minikube service ... 1. Findet den NodePort, den Kubernetes vergeben hat 2. Öffnet deinen Webbrowser oder gibt eine URL aus, mit der du deinen Service direkt auf deinem lokalen Rechner aufrufen kannst.

## Glossary

- Kubernetes Pod: A group of one or more containers
- Kubernetes Deployment: A controller that manages a set of identical pods



