<h1>Service: NodePort</h1>
TargetPort is the specific port inside a Pod where your application is actively listening for incoming traffic. The Port on the node is used to access the web server externally.

NodePort can only be in a vaild range, which is 30,000 - 32,767. 

<h3>Creating NodePort Service</h3>
Similar to how we created the replicaset, deployments, and pod, we must create a file with similar format.
 ```console
 apiVersion: v1
 kind: Service
 metadata:
    name: myapp-service

 spec:
    type: NodePort
    port: 
     - targetPort: 80
       port: 80
       nodePort: 300008
 ```
The only difference is the `spec` section on the file. In the spec section, we have type and port. 

`Type`: refers to the type of service we are creating. It can be `ClusterIP, NodePort, or LoadBalancer`.

`Port`:
The first type of port is the `targetPort`. (the actual port your application listens on inside the container). If you don't provide a targetPort, it is assumed to be the same as port.

The next one is `port`, which a port on the service object. (port exposed internally to the cluster).

The third is `nodePort`. (external part opened on cluster nodes). Allows external traffic into the service. If you don't provide a nodePort, a free port in the vaild range between 30,000 and 32,767 is automatically allocated. 

How there is nothing in the file that connects the Service to the Pod.

<h3>Connecting Service to Pod</h3>
Connecting Serive to a Pod, we need to use labels and selectors to link these together. We know the Pod was created with a label and we need to bring that label into the Service file. 

Service File
 ```console
  apiVersion: v1
  kind: Servie
  metadata:
    name: myapp-Service

  spec: 
    type: NodePort
    port: 
     - targetPort: 80
       port: 80
       nodePort: 30008
    selector: 
        app: myapp
        type: front-end
 ```

Pod File
 ```console
  apiVersion: v1
  kind: Pod
  metadata:
    name: myapp-pod
    labels:
        app: myapp
        type: front-end
  
  spec: 
    containers:
        - name: nginx-container
          image: nginx
 ```
To connect to a Pod, pull the `labels` section from the file used to create the pod and place it under the `Selector` section of the Service file.

<h3>Service Mapped to Multiple Pods</h3>
The Pods must have the same labels. The same label is used as a selector during the creation of the Service. 

<h3>When Pods are in different Nodes</h3>
The Services automatically connects to pods across different nodes using label selectors, and cluster wide networking. Pretty much just having matching labels on the Pods, create the service with a selector, and verify cross-node connectivity.

When Pods are removed or added, the Services will autmomatically update. 
