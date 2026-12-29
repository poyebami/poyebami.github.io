<h1>Namespaces</h1>
Namespaces is a logical partition within a single physical kubernetes cluster that functions like a virtual cluser, allowing you to organize, isolate, and manage groups of resources. Every new kubernetes cluster starts with four default namespaces:
 ```console
 default: the workspace where your Pods, Services, and Deployments are placed if you do not specify a namespace.

 Kube-system: reserved for core kubernetes system components (such as CoreDNS, the scheduler, and kube-proxy)

 Kube-public: a readable namespace visible to all users (even unauthenticated ones), typically used for public cluster information.

 Kube-node-lease: holds leases objects that track node heartbeats so that control plane can detect node failures. 
 ```
Each namespaces can have its own set of policies that define who can do what. They can also assign quotas of resources to each of these namespaces. That way, each namespace is guaranteed to a certain amount and does not use more than its allowed limit. 

<h3>Example</h3>
```console
$#NAMESPACE : default
   |
   |
   |
web-app   db-service
 
web deployment
```
```console
$#NAMESPACE : DEV
   |
   |
   |
web-app  db-service
```
```console
$# resources within a namesapce can refer to each other by their names.
$# web app pod can reach the DB service using the hostname db-service
mysq1.connect("db-service")
```
When connecting to another namespace you must append the name of the namespace. Below, Pod in default is connecting to db-service in DEV namespace.
 ```console
 mysq1.connect("db-service.dev.svc.cluster.local")
                 |         |   |         |
           Service Name    |  Service   Domain
                         Namespace
 ```
<h3>Adding a namespace to a pod</h3>
If you want to add a Pod in a namespace without using a command like this
```console
kubectl create -f pod-definition.yml --namespace=dev
```
You can add namespace in the file and the name of the namespace.
```console
apiVersion: v1
kind: Pod
metadata:
    name:myapp-pod
    namespace:dev
    labels:
        app: myapp
        type: front-end

spec:
    containers:
    - name: nginx-container
    image: nginx
```
<h3>Creating a Namespace</h3>
Creating a definition file.
```console
apiVersion: v1
kind: Namespace
metadata:
    name:dev
```
Use the kubectl create to make the Namespace
```console
kubectl create -f namespace-dev.yml
```
Creating a namespace with a commandline
```console
kubectl create namespace dev
```
<h3>Switching to another Namespace</h3>
This command is used to switch to another namespace permanenetly.
```console
kubectl config set-context $(kubectl config current-context) --namespace=dev
```
<h3>Limit resources in a namespace</h3>
To limit resources in a namespace, you need to create a `ResourceQuota`. You will need to create a definition file for the ResourceQuota
```console
$# create a resourcequota for namespace called dev
apiVersion: v1
kind: ResourceQuota
metadata:
    name: compute-quota
    namespace: dev

spec:
    hard:
        pods: "10"
        requests.cpu: "4"
        requests.memory: 5Gi
        limits.cpu: "10"
        limits.memory: 10Gi
```
```console
$# creating the resourcequota
kubectl create -f compute-quota.yaml
```
