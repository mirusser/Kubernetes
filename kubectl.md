# kubectl - cli commands

Information about the nodes:
```bash
kubectl get nodes
```
## Pods

info about the pods:
```bash
kubectl get pod
```

more info about the pods:
```bash
kubectl get pod -o wide
```

watch pods:
```bash
kubectl get pods -w
```

get pods from all namespaces
```bash
kubectl get pods -A
```

get pods with label (key=label_name):
```shell
kubectl get pods -l <key>=<label_name>
```

---
## Services
info about services:
```bash
kubectl get services
```

Get information about the service:
```bash
kubectl describe service <service_name>
```

get pods with services:
```bash
k get pod,svc -n <namespace_name>
```

---
## Deployments
get info about deployments
```bash
kubectl get deployment
```

create deployment:
```bash
kubectl create deployment <name> --image=<image> [--dry-run] [options]
```

example
```bash
kubectl create deployment nginx-deployment --image=nginx
```

example with `dry-run`
```bash
kubectl create deployment hello-node --image=registry.k8s.io/e2e-test-images/agnhost:2.53 --namespace=test --dry-run=client -o yaml -- /agnhost netexec --http-port=8080

#output:
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: hello-node
  name: hello-node
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hello-node
  strategy: {}
  template:
    metadata:
      labels:
        app: hello-node
    spec:
      containers:
      - command:
        - /agnhost
        - netexec
        - --http-port=8080
        image: registry.k8s.io/e2e-test-images/agnhost:2.53
        name: agnhost
        resources: {}
status: {}
```

Edit deployment:
```bash
kubectl edit deployment nginx-deployment
```

Delete deployment:
```bash
kubectl delete deployment <deployment_name>
```

create/update deployment from configuration file
```bash
kubectl apply -f <file_name>.yaml
```

get actual status/result of a deployment
```bash
kubectl get deployment <service name> -o yaml
```

to file:
```bash
kubectl get deployment <service name> -o yaml > <file_name>.yaml
```

---
## ReplicaSet

list replica sets:
```bash
kubectl get rs
```

manually scale (set the number of replicas):
```bash
kubectl scale deployments/kubernetes-bootcamp --replicas=4
```

---
## config map

create config map:
```bash
kubectl create configmap <configmap_name> --from-literal=<key>=<value>
```

edit config map:
```shell
kubectl edit configmap <name_of_configmap>
```


---
## rollout

change image (update deployment)
```bash
kubectl set image deployments/<deployment_name> <deployment_name>=<new_image_name>
```

check rollout status:
```bash
kubectl rollout status deployment <deployment_name>
```

undo roll out (roll back):
```bash
kubectl rollout undo deployments <deployment_name>
```

---
## exec

Get into the terminal of the pod (open the interactive shell):
for bash:
```bash
kubectl exec -it <pod_name> -- /bin/bash
```

if bash is missing:
```bash
kubectl exec -it my-pod -- /bin/sh
```

Run one command and exit:
```bash
kubectl exec <pod_name> -- <command>
```

Examples:
```bash
kubectl exec my-pod -- ls /
kubectl exec my-pod -- printenv  
kubectl exec my-pod -- cat /etc/os-release
```

Check files, env vars, networking, and processes
Common practical uses:
```bash
kubectl exec my-pod -- env  
kubectl exec my-pod -- ps aux  
kubectl exec my-pod -- netstat -tulpn  
kubectl exec my-pod -- ls -la /usr/share/nginx/html  
kubectl exec my-pod -- cat /etc/hosts
```

---

Edit `kubectl` default editor:
```bash
export KUBE_EDITOR=nvim
```

Get logs:
```bash
kubectl logs <full_pod_name>
```

get all the components that are in cluster:
```bash
kubectl get all
```

base64 encoding:
```bash
echo -n 'actual_string_to_be_encoded' | base64
```

create namespace:
```bash
 kubectl create namespace my-namespace
```

---
## Context switching:

list contexts:
```bash
kubectl config get-contexts
```

show active context:
```bash
kubectl config current-context
```

 switch active context:
```bash
kubectl config use-context <name>
```

show current cluster/user/namespace only:
```bash
kubectl config view --minify
```

change default namespace in current context:
```bash
kubectl config set-context --current --namespace=<ns>
```

run one command against another context:
```bash
kubectl --context=<name> get pods
```

run one command in another namespace:
```bash
kubectl -n <ns> get pods
```

---

Easy change active namespace

first, install `kubens`
[kubectx github](https://github.com/ahmetb/kubectx#installation:~:text=sudo%20pacman%20%2DS%20kubectx)
```bash
sudo pacman -S kubectx
```

to actually change it use:
```bash
kubens
```
or
```bash
kubens <namespace_name>
```

---
## Neat 'tricks'

**kubectl explain** - the built-in schema/documentation lookup:
```bash
kubectl explain <resource_name>
```

list of supported resources:
```bash
kubectl api-resources
```
#### Generate yaml files

```bash
--dry-run=client -o yaml
```

 `--dry-run=client` prints the object that would be sent **without actually submitting it**, and the quick reference shows the pattern `kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml`.

What that means in practice:
- use `kubectl create` or `kubectl run`
- tell it not to actually create anything
- print the generated manifest as YAML
- save it to a file
- edit the file
- apply it

Example:
```bash
kubectl create deployment web --image=nginx --dry-run=client -o yaml > web.yaml
```

Then open `web.yaml`, add things like probes, env vars, resources, or labels, and apply it:
```bash
kubectl apply -f web.yaml
```

Why this matters:
- it is much faster than writing YAML from scratch
- it reduces typos in top-level structure
- it helps you bootstrap a valid manifest and then customize it

### Quick cheat sheet

```bash
# namespace habits
kubectl get ns
kubectl get pods -A
kubectl get pods -n default
kubectl config set-context --current --namespace=default
kubectl config view --minify | grep namespace

# output habits
kubectl get pods -o wide
kubectl get pod <name> -o yaml
kubectl get pods -A -o name
kubectl get pods -A -o custom-columns='NAME:.metadata.name,IMAGE:.spec.containers[*].image'
kubectl get <resource> <name> -o jsonpath='{...}'

# yaml generation habits
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
kubectl create deployment web --image=nginx --dry-run=client -o yaml > web.yaml
kubectl create service clusterip web --tcp=80:80 --dry-run=client -o yaml > svc.yaml

# schema lookup habits
kubectl explain pods
kubectl explain pods.spec
kubectl explain pods.spec.containers
kubectl explain deployment.spec.template.spec.containers
kubectl explain pods --recursive
```