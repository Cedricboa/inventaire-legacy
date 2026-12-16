\# Journal — inventaire-legacy



Binôme : Cédric (Cedricboa), Samuel



\## J1 — 16/12/2026



\- 15h34 Dépôt créé avec `bash creer-depot.sh`.

\- Hash du premier commit : `fc19f675448963f193b8d4a2307c8efef91f1fd8`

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

- 15h57 Secret .env retiré de tout l'historique avec git filter-repo. Tous les hash sauf le premier ont changé. git log --all -- .env ne renvoie plus rien.
- 16h38 J1 terminé : travail de Samuel intégré (fast-forward). 4 commits chacun.
