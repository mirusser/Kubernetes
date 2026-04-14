[YT  tutorial for beginners (me!)](https://www.youtube.com/watch?v=X48VuDVv0do) 
# Local setup with minikube
[minikube docs](https://minikube.sigs.k8s.io/docs/)

How to install minikube
```bash
sudo pacman -Syu minikube kubectl
```

How to start
```bash
minikube start --driver=docker
```

or 
```bash
minikube config set driver docker
minikube start
```

or start with custom resources set:
```bash
minikube start --cpus=4 --memory=12g --disk-size=40g
```

Check status:
```bash
minikube status
kubectl get nodes
kubectl get pods -A
```

You may need to check if  `docker` can run without sudo, if doesn't then:
```bash
sudo usermod -aG docker $USER
```

To stop:
```bash
minikube stop
```

To delete:
```bash
minikube delete
```

Assign external IP address to service:
```bash
minikube service <service_name>
```

Add ingres:
```bash
minikube addons enable ingress
```

get minikube ip:
```bash
minikube ip
```

**addons**
list all:
```bash
minikube addons list
```

example of enabling:
```bash
minikube addons enable metrics-server
```