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
