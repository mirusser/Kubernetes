# Pod
A Pod is a group of one or more application containers (such as Docker) and includes shared storage (volumes), IP address and information about how to run them.

# Deployment
A Deployment is responsible for creating and updating instances of your application.

A Deployment is an object that describes the desired state for an application, such as:
- what image to run
- how many replicas you want
- how to update them

For example, if you run something like:
```bash
kubectl create deployment hello-node --image=...
```

you create a **Deployment** object.

The Deployment tells Kubernetes:

> “Please keep my app running, and keep the number of replicas I asked for.”

In real Kubernetes, a Deployment does not directly create containers.  
It manages **ReplicaSets**, which manage **Pods**, which contain the containers.

So the real chain is roughly:
**Deployment → ReplicaSet → Pod → Container**

---

# Service
A Kubernetes Service is an abstraction layer which defines a logical set of Pods and enables external traffic exposure, load balancing and service discovery for those Pods.

A [Service](https://kubernetes.io/docs/concepts/services-networking/service/) in Kubernetes is an abstraction which defines a logical set of Pods and a policy by which to access them.

# Namespaces

## Use cases:
1. *Structure* your components
2. *Avoid conflicts* between teams
3. *Share services* between different environments
4. *Access and Resource limits* on namespace levels

### kubelet

`kubelet` is the agent running on each node.  
It talks to the control plane and makes sure the containers described in Pods are actually running.

You can think of `kubelet` as:
> “The node-side Kubernetes worker that makes the desired containers run.”