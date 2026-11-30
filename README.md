# Echafo — site echafo.fr

Site de devis d'échafaudage en ligne, en deux parcours :

- `index.html` → **echafo.fr** : particuliers et visiteurs non identifiés. Formulaire en 2 étapes (projet, puis estimation et rappel), sur une seule page sur ordinateur.
- `pro/index.html` → **echafo.fr/pro/** : artisans. Sans compte : le SIRET est recherché dans la base publique Sirene (API Recherche d'entreprises), le métier est déduit du code NAF et pré-coche les équipements.
- `assets/echafo.css` : styles communs aux deux pages.

Les demandes partent par Formspree (même formulaire, objet préfixé `[Particulier]` ou `[PRO]`).
Les tarifs indicatifs sont dans l'objet `CONFIG` en haut du script de chaque page.

Hébergé avec GitHub Pages (branche `main`), domaine `echafo.fr`. Les domaines echafo.pro et echafo.com se redirigent chez le registrar (OVH), pas ici.

## SEO

- Pages de contenu (une par besoin) : `/echafaudage-facade/`, `/echafaudage-roulant/`, `/echafaudage-toiture/`, `/location-echafaudage-avec-montage/`, `/autorisation-voirie-echafaudage/`. Leurs boutons « Devis » renvoient vers l'accueil avec `?projet=…&formule=…&src=…` : le formulaire est pré-rempli et la demande Formspree contient `page_origine`, pour savoir quelle page a apporté le contact.
- `robots.txt` et `sitemap.xml` à la racine. **Ajouter toute nouvelle page au sitemap** (et mettre à jour `lastmod`).
- Chaque page a : canonical, Open Graph (image `assets/og-echafo.png`), favicon, données structurées JSON-LD (Organization, FAQPage, fil d'Ariane). Si vous modifiez une question de FAQ, modifiez aussi le JSON-LD en haut de la page.
- En-tête et pied de page sont répétés dans chaque page : une modification du menu ou du pied de page est à reporter partout.
- `/mentions-legales/` est en `noindex` et contient des champs « À compléter ».
