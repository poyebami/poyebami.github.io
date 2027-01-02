<h1>Kubectl Apply</h1>
Kubectl apply command is used in kubernetes to declaratively create, update, and manage cluster resources (such as Pods, Deployments, and Services) using configuration files.

Instead of giving step-by-step instuctions, `kubectl apply` takes a YAML or JSON manifest describing your desired end state, and kubernetes automatically figures out how to make the cluster match it.

When you manage resources declaratively, Kubernetes needs a way to distinguish between fields you intentionally deleted from you YAML files and fields that were added dynamically by the cluster or other controllers (such as default values or labels added by an operator).

To figure out what needs to change, `kubectl apply` performs a three-way merge using three sources:
 ```console
 Your local configuration file: The new desired state you are currently applying.

 The live object in the cluster: The current state running in Kubernetes.

 The last-applied-configuration annotation: The state from the previous kubectl apply.
 ```
If a field exists in the `last-applied-configuration` annotation and on the `live object`, but is missing from your new `local file`, Kubernetes knows you deliberately removed it and deletes it from the `live object`. 

If a field exist on the `live object` but was never in the `last-applied-configuration`, Kubernetes leaves it untouched.

`The last-applied-configuration` (kubectl.kubernetes.io/last-applied-configuration) JSON file is store on the live `live object configuration` on the Kubernetes cluster as an annotation named `last-applied-configuration`.  
