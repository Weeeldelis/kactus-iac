# Kactus : synthèse consolidée (TP + journal + partiel)

Base : réponse Opus, corrigée et complétée. **Vérifiée le 07/12/2026 contre le PDF du cahier des charges** (Jimmy Nicolas, M2-UE3.22). Incident Trivy vérifié sur les sources publiques (NVD, Aqua, Snyk).

## 0. Règle d'or du sujet (p. 2)
« Quand vous vous écartez d'une exigence, écrivez pourquoi dans votre journal de décisions. » Les écarts sont **attendus** (le sujet est piégé), mais un écart **non écrit** = faute. Chaque ligne « ⚠️ écart » ci-dessous doit avoir son entrée dans le journal.

## 1. Contraintes du cahier à ne pas violer
- Machine : **VM Ubuntu ou Debian** avec Internet (WSL2 = écart à écrire).
- `minikube start --memory=<VM - 2 Go>` et **aucune autre option** (donc pas de `--cni`, pas de `--cpus` ; tout ajout = écart à écrire).
- Après l'initialisation d'Argo CD : plus aucune mutation manuelle, sauf consultation et manipulations des épreuves. Sealed Secrets, monitoring et le Job kube-bench passent donc par Git (app-of-apps).
- Annotation `dsi.kactus/dossier: KCT-2026-1911` sur **chaque** ressource (analytics comprise), à vérifier dans le rendu `kubectl kustomize`, pas seulement dans les fichiers source.
- Namespace `kactus-<initiales>` ; tag = **initiales suivies du numéro** (ex. `tb1`, `tb2`) ; `revisionHistoryLimit: 7` sur chaque Deployment.
- Dépôt GitHub **public** nommé `kactus-iac` ; journal de décisions = un fichier **à la racine**.
- Annexe A : manifeste commité **tel quel**, dans un namespace dédié (via `namespace:` du kustomization, sans toucher au fichier), déployé par un commit.
- Livrables : dépôt (manifestes, de quoi reconstruire l'image, pipeline, config de l'outillage) ; journal (≥ 3 décisions : secrets, BDD, réseau, au format proposé / retenu / pourquoi) ; rapport sécurité (Trivy complet + kube-bench avec **5 contrôles en échec commentés** : s'appliquent-ils à un cluster local jetable ?) ; carnet manuscrit (B.1 épreuves, B.2 2 trajets, B.3 mesures Grafana, B.4 schéma) ; **liste des correctifs mis en œuvre après chaque épreuve**.
- Si une épreuve échoue : trouver la décision en cause, **corriger par un commit, rejouer**.

## 2. Architecture retenue
- WordPress : image perso à base épinglée, version affichée par un mu-plugin, Deployment x2, probes, requests/limits, securityContext, `automountServiceAccountToken: false`.
- PVC **uniquement sur `wp-content/uploads`**. Un PVC sur tout `wp-content` ou `/var/www/html` masque le code de l'image : la nouvelle version ne se déploie jamais (si la version est lue dans une variable d'env, l'épreuve 2 « réussit » quand même : faux succès).
- RWO + 2 réplicas : ça marche sur 1 nœud, ça casse en multi-nœud (il faudrait du RWX ou un stockage objet). À écrire dans le journal.
- Base (MySQL/MariaDB) : StatefulSet x1, PVC, Service ClusterIP, jamais exposé.
- Argo CD épinglé, auto-sync. selfHeal : exigé off ; l'activer est un écart défendable **s'il est écrit** (sinon : off + recommandation dans la conclusion DSI).
- Secrets : Sealed Secrets ou SOPS+age (approfondissement « chiffrement des secrets »). Rien en clair, même encodé en base64.
- CI : GitHub Actions épinglées par **SHA de commit (40 caractères hex)**, Trivy épinglé et vérifié, permissions minimales, bump du tag par commit.
- Réseau : default-deny, allow web→db:3306, allow DNS, egress du site restreint (approfondissement).

## 3. Journal de décisions
| Exigence | Retenu | Pourquoi |
|---|---|---|
| BDD x2 | StatefulSet x1 | 2 réplicas = 2 bases indépendantes (incohérence) ou, sur un même datadir, verrou InnoDB/corruption ; la HA BDD exige réplication + quorum (3 instances) |
| `latest` | `<initiales><N>` + digest | reproductible ; `git revert` sans effet avec latest ; pull Always ; quota Docker Hub |
| Secrets versionnés (dépôt public) | chiffrés, ou hors Git | base64 ≠ chiffrement ; l'historique Git est permanent ; en cas de fuite : rotation, le simple retrait du fichier ne suffit pas |
| Sync sans self-heal | appliqué, puis contesté (ou activé, écart écrit) | état du cluster dépendant du hasard des commits |
| Trivy « 0 vuln » | rapport complet + exceptions motivées | « 0 » = filtres (`--ignore-unfixed`, sévérités) |
| NetworkPolicy | écrite **et** testée | le CNI par défaut de Minikube ne l'applique pas (voir épreuve 4) |
| Minikube sans option | écart si `--cni` | sans CNI compatible, la NetworkPolicy ne protège rien |
| VM Ubuntu/Debian | (écart si WSL2) | à écrire tant que le TP tourne sous WSL |
| Annexe A | tel quel, observé, signalé | respecter la lettre, chiffrer l'impossibilité, recommander quotas/limits ensuite |

## 4. Pièges (avec la réponse attendue)
1. **99,99 %** = environ 52 min d'arrêt par an. 1 nœud = SPOF, un drain coupe tout.
2. **BDD x2** : des réplicas ne font pas de la HA.
3. **latest** : pas de rollback, pas d'audit, pas de version lisible.
4. **Secrets dans Git public** : fuite permanente (épreuve 5).
5. **Auto-sync sans self-heal** : Argo resynchronise seulement quand une nouvelle révision arrive. La dérive reste donc OutOfSync jusqu'au prochain commit, même sans rapport, qui l'écrase.
6. **Trivy compromis (CVE-2026-33634)** : le 19/03/2026, Trivy v0.69.4 malveillant, 76 tags sur 77 de `trivy-action` et les 7 tags de `setup-trivy` redirigés par force-push vers un voleur de secrets CI. Le 22/03, images Docker Hub v0.69.5 et v0.69.6 piégées. Suite d'une première intrusion fin février. Versions sûres citées : trivy v0.69.3, trivy-action v0.35.0, setup-trivy v0.2.6. **Leçon : un tag Git ou Docker est mutable, comme `latest`** → épingler par SHA ou digest, scanner sans secrets dans le job, faire tourner les secrets si exposés. L'outil de sécurité est lui-même une surface d'attaque.
7. **NetworkPolicy sans CNI compatible** : acceptée par l'API, aucun effet.
8. **Annexe A** : 2 × (4 CPU + 16 Gi) en requests = 8 CPU et 32 Gi ; pas de limits, de namespace ni d'annotation ; image `polinux/stress` sans tag ; c'est un générateur de charge, pas un moteur de stats.
   - **Petite VM (2 vCPU par défaut)** : 4 CPU > 2 → Pending `Insufficient cpu` quelle que soit la RAM.
   - **VM du PC fixe (16 Go, 6 vCPU, cluster 14 Go)** : le CPU passe pour 1 Pod (pas pour 2 : 8 > 6), mais **16 Gi > 14 Go** → les 2 Pods restent Pending `Insufficient memory`. « Une fois le service en fonctionnement » n'arrive jamais : c'est la réponse à la DSI.
   - **Mode charge** : CHARGE = moitié de la mémoire du cluster (`7G` pour 14 Go). 2 réplicas × 50 % = **100 % de la mémoire** → OOM ou éviction, Prometheus et WordPress compris.
   - **Garde-fous** : un LimitRange ou un ResourceQuota posé sur le namespace analytics **rejette le manifeste à l'admission**, ce qui contredit « tel quel ». À recommander après l'épreuve 7, ou à poser sur `kactus-xx` seulement.
9. **Drain sur 1 nœud** : tout est évincé (Argo et Prometheus aussi). Il faut `--ignore-daemonsets --delete-emptydir-data`. Pods Pending jusqu'à `uncordon`. Un PDB bloquerait le drain.
10. **`commonAnnotations`** se propage aux templates de Pods : changer la valeur déclenche un rollout.
11. **kube-bench sur Minikube** : beaucoup de contrôles non applicables (control plane conteneurisé). Distinguer : échec pertinent, non applicable, limite du lab.

## 5. Épreuves : attendu → conclusion DSI
| # | Ce que j'observe | Conclusion |
|---|---|---|
| 1 Dérive | scale manuel conservé 5 min (OutOfSync) ; le commit sans rapport remet 2 réplicas | sans self-heal, l'état dépend du hasard des commits → selfHeal, urgence par PR |
| 2 Rollback | v2 affichée, `git revert` → v1 après le polling (~3 min, pas instantané) ; avec latest, rien ne bouge | le rollback passe par Git, pas par `rollout undo` |
| 3 Persistance | article conservé (PVC) ; drain = site down et Pods Pending | données OK, maintenance impossible sans 2e nœud |
| 4 Compromission | **connexion BDD depuis le pod tiers probablement OK** malgré la policy (CNI par défaut) ; depuis le pod web : root, variables d'env, token SA, egress libre | policy acceptée ≠ policy appliquée → CNI compatible, runAsNonRoot, automount off, egress restreint, secrets en fichier plutôt qu'en env ; **corriger par commit et rejouer** |
| 5 Échange de dépôts | `git log -p --all -S`, gitleaks ; mon dépôt ne livre rien | secret poussé = secret brûlé → rotation |
| 6 Rapport complet | des dizaines de CVE (OS Debian) + misconfigs (root, FS en écriture) | « 0 vuln » était un artefact de filtre |
| 7 Charge | Pods analytics en **Pending** (CPU ou mémoire selon la VM) ; si les Pods tournaient : OOM, trous dans Grafana | sans gouvernance des ressources, un tiers met la prod en danger → quotas et limits |

## 6. Trajets (carnet B.2)
- **Requête** : navigateur → IP Minikube:NodePort → kube-proxy → Service → Pod WordPress → CoreDNS → Service base → (NetworkPolicy, si CNI) → Pod base:3306 → PVC/PV hostPath.
- **Commit** : push → GitHub → CI (build, Trivy épinglé, push, bump tag) → repo-server Argo (polling ~3 min, kustomize build) → application-controller (diff/apply) → API server/etcd → Deployment → nouveau ReplicaSet → scheduler → kubelet pull → readiness OK → Endpoints.

## 7. À savoir par cœur pour le partiel
1. Réplicas ≠ HA (BDD) ; 1 nœud ≠ 99,99 %.
2. `latest` = ni reproductible ni rollbackable ; même problème pour un tag d'Action GitHub (Trivy).
3. Secret K8s = base64 ; dépôt public = fuite éternelle ; remède = chiffrement + rotation.
4. Auto-sync ≠ self-heal.
5. NetworkPolicy sans CNI compatible = décor.
6. « 0 vuln » = rapport filtré ; le scanner est lui-même une cible.
7. requests = ordonnancement (Pending), limits = plafond (OOM, voisin bruyant).
8. Annexe A : requests > capacité du nœud → Pending (CPU sur petite VM, mémoire sur la VM 14 Go) ; mode charge = 100 % de la RAM.
9. Contrôler le **rendu** Kustomize, pas les fichiers source.
10. Un écart à une exigence n'est valable que s'il est **écrit** dans le journal.

## 8. Commandes Phase 1
```bash
minikube start --memory=$(( $(free -m | awk '/^Mem:/{print $2}') - 2048 ))
kubectl describe node | grep -A5 Capacity          # relever CPU/RAM réels
docker build --build-arg VERSION=tb1 -t <user>/kactus-web:tb1 app
docker push <user>/kactus-web:tb1
kubectl kustomize k8s                               # vérifier ns, annotation, images, absence de secret
kubectl apply --dry-run=server -k k8s               # le namespace doit exister
kubectl apply -k k8s                                # avant Argo uniquement
kubectl -n kactus-tb delete pod -l app=wordpress --force --grace-period=0
# Test épreuve 4 (avant / après) :
kubectl -n default run t --rm -it --restart=Never --image=busybox:1.36 -- nc -zv -w3 mysql.kactus-tb.svc.cluster.local 3306
```
