# kactus-iac

Projet Kactus IaC (M2-UE3.22) - Tom Bazire - namespace `kactus-tb`.
WordPress + MySQL sur Kubernetes (Minikube), déployés en GitOps : Git est la source unique de vérité, Argo CD applique, Kustomize assemble.

## Contenu du dépôt

| Chemin | Rôle |
|---|---|
| `DECISIONS.md` | Journal de décisions (proposé / retenu / pourquoi) |
| `CORRECTIFS.md` | Correctifs mis en œuvre après chaque épreuve |
| `securite/` | Rapport de sécurité : Trivy + kube-bench |
| `app/` | Image web : Dockerfile, mu-plugin qui affiche la version, `VERSION` |
| `.github/workflows/build.yml` | CI : build, scan Trivy complet, publication sur Docker Hub |
| `k8s/` | Le site : namespace, ConfigMap, MySQL, WordPress, règles réseau |
| `analytics/` | Annexe A : manifeste de l'éditeur (tel quel) + namespace dédié |
| `monitoring/` | Prometheus + Grafana (kube-prometheus, épinglé par commit) |
| `kube-bench/` | Audit CIS du cluster (Job) |
| `sealed-secrets/` | Contrôleur de secrets chiffrés |
| `argocd/root.yaml` | Application racine, seule appliquée à la main |
| `argocd/apps/` | Les applications Argo CD (une par dossier ci-dessus) |

Chaque ressource porte l'annotation `dsi.kactus/dossier: KCT-2026-1911` (via `commonAnnotations`).

## Reconstruire depuis zéro (VM Ubuntu)

```bash
# 1. Cluster : memoire de la VM moins 2 Go (+ Calico, ecart D6)
minikube start --memory=$(( $(free -m | awk '/^Mem:/{print $2}') - 2048 )) --cni=calico

# 2. Secret de la base, hors Git (D2). read -s : rien dans l'historique du shell
kubectl create namespace kactus-tb
read -rsp "Mot de passe base : " DBPW; echo; read -rsp "Mot de passe root : " ROOTPW; echo
kubectl -n kactus-tb create secret generic kactus-db \
  --from-literal=db-password="$DBPW" --from-literal=root-password="$ROOTPW"
unset DBPW ROOTPW

# 3. Argo CD, version figee
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.1/manifests/install.yaml

# 4. Application racine : derniere commande qui modifie le cluster (D11)
kubectl apply -f argocd/root.yaml
```

Ensuite, tout changement passe par un commit. Consultation :

```bash
kubectl -n argocd get applications
kubectl -n kactus-tb port-forward svc/wordpress 8080:80          # site
kubectl -n monitoring port-forward svc/grafana 3000:3000         # Grafana (admin/admin au 1er login)
kubectl -n argocd port-forward svc/argocd-server 8443:443        # Argo CD
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
```

## Vérifications

```bash
kubectl kustomize k8s                                # rendu : namespace, annotation, image, aucun secret
kubectl apply --dry-run=server -k k8s                # validation par l'API sans appliquer
kubectl -n kactus-tb delete pod -l app=wordpress --force --grace-period=0   # test HA
# Epreuve 4, depuis un Pod etranger (attendu avec Calico : timed out)
kubectl run t --rm -it --restart=Never --image=busybox:1.36 -- nc -zv -w3 mysql.kactus-tb.svc.cluster.local 3306
```
