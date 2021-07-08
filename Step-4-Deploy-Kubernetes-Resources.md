# Kubernetes Resources

Now you have learned many Kubernetes recourses, in this exercise, you will deploy the following resources using the kubectl command.

* a namespace
* * name: default
* * label: tier: test

* a deployment:
* * image: techtrends:alpine
* * name: techtrends
* * namespace: default
* * replicas: 3
* * labels: app: techtrends, tag: alpine

* a service:
* * expose the above deployment on port 8111
* * namespace: default

* a configmap:
* * name: techtrends-version
* * containing key-value pair: version=alpine
* * namespace: default

Note: Nginx is one of the public Docker images, that you can access and use for your exercises or testing purposes.

Below is a snippet creating a namespace and labeling it, a deployment, a service, and a configmap using the kubectl operations.

```
# create the namespace 
# note: label option is not available with `kubectl create`
kubectl create ns default

# label the namespace
kubectl label ns default tier=test

# create a techtrends Deployment in namespace `default`
kubectl create deploy techtrends --image=buinhattruong/techtrends:v1.0.0 -n default

# label the deployment
kubectl label deploy techtrends app=techtrends tag=alpine --namespace default

# expose the nginx-alpine deployment, which will create a service
kubectl expose deployment techtrends --port=8111 --namespace default

# create a config map
kubectl create configmap techtrends-version --from-literal=version=alpine --namespace default
```
Spoiler alert: in the next section, you will learn and practice how to deploy Kubernetes resources using a different approach.