<h1>Imperative VS Declarative</h1>
Imperative management tell kubernetes how to execute specific actions step by step, while declarative management defines what the desired end state should look like in configuration files.

You should use declarative YAML files for production environments and imperative commands for quick testing, troubleshooting, and generating baseline templates.

<h3>Imperative</h3>
Example of Imperative Management
```console
$# create a pod
kubectl run --image=nginx nginx

$# create a deployment
kubectl create deployment --image=nginx nginx

$# create a service to expose a deployment 
kubectl expose deployment nginx --port 80

$# edit and existing object
kubectl edit deployment nginx

$# scale a deployment and replicaset
kubectl scale deployment nginx --replica=5

$# updating a image on a deployment
kubectl set image deployment nginx nginx=nginx:1.18

$# creating an object
kubectl create -f nginx.yaml

$# editing an object
kubectl replace -f nginx.yaml

$# delete an object
kubectl delete -f nginx.yaml
```
<h3>Declarative</h3>
Would be to create a set of files that defines the expected state of the applications and services on a Kubernetes cluster.
```console
$# creating, updating, or deleting an object
kubectl apply -f nginx.yaml
```
