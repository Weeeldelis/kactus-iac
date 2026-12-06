# Rapport de sécurité (livrable)

À compléter avec les résultats réels. Deux parties : Trivy et kube-bench.

## 1. Trivy

**Rapport de la CI** : onglet *Actions* du dépôt → dernier run de `build-image` → artefact `rapports-trivy-<version>`, qui contient :
- `trivy-image-<version>.txt` / `.json` : image web, **sans filtre** ;
- `trivy-config.txt` : mauvaises configurations des manifestes et du Dockerfile.

Copier ici le rapport complet (`trivy-image-tb3.txt`) puis remplir :

| Sévérité | Nombre | Dont sans correctif |
|---|---|---|
| CRITICAL | | |
| HIGH | | |
| MEDIUM | | |
| LOW / UNKNOWN | | |

**Ma lecture** (D8) : d'où viennent les failles (paquets Debian de l'image de base, PHP, WordPress) ? Lesquelles sont exploitables dans notre contexte ? Lesquelles n'ont pas de correctif ? Ce que je dis au DSI sur l'exigence « 0 vulnérabilité ».

### Épreuve 6 : rapport complet sur l'image réellement déployée

```bash
# Quelle image tourne vraiment (avec son empreinte) ?
kubectl -n kactus-tb get pods -l app=wordpress -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'
# Scan sans aucun filtre (Trivy en version figee, jamais latest)
trivy image --severity UNKNOWN,LOW,MEDIUM,HIGH,CRITICAL kakctus/kactus-web:tb3
# Le "rapport a 0" : ce qu'il faut filtrer pour l'obtenir
trivy image --severity CRITICAL --ignore-unfixed kakctus/kactus-web:tb3
# Les manifestes
trivy config .
```

## 2. kube-bench

Le Job est déployé par Argo CD (application `kube-bench`).

```bash
kubectl -n kube-bench logs job/kube-bench-1 > securite/kube-bench-1.txt
grep -E '^\[FAIL\]' securite/kube-bench-1.txt
```

Choisir **5 contrôles en échec** et, pour chacun, dire s'il s'applique à un cluster local jetable :

| Contrôle (n° et titre) | Ce qu'il vérifie | S'applique à un cluster local jetable ? | Pourquoi |
|---|---|---|---|
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

Pistes de tri (à vérifier sur le vrai résultat) :
- **Pertinent même en local** : ce qui protège des Pods contre d'autres Pods (droits RBAC trop larges, comptes de service, Pods privilégiés, NetworkPolicy absentes).
- **Non applicable** : contrôles du plan de contrôle pensés pour des machines dédiées (droits des fichiers sur l'hôte, chiffrement d'etcd au repos, audit de l'API server). Minikube fait tourner le plan de contrôle dans un conteneur jetable.
- **Limite du lab** : ce qui serait obligatoire en production (journal d'audit, rotation des certificats) mais n'a pas de sens pour un cluster recréé à chaque TP.
