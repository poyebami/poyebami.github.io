<h1>Kubernetes Commands</h1>
```console
$#create a definition file  
$#create a pod definition file from a file called nginx.yaml
kubectl create -f nginx.yaml

$# test a command or preview its output without making any changes
--dry-run=client 

$# delete all pods without making changes
kubectl delete pods --all --dry-run=client

$# prints it out in a yaml files using -o yaml
$# create a pod called nginx-pod using a image nginx:alpine
kubectl run -image=nginx:alpine nginx-pod --dry-run=client -o yaml

$# see all created objects
kubectl get all

$# provides info on schema, field descriptions, data type, etc
$# provides info on pods
kubectl explain pods
$# provides info on deployments
kubectl explain deployments

$# gives more information on objects
kubectl describe
$# info on deployment
kubectl describe deployment
$# gets info on a specific deployment file
kubectl describe deployment <name_of_file>

$# list all resources on kubernetes
kubectl api-resources

$# provides additional info on resources
kubectl explain pods
$# list the subfields 
kubectl explain pods.spec
$# lists all fields
kubectl explain pods --recursive
```
<h3>Pods commands</h3>
```console
$ # create pods
kubectl create -f <name_of_pod>.yaml

$# create a pod in imperative command
kubectl run <name_of_pod> --image=<name_of_image>
kuvectl run my-pod --image=nginx

$ # list pods
kubectl get pods

$ # list additional information on pods
$ # shows IP, NODES, etc
kubectl get pods -o wide

$# get information about the pod
kubectl describe pods myapp-pod

$# delete pod
kubectl delete pod myapp-pod
$# delete all pods
kubectl delete pods --all

$# create or updates cluster resources from YAML or JSON files
kubectl apply -f redis-pod.yaml

$# scale objects
kubectl scale

$# creating a pod with labels called tier=db
kubectl run --image=redis:alpine redis --labels=tier=db

$# create a pod named httpd with image http:alpine and a service type of ClusterIP with expose to 80
$# --expose tells kubectl run to also create a Service forhte Pod it's creating
kubectl run httpd --image=httpd:alpine --port:80 --expose
$#result: pod/httpd created
$#result: service/httpd created
```
<h3>ReplicaSets Commands</h3>
```console
$# creates replicationcontroller File
kubectl create -f <name_of_file>.yml
kubectl create -f rc-definition.yml
$# output: replicationcontroller "myapp-rc" created

$# list replicationcontroller created
kubectl get replicationcontroller

$# create replicaset file
kubectl create -f <name_of_file>.yml
kubectl create -f replicaset-definition.yml
$# output: replicaset "myapp-replicaset" created

$# list replicaSets
kubectl get replicaset

$# delete replicaSet
kubectl delete replicaset <name_of_file>.
kubectl delete replicaset myapp-replicaset

$# replace or update replicaSet
kubectl replace -f replicaset-definition.yml

$# scale replicaset from command line without modify the file
kubectl scale replicaset <name_of_replia> --replicas=<number>
kubectl scale replicaset new-replica-set --replicas=5
$# you can also scale the replicaset by modifying the file

$# edit the replicaset file
kubectl edit replicaset <name_of_file>
kubectl edit replicaset new-replica-set
```
<h3>Deployment Command</h3>
```console
$# create deployment file
kubectl create -f deployment-definition.yml

$# list deployment
kubectl get deployments

$# create a deployment names webapp with image called kodekloud/webapp-color
kubectl create deployment webapp --image=kodekloud/webapp-color
$# giving the deployment 3 replicas
kubectl scale deploymment/webapp --replicas=3

$# create a new deployment called redis deploy in dev-ns namespace with image called redis and with 2 replicas.
kubectl create deploy redis-deploy --image redis -r 2 -n dev-ns
```
<h3>Service</h3>
```console
$# create service
kubectl create -f service-definition.yml

$# list service
kubectl get services

$# get more information on service
kubectl describe service

$# creating a service called redis-service connect to a redis pod and port 6379
kubectl expose pod redis --name=redis-service --port=6379
```
<h3>Namespace</h3>
```console
$# list namespace
kubectl get namespace

$# Getting list of pod from a namespace
kubectl get pods --namespace=kube-system
$# you can also use -n for namespace
kubeclt get pods -n kube-system

$# create a pod in another namespace
kubectl create -f pod-definition.yml --namespace=dev

$# create a namespace with commandline
kubectl create namespace dev

$# create a namespace with definition file
kubectl create -f namespace-dev.yml

$# switch to another namespace permanently
kubectl config set-context $(kubectl config current-context) --namespace=dev

$# get pods in all namespaces
kubectl get pods --all-namespaces
```
<h1>Scheduling</h1>
```console
$# list available nodes on the cluster
kubectl get nodes
```
<h1>Additional Complex Command</h1>
```console
kubectl run redis --dry-run -o yaml
```
This command is used for quick creation of a single pod. Used for fast debugging, testing, and troubleshooting. 
`--dry-run` simulates the command without sending anything to the cluster. Meaning nothing gets created.
`-o yaml` prints the results as YAML

```console
kubectl run redis --image=redis --dry-run=client -o yaml
```
Using bare `--dry-run` was deprecated and later removed.
`--dry-run=client` builds the object locally and prints it. (no API call for validation)
`--dry-run=server` sends the request to the API server for full vlidation, but doesn't persist it.

```console
$ # generates the pods as a YAML and sends the output into a file
kubectl run redis --image=redis --dry-run=client -o yaml > redis-pod.yaml
$ # after cat the file to check the information and then use kubectl to create the file. 
```

```console
$# info on create deployments
kubectl create deploy --help

$# create a deployment with name: httpd-frontend; replicas: 3; and image httpd:2.4-alpine
kubectl create deployment httpd-frontend --image=httpd:2.4-alpine --replicas=3
```
