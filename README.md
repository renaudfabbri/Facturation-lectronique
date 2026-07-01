# La facture électronique — mini-site (ATRIUM Insertion · AGIR)

Guide simple (niveau A1/A2) sur la réforme de la **facturation électronique** (2026–2027)
pour les micro-entrepreneurs, réalisé par **ATRIUM Insertion** dans le cadre du programme **AGIR**.

## Contenu du site

Le site a **une page de garde + 3 sous-pages**, reliées par un menu :

- `index.html` — **Page d'accueil** : la vidéo « Tout savoir sur la facturation électronique » + le menu.
- `comprendre.html` — **1 · Qu'est-ce que la facturation électronique ?** (c'est quoi, les 2 dates, qui est concerné).
- `abby.html` — **2 · Abby** (présentation de la plateforme + parcours d'inscription en 7 étapes + points à surveiller).
- `aide.html` — **3 · Où vérifier, qui contacter** (impots.gouv.fr, numéro national, Référent Pro AGIR, CitésLab).

Chaque page est **autonome** : les deux logos (ATRIUM Insertion et AGIR) sont intégrés dedans (base64),
et le style (CSS) est inclus dans chaque fichier. Il suffit donc de déposer les **4 fichiers `.html`**.

## Mettre en ligne sur GitHub Pages (gratuit)

1. **Créer un dépôt** sur GitHub (*New repository*), ex. `facture-electronique`, en **Public**.
2. **Ajouter les fichiers** : *Add file → Upload files*, glissez les 4 fichiers `.html` (et ce README si vous voulez). *Commit changes*.
3. **Activer Pages** : *Settings → Pages* → **Source : Deploy from a branch**, **Branch : `main`**, dossier **`/ (root)`**. *Save*.
4. Après ~1 minute, l'adresse s'affiche : `https://VOTRE-IDENTIFIANT.github.io/facture-electronique/`
   La page d'accueil est `index.html` (chargée automatiquement).

### En ligne de commande (optionnel)

```bash
git init
git add index.html comprendre.html abby.html aide.html README.md
git commit -m "Mini-site facture électronique"
git branch -M main
git remote add origin https://github.com/VOTRE-IDENTIFIANT/facture-electronique.git
git push -u origin main
# puis Settings → Pages (branch main, /root)
```

## Modifier

- **Le texte / la structure** : les 4 pages sont générées par `build_site.py`. Modifiez ce script (une seule source
  pour l'en-tête, le menu, le pied de page et le contenu), puis relancez `python3 build_site.py`.
  Vous pouvez aussi éditer directement chaque `.html` (le contenu est en clair).
- **Les couleurs** : bloc `:root { --ink … --teal … }` en haut de chaque page.
- **La vidéo** : identifiant YouTube `FoXJq-GfFrg` (dans `index.html` et dans `build_site.py`).

## Bon à savoir

- La **vidéo** et les **polices** (Bricolage Grotesque + Inter, via Google Fonts) se chargent quand l'internaute a une
  connexion. Sans connexion, des polices système équivalentes prennent le relais.
- Le site est **responsive** (téléphone), respecte le **mouvement réduit** et le **focus clavier**, et reste lisible sans JavaScript.
- C'est un **document d'information**, sans valeur officielle. La source fait foi : economie.gouv.fr, impots.gouv.fr.
