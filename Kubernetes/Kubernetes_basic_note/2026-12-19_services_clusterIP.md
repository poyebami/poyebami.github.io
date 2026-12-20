<h1>Service: Cluster IP</h1>
If you have Pods in the front-end server, Pods in the back-end server, and also set of Pods in the key value store like Redis, each of these Pods need to communicate to each other. 

<h3>What is ClusterIP? </h3>
ClusterIP is the default Service type that assigns a stable, internal-only virtual IP address to a group of Pods so they can communicate reliably inside the Cluster. Pods are are always changing and their IP address change whenever they restart or scale, a ClusterIP acts as a permantent front door that route internal traffic to the right containers without exposing them to the outside internet. 

The service will group the Pods together and create a sing interfface to access the Pods in a group. 

For example:
A service created for the `backend pods` will help group all the backend pods together and provide a single interface for other pods to access the service. The requests are forwarded to one of the pods under the service randomly. 

Create additional service for `Redis` and allow the backend pods to access the Redis system through the service. Each service gets an IP and name assigned to it inside the cluster. That names must be used by the other pods to access the service. 

<h3>Creating ClusterIP</h3>
 ```console
 apiVersion: v1
 kind: Service
 metadata:
        name: back-end

 spec:
    type: ClusterIP
    ports:
        - targetPorts: 80
          port: 80
 ```
To link the services to a set a Pods, we use the `selector`. 
 
 ```console
 $# file for clusterIP service
 
 apiVersion: v1
 kind: Service
 metadata: 
    name: back-end

 spec:
    type: ClusterIP
    ports: 
      - targetPort: 80
        port: 80

    selector:
        app: myapp
        type: back-end
 ```
 
 ```console
 $# file for Pod

 apiVersion: v1
 kind: Pod

 metadata: 
    name: myapp-pod
    labels:
        app: myapp
        type: back-end
 spec:
    container:
    - name: nginx-container
      image: nginx
 ```
Copy the labels from `Pods` file and move it to selector in the `service` file.
