Welcome to the wiki site of `fluffy-octo-telegram`.  A play about with django on k8s and various other things. 

This is currently the area my rough notes / dumps of commands used etc. which will document what needs automating
as time goes on. 

There is a runbook for getting [Minikube](Minikube) up and running. 

The app deployment / pipeline deployment / testing runbook is [Here](Testing).

The [operations handbook](Ops) also has some info for those interested in the run aspects of the cluster:
* Observability (including logging)
* Alerting
* Cluster flows 

# Kubernetes architecture
There are quite a few parts to this so here is a picture:
![architecture_20230319](images/architecture_20230319.jpg)
Apologies for the low-res miro export I'm not made of money!

Currently, the app uses an internal user and group store (in it's own db) so the lack of a line between 
`vets-app` and `ldap` is correct. 

## The kanban board
App feature ideas, infra ideas / issues all over [here](https://github.com/users/w3s7y/projects/2/views/1)

## Local minikube cluster links
* [Vets dev environment](https://dev.vets.internal/vets/auth/login/?next=/vets/admin)
* [Vets production environment](https://production.vets.internal/vets/auth/login/?next=/vets/admin)
* [argocd](https://argocd.vets.internal/)
* [argo-workflows](https://workflows.vets.internal/)
* [vault](https://vault.vets.internal/)
* [grafana](http://grafana.vets.internal/login)

## Links to documentation
* [argocd](https://argo-cd.readthedocs.io/en/stable/)
