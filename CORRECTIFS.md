# Correctifs mis en œuvre après chaque épreuve

Livrable demandé par le cahier des charges (section V). Règle : si une épreuve échoue, trouver la décision en cause, corriger par un commit, rejouer.

| Épreuve | Problème constaté | Décision en cause | Correctif (commit) | Rejouée ? |
|---|---|---|---|---|
| 1. Dérive | `scale` manuel à 5 conservé plus de 3 min, puis effacé au hasard du commit suivant | Sync sans auto-correction (exigence DSI) | selfHeal + prune activés (D5) | Oui : dérive annulée en ~2 s |
| 2. Rollback | Réussite trompeuse : le disque couvrait tout `/var/www/html`, le code n'était jamais remplacé, seule la variable de version changeait | Volume du site trop large | Disque limité à `wp-content/uploads`, image `tb3` (D7) | À rejouer : tb3 → tb4 → `git revert` |
| 3. Persistance et maintenance | Drain du nœud unique : site et Argo CD coupés | 1 seul nœud (contrainte du TP) | Pas de correctif possible sur 1 nœud. Recommandation : 2-3 nœuds, anti-affinité, PodDisruptionBudget | Non applicable |
| 4. Compromission | Base joignable depuis un Pod étranger (`open`) | CNI par défaut sans NetworkPolicy | Calico à la reconstruction (D6) | À rejouer (attendu : `timed out`) |
| 4. Compromission | Conteneur du site en root | Pas de `securityContext` | `runAsNonRoot`, uid 33, capacités supprimées, `allowPrivilegeEscalation: false` | À rejouer (`id`) |
| 4. Compromission | Mot de passe de la base en clair dans `env` | Secret injecté en variable d'environnement | Secret monté en fichier (`*_FILE`) (D2) | À rejouer (`env`) |
| 4. Compromission | Jeton du compte de service lisible | Montage automatique du jeton | `automountServiceAccountToken: false` | À rejouer (`ls /var/run/secrets/kubernetes.io`) |
| 4. Compromission | Accès Internet depuis le Pod du site (HTTP 200) | Pas de règle de sortie | Tout interdit par défaut + sortie limitée à la base et au DNS (D4) | À rejouer avec Calico |
| 5. Échange de dépôts | À jouer avec un camarade | — | Aucun secret dans l'historique (vérifié avec `git log -p --all`) | À faire |
| 6. Rapport complet | À jouer | Exigence « 0 vulnérabilité » | Rapport complet en artefact CI (D8), CI épinglée par SHA (D9) | À faire |
| 7. Charge | Prévu : Pods de l'annexe A en Pending | Réservations de l'éditeur > capacité du cluster | Réponse à la DSI (D12) | À faire |
