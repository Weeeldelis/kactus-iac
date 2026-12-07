# Note : préparation de l'environnement (conversation du 13/11/2026)

Résumé de la conversation « VM DevOps pour cours technique ».

## Ce qui a été fait

- Premier essai sur les VM Proxmox de l'école (Debian 10, k3s, Ansible, IP fixes, clés SSH). Abandonné quand le vrai sujet est arrivé.
- Environnement retenu : Vivobook, WSL2 Ubuntu 24.04, Minikube.
- Sujet réel : WordPress + MySQL, Argo CD, Kustomize, CI, Trivy, kube-bench, Prometheus/Grafana, NetworkPolicy, 7 épreuves.
- Namespace `kactus-tb`, images `kactus-web:tb1` / `tb2`, Argo CD v3.6.1.
- Épreuves 1 à 4 faites :
  - dérive avec et sans selfHeal ;
  - retour arrière par `git revert` ;
  - persistance et drain de nœud ;
  - NetworkPolicy sans effet sans un CNI compatible (Calico).
- Test de 2 réplicas MySQL : incohérence des données (piège du sujet confirmé).
- Décisions D1 à D6 prises. `DECISIONS.md` encore partiellement « À COMPLÉTER ».

## Reste à faire (à cette date)

- Accès distant sécurisé au PC fixe (NetBird).
- Schéma B.4, reconstruction avec Calico, Trivy, kube-bench, Prometheus, annexe A.

## Leçons techniques

- Pousser depuis un clone peu profond : `git -c push.negotiate=true push`.
- Méthode qui marche avec Tom : prédire d'abord, observer ensuite ; Tom trouve les commandes et écrit le journal lui-même.
