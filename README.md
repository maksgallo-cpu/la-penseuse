# La Penseuse — site de Noémie Siegrist

Site statique (HTML/CSS/JS, aucune dépendance, aucun build).

## Contenu du dossier

    index.html            page unique du site
    confidentialite.html  politique de confidentialité (nLPD)
    merci.html            page de confirmation après envoi du formulaire
    404.html              page d'erreur
    assets/logo.png       logo
    netlify.toml          configuration Netlify (en-têtes, cache, redirections)
    robots.txt            indexation
    sitemap.xml           plan du site
    .gitignore

## Mise en ligne : GitHub → Netlify

1. **Créer le dépôt GitHub**
   Sur github.com → *New repository* → nom : `la-penseuse` → *Create*.
   Puis, dans un terminal, à l'intérieur de ce dossier :

       git init
       git add .
       git commit -m "Site La Penseuse"
       git branch -M main
       git remote add origin https://github.com/VOTRE-COMPTE/la-penseuse.git
       git push -u origin main

   (Sans terminal : sur GitHub, *Add file → Upload files*, glissez tout le contenu du dossier.)

2. **Connecter Netlify**
   netlify.com → *Add new site → Import an existing project → GitHub* → choisir `la-penseuse`.
   Laisser *Build command* vide et *Publish directory* sur `.` → *Deploy*.
   Le site est en ligne en ~30 s sur une adresse `xxx.netlify.app`.

3. **Domaine personnalisé**
   Netlify → *Domain management → Add a domain*. Suivre les instructions DNS de votre registrar (Infomaniak, Hostpoint…). Le HTTPS est activé automatiquement.

4. **Après mise en ligne** — remplacer `https://VOTRE-DOMAINE.ch` dans `robots.txt` et `sitemap.xml`, et `href="/"` de la balise `canonical` dans `index.html` par l'adresse définitive.

## Formulaire de contact

Le formulaire utilise **Netlify Forms** (attribut `data-netlify="true"`) : aucun serveur à gérer.
Après le premier déploiement, Netlify le détecte automatiquement.

- Les messages arrivent dans Netlify → *Forms → contact*.
- Pour être averti par e-mail : Netlify → *Forms → Settings and usage → Form notifications → Add notification → Email notification*, adresse `noemiesiegrist.contact@gmail.com`.
- Un champ anti-spam invisible (`bot-field`) est déjà en place.
- 100 soumissions/mois incluses dans le plan gratuit.

## Modifier le site

Éditer `index.html` puis :

    git add . && git commit -m "màj" && git push

Netlify redéploie automatiquement à chaque push.

## À finaliser

- Photo portrait de Noémie (section « A propos ») et illustration du bas de page : remplacer les blocs prévus dans `index.html`.
- Lien Instagram : remplacer `https://instagram.com` par l'adresse réelle du compte.
- Les photos d'ambiance sont pour l'instant chargées depuis Unsplash. Pour un site plus rapide et indépendant, les télécharger dans `assets/` et remplacer les URL.
