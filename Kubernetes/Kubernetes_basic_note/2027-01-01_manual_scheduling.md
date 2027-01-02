<h1>Manuel Scheduling</h1>
```console
$# pod-definition file
apiVersion: v1
kind: Pod
metadata:
    name: nginx
    labels: 
        name: nginx

spec: 
    container:
    -name: nginx
    image: nginx
    ports
        - containerPort:8080
    nodeName: Node02
```
Every Pod has a field called nodeName that by default is not set. The Scheduler goes through all the Pods and looks for those that does not have nodeName set. Those are the candidates for scheduling. It idenifies the right node for the Pod by running the scheduling algorithm. Once identified, it schedules the Pod on the mode by setting the nodeName to the name of the node by creating a Binding object. 

<h3>What if there are no scheduler</h3>
If there are no scheduler, the Pods continue to be in a `Pending state`. To fix this issue, you can manually assign Pods to nodes by adding nodeName with the name of the node when creating the Pod. You can only specify the nodeName at creation time. 

<h3>Assign a node to an existing Pod</h3>
What if the Pod is already created and you want to assign the Pod to a node? Kubernetes won't allow you to modify the nodeName property of a Pod. Another way to assign a node to an existing Pod is to create a Binding object and send a POST request to the Pod's binding API. 
 ```console
  $# Pod-bind-definition
  apiVersion: v1
  kind: Binding
  metadata:
    name: nginx
  target:
    apiVersion: v1
    kind: Node
    name: node02
 ```
 ```console
 curl --header "Content-Type: application/json" \
  --request POST \
  --data '{"apiVersion":"v1","kind":"Binding","metadata":{"name":"nginx"},"target":{"apiVersion":"v1","kind":"Node","name":"node02"}}' \
  http://$SERVER/api/v1/namespaces/default/pods/$PODNAME/binding/
 ```
