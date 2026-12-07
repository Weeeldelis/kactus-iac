# Note : comparaison des réponses d'IA (conversation du 22/11/2026)

Tom a fait répondre plusieurs IA au même prompt sur Kactus, puis a demandé à Claude de les juger.

- Meilleure base : la réponse d'Opus. La plus fidèle au sujet : le guide `guide-kactus-iac-fr.md`.
- À rejeter : la réponse « Deepthink », qui mettait des secrets en clair dans un dépôt public.
- Résultat : `kactus-synthese.md` (à la racine du dépôt).

Points clés retenus :
- `minikube start --memory=<VM-2Go>` seulement ; annotation `dsi.kactus/dossier: KCT-2026-1911` ; namespace `kactus-<initiales>` ; tag `<initiales>-v1` ; `revisionHistoryLimit: 7`.
- Annexe A : 4 CPU demandés alors que Minikube n'en a que 2 par défaut, donc des Pods en Pending.
- Auto-sync n'est pas self-heal.
- NetworkPolicy sans effet sans un CNI compatible.
- Trivy : compromission de la chaîne d'approvisionnement (CVE-2026-33634, 19 mars 2026), vérifiée sur des sources publiques.
