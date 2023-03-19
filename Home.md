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
There are quite a few parts to this so here is a picture of what gets built today:
![Kubernetes cluster architecture miro export dated 20230319](images/architecture_20230319.jpg)
Apologies for the low-res miro export! 

As the projects goals change often depending on what I want to learn, there is no end game architecture diagram
much like in the real world as client requirements or priorities shift over time. 


# The kanban board
App feature ideas, infra ideas / issues all over [here](https://github.com/users/w3s7y/projects/2/views/1)

# Links
## Local cluster links
Only work if you have played the [Minikube](Minikube) and [Testing](Testing) runbooks and all was well. 
* [Vets dev environment](https://dev.vets.internal/vets/auth/login/?next=/vets/admin)
* [Vets production environment](https://production.vets.internal/vets/auth/login/?next=/vets/admin)
* [argocd](https://argocd.vets.internal/)
* [argo-workflows](https://workflows.vets.internal/)
* [vault](https://vault.vets.internal/)
* [grafana](https://grafana.vets.internal/login)
* [ldap server console](https://admin.vets.internal)
* [ldap server password change tool](https://reset.vets.internal)

## Links to documentation
* [Django core documentation](https://docs.djangoproject.com/)
* [Django rest_framework](https://www.django-rest-framework.org/)
* [minikube](https://minikube.sigs.k8s.io/docs)
* [helm](https://helm.sh/docs)
* [argo CD](https://argo-cd.readthedocs.io/en/stable/)
* [argo workflows](https://argoproj.github.io/argo-workflows/workflow-concepts/)
* [argo workflow examples](https://github.com/argoproj/argo-workflows/tree/master/examples)
* [argo events](https://argoproj.github.io/argo-events/concepts/architecture/)
* [argo event examples](https://github.com/argoproj/argo-events/tree/master/examples)
