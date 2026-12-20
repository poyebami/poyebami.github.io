<h1>Service: Loadbalancer</h1>
Load Balancer distributes incoming network traffic across multiple pods and nodes to ensure high availablity, prevent overload, and providfe stable access to containerized applications. Pods are changing and their IP address change frequently, load balancing acts as a consistent front door that routes requests only to healthy instance. 

<h3>External Cloud Load Balancing</h3>
When you create a Service with `type: LoadBalancer` on a managed cloud (AWS, Google Cloud, Azure), the cloud provider's controller automatically provisions an external load balancer with a public IP address. 

<h3>Creating Loadbalancer</h3>
 ```console
 apiVersion: v1
 kind: Service
 metadata:
    name: myapp-service

 spec:
    type: LoadBalancer
    ports:
      - targetPort: 80
        port: 80
        nodePort: 30008
 ```
