# tolph-shop-site

Site statique de **tolphshop.com**, publié avec GitHub Pages (branche `main`,
racine du dépôt). Aucun outil de construction : les fichiers sont servis tels
quels.

## Contenu

| Fichier | Adresse | Rôle |
| --- | --- | --- |
| `index.html` | https://tolphshop.com/ | Accueil : présentation, lien Google Play, liens vers les deux pages, contact. |
| `confidentialite/index.html` | https://tolphshop.com/confidentialite/ | Politique de confidentialité (section `#suppression` comprise). |
| `suppression-compte/index.html` | https://tolphshop.com/suppression-compte/ | Demande de suppression de compte sans ouvrir l'application. |
| `404.html` | toute adresse inconnue | Page introuvable. |
| `style.css` | `/style.css` | Feuille de style commune. |
| `CNAME` | — | Domaine personnalisé `tolphshop.com` pour GitHub Pages. |
| `.nojekyll` | — | Désactive Jekyll : fichiers servis sans transformation. |

Les deux adresses ouvertes par l'application (source unique :
`lib/core/config/tolph_links.dart` du projet Tolph Shop) sont **exactement**
`https://tolphshop.com/confidentialite/` et
`https://tolphshop.com/suppression-compte/`, barre finale comprise : ne jamais
renommer ces dossiers. Elles sont aussi déclarées dans la Play Console.

## Règles

- Français ; HTML et CSS statiques ; **aucune ressource externe** (ni police
  en ligne, ni script, ni statistiques, ni cookies) ; polices système.
- Couleurs de l'application : émeraude `#0F5A45` et `#06241C`, or `#F5C451`,
  fond `#F6F8F5`, texte `#0B2A21`. Contraste d'au moins 4,5:1 ; lisible à
  320 px de large. Logo « Panier-T » en SVG intégré dans chaque page.
- **Règle Google Play** : aucune page ne parle des tarifs de l'application, de
  ses offres commerciales ni de leur règlement, et aucun lien n'y mène.
  Vérifier avant chaque envoi avec la recherche de mots interdits du lot 5b
  (étape 5).
- Contact sur chaque page : support@tolphshop.com et assistance WhatsApp
  +224 612 03 74 59 (numéro de `lib/core/config/tolph_contact.dart`).
- Liens internes en chemins absolus (`/style.css`, `/confidentialite/`) :
  `404.html` est servie à n'importe quelle profondeur.

## Mettre à jour une page

1. Modifier le fichier HTML (par exemple `confidentialite/index.html`).
2. Pour la politique : changer la date « Dernière mise à jour » ; si la
   suppression de compte change, mettre à jour **à la fois** la section
   `#suppression` de la politique et `suppression-compte/index.html`.
3. En-tête, pied de page et icône sont recopiés dans chaque page : une
   modification de l'un se reporte dans les quatre fichiers HTML.
4. Aperçu local : `python3 -m http.server 8000` à la racine du dépôt, puis
   http://localhost:8000/confidentialite/ (largeur 320 px dans les outils du
   navigateur).
5. Commit, puis `git push` : GitHub Pages republie en une à deux minutes.
6. Contrôle : `curl -I https://tolphshop.com/confidentialite/` → `200`.
