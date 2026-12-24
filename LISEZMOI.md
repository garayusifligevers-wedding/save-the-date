# Save the date : mise en ligne

Le site = `index.html`, `photo.jpg` (en couleur) et `save-the-date.ics` (le fichier agenda Apple/Outlook). `photo-noir-et-blanc.jpg` est en option (pour revenir au noir et blanc, renommez-la en `photo.jpg`).

À modifier dans `index.html` : `const ENDPOINT = ""` (étape 2).

## 1. Mettre le site en ligne avec GitHub Pages (gratuit)

1. Créer un compte sur github.com.
2. **New repository** → nom par ex. `save-the-date` → Public → Create.
3. **Add file → Upload files** → glisser `index.html`, `photo.jpg`, `save-the-date.ics` → Commit.
4. **Settings → Pages** → Source : *Deploy from a branch* → Branch : `main` / `(root)` → Save.
5. Après 1 à 2 minutes, le site est en ligne : `https://VOTRE-NOM.github.io/save-the-date/`

(Option : acheter un nom de domaine, ex. `prenom-et-prenom.be`, et le brancher dans Settings → Pages → Custom domain.)

## 2. Enregistrer les noms et e-mails dans un Google Sheet

GitHub Pages n'héberge que des pages "statiques" : il ne peut pas stocker les réponses. On envoie donc le formulaire vers un Google Sheet.

1. Créer un Google Sheet vide (ex. « Invités mariage »).
2. **Extensions → Apps Script** → effacer le contenu → coller `apps-script.gs` → Enregistrer.
3. **Déployer → Nouveau déploiement** → type *Application Web*
   - Exécuter en tant que : **Moi**
   - Qui a accès : **Tout le monde**
   → Déployer → autoriser l'accès → copier l'URL (`https://script.google.com/macros/s/.../exec`).
4. Dans `index.html`, coller cette URL : `const ENDPOINT = "https://script.google.com/macros/s/.../exec";`
5. Ré-uploader `index.html` sur GitHub. Tester avec votre propre e-mail : une ligne doit apparaître dans le Sheet.

Le Sheet peut ensuite être exporté en CSV pour envoyer la vraie invitation.

## Vie privée
Le dépôt GitHub étant public, la photo et le code sont visibles par qui a le lien, mais **pas** les adresses e-mail (elles sont seulement dans le Google Sheet, privé).
