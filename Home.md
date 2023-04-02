Welcome to the wiki site of `fluffy-octo-telegram`.  A play about with django on k8s and various other things. 

This is delivered primarily as runbooks as to-date the project has been mostly setup activities while we automate all
the things _whithin reason_.  There is no need to automate tasks that sacrifice privacy for the sake of convenience.   

# Architecture diagram
There are quite a few parts to this so here is a picture of what gets built today:
![Kubernetes cluster architecture miro export dated 20230319](images/architecture_20230319.jpg)
Apologies for the low-res miro export! 

This is also helping visualise what I want to look at next. 
As the projects goals change often depending on what I want to learn, 
there is no end game architecture diagram. 
Just like in the real world as client requirements or priorities shift over time.

# Diving into the project
You can clone the project as usual and then take a run through the [Minikube](Minikube) page which will get
you a cluster off the ground, then the [Testing](Testing) page which is the overall testing runbook for the project.

Finally, hit up [Operations](Operations)  

# The kanban board
App feature ideas, infra ideas / issues all over [here](https://github.com/users/w3s7y/projects/2/views/1)

# Links
## Local cluster links
Only work if you have played the [Minikube](Minikube) and [Testing](Testing) runbooks and all was well. 
* [vets dev environment](https://dev.vets.internal/vets/auth/login/?next=/vets/admin)
* [vets production environment](https://production.vets.internal/vets/auth/login/?next=/vets/admin)
* [argocd](https://argocd.vets.internal/)
* [argo-workflows](https://workflows.vets.internal/)
* [vault](https://vault.vets.internal/)
* [grafana](https://grafana.vets.internal/login)
* [ldap server console](https://admin.vets.internal)
* [ldap server password reset tool](https://reset.vets.internal)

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
