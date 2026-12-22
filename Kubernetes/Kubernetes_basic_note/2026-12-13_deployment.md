<h1>Development</h1>
Devlopments provides us the ability to upgrade the underlying instances seamlessly using rolling updates, undo changes, and pause and resume changes as required. 

<h3>Creating a Development</h3>
Just like how we created the replicaset file, we are doing the same thing with development but with a few changes. 
We changes the names under kind and metadata.
 ```console
apiVersion: apps/v1
kind: Deployment
metadata:
    name: myapp-deployment
    labels:
        app: myapp
        type: front-end

spec:
    template:
        metadata:
            name: myapp-pod
            labels:
                app: myapp
                type: front-end

        spec:
            containers:
            - name: nginx-container
            image: nginx
    
    replicas: 3
    selector:
        matchLabels:
            type: front-end
 ```
So far there hasn't been much of a difference between replicaset and deployment, except that deployment created a new Kubernetes object called Deployment. 
