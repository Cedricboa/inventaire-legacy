# Audit d'inventaire-legacy

Audit fait le 16/12/2026, sans rien modifier.

## 1. Un secret est dans le dépôt
- Où : le fichier .env (clé PAIEMENT_API_KEY), ajouté au commit « fix ».
- Problème : toute personne qui récupère le dépôt peut lire la clé. Le supprimer avec git rm ne suffit pas, il reste dans l'historique.
- Solution : l'effacer de tout l'historique avec git filter-repo avant de publier, l'ignorer avec .gitignore, et fournir un .env.example vide.

## 2. Un fichier compilé est versionné
- Où : target/Panier.class, commit « fix 2 ».
- Problème : ce fichier est généré par javac, ce n'est pas du code source. Il alourdit le dépôt et crée des conflits.
- Solution : le supprimer et ignorer target/ et *.class.

## 3. Une copie de sauvegarde traîne
- Où : src/Panier.java.bak, commit « fix 2 ».
- Problème : c'est un doublon du code, Git garde déjà l'historique.
- Solution : le supprimer et ignorer *.bak.

## 4. Les messages de commit ne veulent rien dire
- Où : init, modifs, fix, fix 2, final, final VRAI, wip, taux, ça marche ???
- Problème : on ne sait pas ce que fait un commit sans l'ouvrir.
- Solution : imposer un format clair (Conventional Commits) dans CONTRIBUTING.md.

## 5. Il n'y a pas de .gitignore
- Où : à la racine du dépôt.
- Problème : c'est pour ça que .env, target/ et le .bak ont été commités.
- Solution : ajouter un .gitignore.

## 6. Deux identités pour la même personne
- Où : `Marc Durand <marc.durand@perso.example>` et `m.durand <m.durand@ecole.example>`.
- Problème : l'historique et les stats (`git shortlog`) comptent une personne en trop.
- Solution : ajouter un fichier `.mailmap` pour regrouper les deux identités.

## 7. Une branche inutile traîne
- Où : branche `test-marc` avec un commit `wip` (`// essai` dans `Stock.java`).
- Problème : ça encombre le dépôt et on ne sait pas si c'est utile.
- Solution : vérifier `git log main..test-marc` puis supprimer la branche.

## 8. Deux branches touchent la même ligne
- Où : branches `arrondi` et `nouvelle-tva` sur le `return` de `Panier.totalTtc()`.
- Problème : conflit de fusion certain et choix de taux de TVA pas validé.
- Solution : demander au commanditaire puis trancher proprement via une PR.

## 10. Manque de documentation
- Où : absence de `README.md`, `CONTRIBUTING.md`, `LICENSE`, et tâches laissées dans `notes.txt`.
- Problème : on ne sait pas comment lancer le projet, contribuer ni quelle licence s'applique.
- Solution : créer `README.md`, `CONTRIBUTING.md` et `LICENSE` au J1, et passer `notes.txt` en issues.

## 11. Aucune version publiée et affichage TTC non arrondi
- Où : pas de tag/release ni `CHANGELOG.md` ; `Panier.totalTtc()` affiche `18.599999999999998`.
- Problème : aucun suivi de version et un montant client pas arrondi au centime.
- Solution : faire le `CHANGELOG.md`, la release `v1.0.0` et corriger l'arrondi avec le taux validé.

Hors périmètre v1.0.0 : taux de TVA codé en dur, `Stock.sortir()` qui accepte une quantité négative, et absence de tests automatisés.

Conservé volontairement : `.depot` (identifiant propre au dépôt généré pour le binôme).

## Si le dépôt avait déjà été public
Purger l'historique ne suffit plus car un secret exposé publiquement peut être copié ou aspiré très vite :
1. Révoquer immédiatement la clé `PAIEMENT_API_KEY` et en générer une nouvelle.
2. Vérifier les logs du fournisseur pour voir si la clé a été utilisée.
3. Réécrire l'historique, forcer le push (`--force`) sur branches/tags et demander à chacun de re-cloner proprement.
4. Contacter le support GitHub si besoin pour purger les caches/références liées aux PR.
5. Activer le secret scanning / push protection et documenter l'incident.
