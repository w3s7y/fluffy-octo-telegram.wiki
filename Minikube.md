This page aims to provide detailed information about how the cluster is configured 
beyond the simple `minikube start` and should provide a runbook to get this up and running locally.


# Pre-requisites 
* A container runtime (I use [Docker](https://docs.docker.com/desktop/) for this) but `minikube` supports others.
* [minikube](https://minikube.sigs.k8s.io/docs/start/)

## Optional tooling
* [python3](https://www.python.org/downloads/) Technically you could use the `vets-app` image to run the project, but it is annoying after 5 mins to have to manage containers just for playing around. 
* [kubectl](https://kubernetes.io/docs/tasks/tools/) This is the main application to "talk" to k8s clusters, but is bundled with minikube as documented [Here](https://minikube.sigs.k8s.io/docs/handbook/kubectl/)
* [sqlite3](https://www.sqlite.org/download.html) For interacting with localdb

# Minikube initial start (creation of the vets cluster)
```shell
minikube start --nodes 1 --addons ingress \
  --cpu max --memory 12192 --addons metrics-server \
  --extra-config=kubelet.max-pods=1000 -p vets
```
This will churn away for a few minutes after which you will have a running single node kubernetes cluster running on
your local machine, nice one!

## General operation
After that you can start/stop/open traffic to the cluster with these commands
```shell
minikube start -p vets
minikube stop -p vets

minikube status -p vets 
minikube tunnel -p vets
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
Much nicer :)

# Addons
kubernetes addons:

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
Currently, all the secret setup is manual, but will be automated over time:

## Argocd namespace and github secret
As part of it's job, argocd needs to get to github so it can pull the projects helm charts so for now I am just
injecting the secret manually, should integrate vault here (future job).

**note:** the repo is now public, maybe flip this to the public url?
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
Might put elastic under review, have used it many times before and would not learn as much new! 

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

## tunnel and host file entries
To use the Ingress rules we create, create some local hostfile entries.
```shell
# Host entries for fluffy-octo-telegram testing
127.0.0.1	dev.vets.internal production.vets.internal
# ci/cd entries
127.0.0.1	argocd.vets.internal workflows.vets.internal 
# Logging
127.0.0.1	kibana.vets.internal 
# Monitoring
127.0.0.1 	grafana.vets.internal alertmanager.vets.internal prometheus.vets.internal 
# user admin / secrets
127.0.0.1	reset.vets.internal admin.vets.internal vault.vets.internal
# pgadmin
127.0.0.1   pgadmin.dev.vets.internal pgadmin.production.vets.internal
```

## Deploying the cluster services 
```shell
# Install argocd, the main CD tool I'm playing with right now 
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Check everything is up
kubectl get pods -n argocd
 
# Install the rest of the cluster services (as argocd Applications)
helm install cluster-services deploy-descriptors/cluster/chart --namespace argocd

```

## Deploying the vets applications
```shell
# Apply the raw manifest which defines the argocd apps
kubectl apply -n argocd -f deploy-descriptors/vets/argocd.yaml

# Check it comes up (race cond on db, need to fix, delete pod if necessary)
kubectl get pods -n dev-vets

# Create a superuser on the dev or production accounts
kubectl exec -it \
  $(kubectl get pods -n dev-vets | grep -v "NAME" | grep -v database | awk '{print $1}')\
   -n dev-vets -- python3 manage.py createsuperuser

```
This will create the deployment pipelines for two envs of vets app in the cluster which uses the helm chart from the
same directory to deploy.

In the current configuration, the `dev` environment uses the `develop` branch and the `production` environment uses
`master` branch as its source for deployment charts.

