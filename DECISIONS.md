# Journal de décisions - Kactus IaC (Tom Bazire, kactus-tb)

Format : ce qui était proposé / ce que j'ai retenu / pourquoi.
Règle du sujet (p. 2) : quand je m'écarte d'une exigence, j'écris pourquoi ici.
Les décisions obligatoires (secrets, base de données, règles réseau) sont D2, D3 et D4.

## D1 - Tag des images
- Proposé : tag `latest` pour toutes les images.
- Retenu : versions figées partout. Image web `tb1`, `tb2`, `tb3` (initiales + numéro, comme la fiche d'environnement), `wordpress:6.8-php8.3-apache`, `mysql:8.4`, Argo CD v3.6.1, kube-prometheus épinglé par commit, kube-bench v0.17.0, Trivy v0.77.0.
- Pourquoi : `latest` change sans prévenir. Impossible de savoir ce qui tourne, de reproduire un déploiement ou de revenir en arrière. Démontré à l'épreuve 2 : avec `latest`, le fichier ne change pas entre v1 et v2, donc `git revert` ne change rien. `latest` épuise aussi le quota Docker Hub (téléchargement à chaque démarrage).
- Limite connue : un tag Docker reste modifiable par son éditeur. Étape suivante : épingler l'image de base par empreinte (`@sha256:`).

## D2 - Secrets
- Proposé : Secrets Kubernetes versionnés en clair dans le dépôt Git, qui est public.
- Retenu : aucun secret dans Git. Le Secret `kactus-db` est créé une fois à la main, à l'initialisation (avant Argo CD). Les mots de passe sont montés en **fichiers** dans les Pods, plus en variables d'environnement. Le contrôleur Sealed Secrets est déployé par Git pour passer ensuite à des secrets chiffrés et versionnés.
- Pourquoi : un Secret Kubernetes, c'est du base64, pas du chiffrement (`base64 -d` suffit, démontré). Le dépôt est public et l'historique Git est éternel : un mot de passe poussé une fois est brûlé, même supprimé ensuite. Il faut alors le changer (rotation), pas seulement effacer le fichier. Épreuve 5 : mon dépôt ne livre aucun mot de passe, historique compris.
- Limite : le Secret manuel n'est pas reconstructible depuis Git. C'est ce que règle Sealed Secrets : `kubeseal` chiffre le secret avec la clé publique du cluster, seul le cluster peut le déchiffrer, on peut donc le commiter.

## D3 - Base de données
- Proposé : 2 réplicas pour tous les services, base comprise (objectif 99,99 %).
- Retenu : 1 seul MySQL, en StatefulSet, avec son disque (PVC 5 Gi) et des sauvegardes à prévoir.
- Pourquoi : testé avant Argo CD. `replicas: 2` crée `mysql-1` avec son propre disque vide : 2 bases indépendantes que rien ne synchronise. Sur 10 requêtes : 4 fois la page normale, 6 fois l'écran d'installation. Ce n'est pas de la réplication. Si les 2 partageaient un même disque, ce serait pire (verrou InnoDB ou corruption). Une vraie haute dispo de base demande une réplication avec quorum (3 instances, sinon risque de split-brain) : « 2 » est justement le mauvais chiffre. Hors périmètre du TP.
- 99,99 % = environ 52 min d'arrêt par an. Avec un seul nœud, impossible : la maintenance du nœud coupe tout (épreuve 3).

## D4 - Règles réseau
- Proposé : seule l'application web peut joindre la base.
- Retenu : tout interdit par défaut (entrée et sortie) dans `kactus-tb`, puis 3 autorisations : WordPress → MySQL sur 3306, visiteurs → WordPress sur 80, WordPress → DNS. La sortie vers Internet du site est coupée.
- Pourquoi : une règle « seul X peut joindre Y » ne protège que si tout le reste est interdit. Épreuve 4 : un attaquant dans le Pod du site avait accès à Internet (télécharger un outil, exfiltrer). Conséquence assumée : WordPress ne peut plus se mettre à jour seul ni installer d'extension depuis l'admin, les mises à jour passent par une nouvelle image.
- Limite : ces règles n'ont **aucun effet** sans un CNI qui les applique. Épreuve 4 : règle « verte » dans Argo CD, mais connexion à la base `open` depuis un Pod étranger. Voir D6.

## D5 - Synchronisation Argo CD
- Proposé : synchronisation automatique simple, **sans** auto-correction, « pour garder la main en cas d'urgence ».
- Retenu : écart. `selfHeal` et `prune` activés.
- Pourquoi : épreuve 1. Sans selfHeal, un `scale` manuel à 5 reste en place (OutOfSync) plus de 3 min, puis est effacé par le premier commit de n'importe qui, même sans rapport (README). L'état réel dépend donc du hasard des commits, et la « main en urgence » est une illusion. La vraie main en urgence, c'est un commit, ou la suspension volontaire de la synchro (désactiver l'auto-sync de l'application). Avec selfHeal, la dérive est annulée en ~2 s.
- Recommandations : RBAC (humains en lecture seule, Argo CD seul en écriture, compte « bris de glace »), alerte sur l'état OutOfSync.
- Contre-argument défendable : en production prudente, on peut garder selfHeal coupé, mais alors avec une alerte OutOfSync obligatoire.

## D6 - Options de démarrage de Minikube
- Proposé : Minikube démarré avec la seule option de mémoire, sans aucune autre option.
- Retenu : écart à la reconstruction sur la VM du PC fixe : `minikube start --memory=<VM - 2 Go> --cni=calico`.
- Pourquoi : le CNI par défaut de Minikube ignore les NetworkPolicies. Sans Calico, l'exigence « seule l'application web peut joindre la base » est impossible à tenir : les deux exigences de la DSI se contredisent. Entre la lettre (aucune option) et le besoin de sécurité, je garde le besoin. À rejouer : épreuve 4, résultat attendu `timed out`.

## D7 - Volume du site
- Proposé : volumes persistants pour les données critiques.
- Retenu : le disque du site ne couvre que `wp-content/uploads` (fichiers envoyés). Le code vient de l'image. La base garde son propre disque.
- Pourquoi : avant, le disque couvrait tout `/var/www/html`. WordPress y copie son code au premier démarrage, ensuite le disque masque le code de l'image. Une nouvelle version n'aurait jamais changé le code : mon épreuve 2 ne « marchait » que parce que la version affichée vient d'une variable d'environnement. Faux succès. Corrigé, puis épreuve 2 à rejouer avec `tb3`.
- Limite : disque RWO partagé par 2 Pods, possible uniquement parce qu'ils sont sur le même nœud. En multi-nœud : stockage RWX (NFS) ou stockage objet.

## D8 - Rapport Trivy « 0 vulnérabilité »
- Proposé : le rapport Trivy livré doit afficher 0 vulnérabilité.
- Retenu : écart. Je livre le rapport **complet**, sans filtre (artefact de la CI), avec ma lecture des résultats et les exceptions justifiées.
- Pourquoi : une image WordPress basée sur Debian contient forcément des failles connues, dont certaines sans correctif publié. On n'obtient « 0 » qu'en filtrant (`--severity CRITICAL`, `--ignore-unfixed`). Un « 0 » maquillé est plus dangereux qu'un rapport honnête : il cache le risque au DSI. Épreuve 6 : comparaison rapport filtré / rapport complet.

## D9 - Chaîne CI et compromission de Trivy
- Proposé : scan Trivy de l'image web dans le pipeline CI. L'outil « a lui-même été compromis en mars 2026 ».
- Retenu : chaque action GitHub épinglée par **SHA de commit**, Trivy en version figée (v0.77.0), runner `ubuntu-24.04` figé, permissions minimales (`contents: read`), scan exécuté **avant** la connexion à Docker Hub.
- Pourquoi : en mars 2026 (CVE-2026-33634), des attaquants ont redirigé 76 tags sur 77 de `trivy-action` vers un voleur de secrets CI. Un tag Git est modifiable, exactement comme `latest`. Un SHA ne l'est pas. Si le scanner est piégé, il ne doit trouver aucun secret dans son environnement. L'outil de sécurité est lui-même une surface d'attaque.

## D10 - Machine du TP
- Proposé : VM Ubuntu ou Debian.
- Retenu : écart temporaire. Phases 1 à 3 jouées sous WSL2 (Ubuntu 24.04) sur le portable. Suite sur une VM Ubuntu Server 24.04 (16 Go, 6 vCPU) sur le PC fixe.
- Pourquoi : 7,6 Go sous WSL → cluster de 5,6 Go, trop juste pour Prometheus/Grafana et l'annexe A.

## D11 - Outillage déployé par Git (« app of apps »)
- Proposé : aucune commande manuelle après l'initialisation d'Argo CD.
- Retenu : une seule application appliquée à la main à l'initialisation (`argocd/root.yaml`). Elle déploie toutes les autres depuis `argocd/apps/` : site, Sealed Secrets, supervision, kube-bench, annexe A.
- Pourquoi : avant, `argocd/application.yaml` était appliqué à la main et n'était géré par personne. Une modification de la synchro n'arrivait pas par Git. Maintenant tout passe par un commit, y compris l'outillage.

## D12 - Annexe A : moteur de statistiques (réponse à la DSI)
- Proposé : 2 exemplaires, 4 processeurs et 16 Go **réservés** chacun. Manifeste à commiter tel quel.
- Retenu : manifeste commité tel quel (`analytics/kactus-analytics.yaml`, identique octet pour octet), namespace `kactus-analytics` et annotation ajoutés par Kustomize au rendu.
- Prévu (À CONFIRMER par l'observation) : sur un cluster de 14 Go / 6 vCPU, chaque Pod réserve 16 Go > 14 Go → les 2 Pods restent **Pending** (`Insufficient memory`). Même avec assez de mémoire, le 2e ne passerait pas côté CPU (4 + 4 > 6). Le service ne sera donc jamais « en fonctionnement » : l'épreuve 7 ne peut pas se jouer telle quelle.
- Réponse à la DSI : la recommandation de l'éditeur dépasse la capacité totale du cluster. Le manifeste n'a ni limite, ni namespace, ni version d'image (`polinux/stress` sans tag), et l'image est un générateur de charge, pas un moteur de statistiques. En mode charge (CHARGE = moitié de la mémoire du cluster, soit 7 Go), 2 exemplaires prendraient 100 % de la mémoire : expulsion ou arrêt (OOM) des autres Pods, site et supervision compris. Il faut : un ResourceQuota et un LimitRange sur le namespace de l'éditeur, des requests/limits sur nos propres Pods (fait, D4/D7), une PriorityClass pour le site, et un dimensionnement réel demandé à l'éditeur.
- Observé : À REMPLIR (`kubectl -n kactus-analytics describe pod`, événements, Grafana).
