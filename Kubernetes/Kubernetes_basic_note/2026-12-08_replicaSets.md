<h1>ReplicaSets</h1>
If our single pod fails and our application crashes, users will be unable to access the application. To prevents users from losing access to the application, we must have more than one instance or pod running at the same time. If one fails, the application is running on the other one. 

The replication controller helps us run multiple instance of a single pod in the Kubernetes cluster. If you are using a single pod, a replication controller can automatically bringing up a new pod when the existing one fails. The replication controller ensures that the specified number of pods are running at the all time. Either 1 or 100. 

<h3>Loading Balancing and Scaling</h3>
Replication controllers are also used to create multiple pods to share the load across them. 

For example, if a single pod is serving a set of users, and the users increases, we can create another pod to share the loading between the two pods. The demand increases and run out of resources in the first node, we are deploy additional pods across another nodes in the cluster.  Replication controllers spans across multiple nodes in the cluster and scale our application when the demand increase.

<h3>Creating a Replication Controller</h3>
To create a replication controller, we need to create a `replication controller definition file`. 
```console
# create a file called rc-definition.yml
touch rc-definition.yml
```
Inside the File
```console
apiVersion: v1
kind: ReplicationController
metadata:
    name: myapp-rc
    labels:
        app: myapp
        type: front-end

spec:
    template:
```
NOTE: We use the template to tell the replication controller how to create replicas. We can use the template we used to create pods on the `pods notes` and paste them on the template.
```console
apiVersion: v1
kind: ReplicationController
metadata:
    name: myapp-rc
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
```
We need to tell how many replicas needed in the replicaSet.
```console
apiVersion: v1
kind: ReplicationController
metadata:
    name: myapp-rc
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
```
<h3>ReplicaSet</h3>
It is very similar to the Replication Controller. However the `apiVersion` is different. The `Kind` is also different. While the `template` are the same with one big differences.

```console
apiVersion : apps/v1
kind: ReplicaSet
metadata:
    name: myapp-replicaset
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
            -name: nginx-container
            image: nginx

    replicas: 3
    selector: 
        matchLabels:
            type: front-end
```
The differences in `spec` is that ReplicaSet requires a selector definition. The `selector` section helps that ReplicaSet identify what pods fall under it. The reason why we need a selector is because the ReplicaSet also manages pods that were not created as part of the ReplicaSet creation. So pods that were created before the ReplicaSet was created and also match the labels specified in the selector will be managed by the ReplicaSet. 

<h3>Labels and Selectors</h3>
The replicaSets and the replication controllers can be used to monitors pods that have been created. If the pods does not exist, you can also use the replicaSet to create them. However, if there are hundreds of pods for different application, we use `labels` to help locate the pods. 

To scale our replicas, just update the numbers on the replicas selection. After updating the numbers. Running the command below to update it.
 ```console
 kubectl create -f replicaset-defintion.yml
 ```
and way to update scale the file is to running the file below
 ```console
 kubectl scale --replica=6 -f replicaset-definition.yml
 ```
 ```console
 $#                           TYPE         NAME
 kubectl scale --replica=6 replicaset myapp-replicaset
 ```
 
