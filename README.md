# lyra-gitops

Exercices du module **GitOps Avancé** (Mastère M1, Coda Orléans).
Entreprise fictive : **LYRA COMMERCE**.

- **Auteur :** Armend Salihu
- **Email :** armend.salihu@coda-student.school
- **GitHub :** [ArmSal](https://github.com/ArmSal)

## Objectif

Git est la seule source de vérité du cluster Kubernetes.
ArgoCD et Flux lisent ce dépôt et mettent le cluster à jour tout seuls.

## Le labo

- 2 VM Vagrant : `lyra-master` et `lyra-worker`
- Un cluster k3s à 2 nœuds
- ArgoCD pour `checkout`, Flux pour `catalogue`

## Structure du dépôt

```
apps/
  checkout/
    base/                 # fichiers communs (Deployment + Service)
    overlays/
      dev/                # 1 réplica
      staging/            # 6 réplicas
      prod/               # 4 réplicas
  catalogue/              # service géré par Flux
argocd/
  applications/           # une Application ArgoCD par environnement
flux/
  source.yaml             # GitRepository (la source)
  kustomization.yaml      # Kustomization (la réconciliation)
```

## Les TP

| TP | Sujet | Résultat |
|---|---|---|
| TP1 | Labo + premier déploiement | checkout déployé par ArgoCD (mode pull) |
| TP2 | Incident de drift | 6 réplicas adoptés dans Git, selfHeal réactivé |
| TP3 | Kustomize + Flux | base + overlays pour checkout, catalogue avec Flux |
| TP4 | Incident + retour arrière | mauvaise image corrigée par `git revert`, promotion en prod |
| Projet | Chaîne GitOps complète | 3 environnements en même temps, incident en dev corrigé par `git revert` |

## Choix techniques

- **ArgoCD** : interface claire (Synced / Healthy), on voit vite les écarts.
- **Kustomize** : une base commune et un petit patch par environnement, en YAML simple.
