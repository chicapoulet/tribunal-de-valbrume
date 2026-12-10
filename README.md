# Tribunal de Valbrume

Jeu de gestion en français où l'on préside le tribunal d'une ville. Chaque jour, des accusés comparaissent : vols, braquages, piratages, détournements de fonds, incivilités absurdes et cas de conscience. On compose son jugement en cumulant les sanctions, et la ville réagit : criminalité, prix de l'immobilier, commerces, tourisme, opinion publique et budget.

## Fonctionnalités

- 49 types de délits répartis en 7 familles, plus de 120 scénarios, 18 cas de conscience
- Dossiers détaillés : accusé, victime, préjudice, lieu, preuves, contexte, déclaration à la barre
- Sanctions cumulables et réglables : prison, sursis, bracelet, TIG, amende, indemnisation, saisie, interdictions, peines abolies
- Effets domino entre délits, récidives, erreurs judiciaires, mutineries, journal du soir
- 4 niveaux de difficulté et un mode personnalisé, mandat de 1 à 9 999 jours ou infini
- 4 sauvegardes automatiques, renommables et supprimables
- Installable sur mobile, fonctionne hors connexion

## Jouer

Le jeu tient dans un seul fichier `index.html`, sans dépendance ni compilation.

- **En ligne** : activez GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root), puis ouvrez `https://<votre-pseudo>.github.io/tribunal-de-valbrume/`.
- **En local** : ouvrez `index.html` dans un navigateur.

## Installer sur mobile

- **iPhone (Safari)** : bouton Partager → « Sur l'écran d'accueil ».
- **Android (Chrome)** : menu ⋮ → « Installer l'application » ou « Ajouter à l'écran d'accueil ».

Le jeu s'ouvre alors en plein écran comme une application, et reste jouable sans connexion.

## Structure

```
index.html              le jeu complet
manifest.webmanifest    nom, icônes et couleurs de l'application
sw.js                   service worker (mode hors connexion)
icons/                  icônes de l'application
```
