# Portfolio - Janna PILAUD

Site web portfolio présentant mon parcours, mes compétences, mes autoformations et mes projets en tant qu'étudiante en 1re année de BTS SIO (option SLAM).

**Voir le portfolio en ligne :** [https://janna0508.github.io/portfolio/](https://janna0508.github.io/portfolio/)

## Fonctionnalités
- **Barre latérale fixe :** navigation rapide vers toutes les sections (*Accueil*, *À propos*, *Parcours*, *Compétences*, *Autoformations*, *Projets*, *Contact*) et accès direct au CV.
- **Frise chronologique (`Parcours`) :** présentation de mes formations et expériences avec fenêtres modales (`<dialog>`) pour détailler le BTS SIO option SLAM et le Bac STI2D spécialité SIN.
- **Compétences et autoformations :** organisation par catégories (*Développement Web & Applications*, *Bases de données*, *Outils & Environnements*, *Méthodes de conception*) et suivi de la formation *CS50x*.
- **Section Projets :** répartition entre projets scolaires, professionnels et personnels avec badges de statut/année, mots-clés techniques et modales d'information pour les projets non encore publiés.
- **Formulaire de contact et accessibilité :** formulaire connecté à Formspree, labels masqués pour lecteurs d'écran (`.sr-only`), icônes décoratives avec `aria-hidden="true"` et indicateurs de focus clavier (`:focus-visible`).
- **Responsive design :** adaptation de la mise en page sur tablette et mobile via des media queries.

## Technologies utilisées
- **HTML5** (balises sémantiques `<nav>`, `<main>`, `<section>`, `<aside>`, `<article>`, `<dialog>`, attributs d'accessibilité)
- **CSS3** (variables CSS `:root`, Flexbox, Grid, media queries, `:focus-visible`)
- **Formspree** (envoi du formulaire de contact)

## Structure du projet
- `index.html` : structure et contenu de l'ensemble du portfolio
- `style.css` : charte graphique, mise en page, accessibilité et adaptation responsive
- `pictures/` : photo de profil et captures d'aperçu des projets personnels
- `logos/` : logos des outils, méthodes et organismes de formation
- `docs/` : CV au format PDF

## Évolutions envisagées
- Ajouter les liens et descriptions des projets scolaires et professionnels au fur et à mesure de leur réalisation en 2026 et 2027.
- Maintenir et enrichir le portfolio avec de nouveaux projets personnels et autoformations.