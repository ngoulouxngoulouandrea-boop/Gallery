# README – Branche dev – Gallery

Cette documentation décrit la version actuelle du projet sur la branche dev. Il s’agit d’une galerie d’images responsive, développée en HTML et CSS, destinée à présenter une sélection de vues et de monuments de Brazzaville, République du Congo. Le projet met en avant une mise en page moderne, des cartes d’images avec superposition de texte et un comportement adaptatif selon la taille d’écran.

## Aperçu

voici un aperçu de mon application:
![alt text](image.png)

## 1. Objectif du projet

L’objectif principal de cette galerie est de créer une expérience visuelle simple, élégante et responsive pour afficher plusieurs photos de manière organisée. Le design repose sur une structure de grille qui met en valeur une image principale et plusieurs images secondaires autour d’elle.

## 2. Vue d’ensemble du projet

Le projet est une page unique contenant une galerie de cartes d’images. Chaque carte affiche :

- une image ;
- un titre ;
- une courte description.

Lorsqu’on survole une carte, l’image se zoom légèrement et une superposition sombre apparait avec le texte correspondant.

## 3. Fonctionnalités principales

### 3.1 Galerie en grille responsive

La galerie est construite à partir d’un conteneur principal utilisant CSS Grid. La disposition change automatiquement selon la largeur de l’écran :

- sur grand écran : 3 colonnes ;
- sur tablette : 2 colonnes ;
- sur mobile : 1 colonne.

### 3.2 Carte mise en avant

Une carte particulière est définie avec la classe featured. Elle occupe plus d’espace dans la grille, ce qui lui donne un rôle visuel dominant dans l’affichage global.

### 3.3 Effet de survol

Chaque carte comprend :

- un zoom progressif sur l’image ;
- une superposition sombre avec un texte centré ;
- une transition douce pour améliorer le rendu visuel.

### 3.4 Chargement paresseux des images

Les images utilisent l’attribut loading="lazy", ce qui permet de réduire le temps de chargement initial de la page, particulièrement utile lorsque la galerie comporte beaucoup d’images.

## 4. Structure des fichiers

Le projet contient actuellement :

- index.html : structure HTML de la galerie ;
- style.css : styles et responsive design ;
- images/ : dossier contenant les images utilisées par la galerie ;
- README.md : documentation du projet.

## 5. Structure HTML

Le fichier index.html est organisé autour d’un conteneur principal .gallery contenant plusieurs blocs .card. Chaque carte contient :

- une balise img ;
- une div overlay pour afficher le texte au survol.

La structure est volontairement simple afin d’être facile à maintenir et à adapter.

## 6. Style et mise en page

Le fichier CSS définit :

- un reset global ;
- un fond clair pour la page ;
- une grille fluide pour les cartes ;
- des bordures arrondies ;
- une superposition sombre sur les images au survol.

Le design privilégie la lisibilité et l’harmonie visuelle. Les cartes sont sobres, mais l’effet de transition rend la galerie plus dynamique.

## 7. Comportement responsive

La galerie s’adapte de manière progressive selon la résolution :

- sur grand écran : la grille s’affiche sur trois colonnes avec une image principale plus grande ;
- sur tablette : la mise en page devient plus compacte ;
- sur téléphone : l’ensemble passe en une seule colonne pour éviter un rendu trop dense.

Cette approche garantit une bonne expérience utilisateur sur tous les appareils.

## 8. Technologies utilisées

Le projet utilise :

- HTML5 pour la structure ;
- CSS3 pour le layout, les animations et le responsive ;
- aucune logique JavaScript n’est nécessaire pour cette version.

## 9. Contenu présenté

La galerie met en avant plusieurs lieux emblématiques de Brazzaville, notamment :

- Brazzaville ;
- le pont sur le fleuve Congo ;
- le mémorial Pierre Savorgnan ;
- la basilique Sainte-Anne ;
- la cathédrale du Sacré-Cœur ;
- le stade de La Concorde ;
- la tour Nabemba ;
- les tours jumelles ;
- Brazzamall ;
- l’Akienie Academy.

Cet ensemble donne une vision culturelle et urbaine de la ville, ce qui renforce l’intérêt visuel du projet.

## 10. Comment ouvrir le projet

Pour visualiser la galerie :

1. ouvrir le dossier du projet ;
2. ouvrir index.html dans un navigateur ;
3. si nécessaire, utiliser un serveur local simple pour un rendu plus stable.

## 11. Points forts de la branche dev

La branche dev apporte une version plus soignée et plus visuelle du projet initial :

- mise en page plus structurée ;
- effet de survol amélioré ;
- galerie réellement responsive ;
- intégration de plusieurs images avec un rendu élégant.

## 12. Améliorations possibles

Les améliorations futures pourraient inclure :

- l’ajout de catégories ou de filtres ;
- une lightbox pour afficher une image en plein écran ;
- une navigation par carousel ;
- un chargement plus optimisé avec lazy loading avancé.

## 13. Conclusion

Cette version de la branche dev propose une galerie d’images moderne, attrayante et responsive. Elle illustre bien la capacité du HTML/CSS pur à créer des interfaces visuelles convaincantes sans dépendre de bibliothèques externes.
