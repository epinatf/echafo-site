# Echafo — site echafo.fr

Site de devis d'échafaudage en ligne, en deux parcours :

- `index.html` → **echafo.fr** : particuliers et visiteurs non identifiés. Formulaire en 2 étapes (projet, puis estimation et rappel), sur une seule page sur ordinateur.
- `pro/index.html` → **echafo.fr/pro/** : artisans. Sans compte : le SIRET est recherché dans la base publique Sirene (API Recherche d'entreprises), le métier est déduit du code NAF et pré-coche les équipements.
- `assets/echafo.css` : styles communs aux deux pages.

Les demandes partent par Formspree (même formulaire, objet préfixé `[Particulier]` ou `[PRO]`).
Les tarifs indicatifs sont dans l'objet `CONFIG` en haut du script de chaque page.

Hébergé avec GitHub Pages (branche `main`), domaine `echafo.fr`. Les domaines echafo.pro et echafo.com se redirigent chez le registrar (OVH), pas ici.
