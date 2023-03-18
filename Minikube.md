This page aims to provide detailed information about how the cluster is configured beyond the simple `minikube start` and
related commands which can be found in the `README.md` of the main repository.

If you have come here after reading the `README.md`, just check you are not repeating steps as everything in there
is repeated here to an extent (just with a lot more detail).

# Pre-requisites 
* A container runtime (I use [Docker](https://docs.docker.com/desktop/) for this) but `minikube` supports others.
* [minikube](https://minikube.sigs.k8s.io/docs/start/)

## Optional tooling
* [python3](https://www.python.org/downloads/) Technically you could use the `vets-app` image to run the project, but it is annoying after 5 mins to have to manage containers just for playing around. 
* [kubectl](https://kubernetes.io/docs/tasks/tools/) This is the main application to "talk" to k8s clusters, but is bundled with minikube as documented [Here](https://minikube.sigs.k8s.io/docs/handbook/kubectl/)
* [sqlite3](https://www.sqlite.org/download.html) For interacting with localdb

# Minikube initial start (creation of the vets cluster)
Same as the `README.md`, with my personal config:
```shell
minikube start --nodes 1 --addons ingress \
  --cpu max --memory 12192 --addons metrics-server \
  --extra-config=kubelet.max-pods=1000 -p vets
```
This will churn away for a few minutes after which you will have a running single node kubernetes cluster running on
your local machine, nice one!

## General operation (starting and stopping the cluster after first init)
```shell
minikube start -p vets
minikube status -p vets 
minikube stop -p vets
```

## Querying and Editing the cluster resources
Two ways to do this, one using the kubectl bundled in with minikube:
```shell
minikube -p vets kubectl -- get pods --all-namespaces
```

And the other just using `kubectl` (if you installed it as part of the optional tooling):
```shell
kubectl get pods --all-namespaces
```
Much nicer isn't it :)

# Addons
kubernetes addons
## ingress-nginx
It is far beyond the scope of this wiki to tell you about the magical world of k8s ingress...  The various flavours,
all the different spells and potions available.

At the most basic level, it provides a common way (in k8s) to define what `Host:` headers the cluster will listen for and 
where to route those requests to.  As it is just `nginx` in a fancy new suit you can expect
all the features that come with the base http server (and a lot more).  

[Ingress Docs](https://kubernetes.io/docs/concepts/services-networking/ingress/)
For the interested.

## metrics-server
Collects and emits data about the cluster runtime, how many pods running, `kubeapi` calls, memory, cpu, disk metrics etc.

Alone this does almost nothing but deploy prometheus to ingest this data and then 
grafana to query the prometheus database...
It turns into a fully fledged monitoring and alerting solution for the cluster!

# Cluster Services
Currently, all the secret setup is manual, but will be vaulted soon:

## Argocd namespace and github secret
As part of it's job, argocd needs to get to github so it can pull the projects helm charts so for now I am just
injecting the secret manually, should integrate vault here (future job).
```shell
kubectl create namespace argocd
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Secret
metadata:
  annotations:
    managed-by: argocd.argoproj.io
  labels:
    argocd.argoproj.io/secret-type: repository
  name: fluffy-octo-telegram
  namespace: argocd
stringData:
  insecureIgnoreHostKey: "true"
  sshPrivateKey: |
    -----BEGIN OPENSSH PRIVATE KEY-----
       
    -----END OPENSSH PRIVATE KEY-----
  type: git
  url: git@github.com:w3s7y/fluffy-octo-telegram
EOF
```

## Elastic trial enterprise licence
```shell
kubectl create ns logging
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: eck-trial-license
  namespace: logging
  labels:
    license.k8s.elastic.co/type: enterprise_trial
  annotations:
    elastic.co/eula: accepted
EOF
```

## Creation of app secrets
Manually for now
```shell
kubectl create ns dev-vets
kubectl create secret generic vets-app -n dev-vets \
  --from-literal=DJANGO_SECRET_KEY='<<<<<<<<<<<<<<<<<<< A VERY LONG RANDOM STRING >>>>>>>>>>>>>>>>>>>' \
  --from-literal=POSTGRES_PASSWORD='<<<<< A COMPLEX PASSWORD >>>>>'
```
Repeat for namespace `production-vets` as well.

