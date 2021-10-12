## Direction du projet 
* Nom: No Regex
* Type: application web
* Date de lancement: --/--/---

## Contexte et définitions du projet
**Le besoin** : Aucune solution n’existe (ou très peu) pour l’élaboration de regex « no-code ».

**Le projet** : Concevoir la première version d’une interface utilisateur, permettant de construire des regex, par le biais de différentes propositions (bouton et/ou checkbox), conditionnées par les décisions/actions précédentes.

## Objectif du projet
**Utilitaire** : Permettre aux utilisateurs de construire une regex viable, par le biais d’enchevêtrement d’actions conditionnées.

**Pédagogique** : Les possibilités offertes ou non en fonction des conditions permettront de comprendre d’avantage la syntaxe / le fonctionnement. Les descriptifs pour chaque « possibilités » permettront également d’en apprendre davantage.

## Description fonctionnelle des besoins
* Définir l’ensemble des tâches / fonctionnalités en détail :
 * Lister les symboles de regex, puis les regrouper
 
   Exemple : Les quantifiers

   ![Quantifier & Alternation](https://cdn.discordapp.com/attachments/890671089863229520/892390737730216007/unknown.png "Quantifier & Alternation")

 * Découper en liste d’actions possible
 * Définir la dépendance de chacune des actions entre elles
Exemple : Y-a-t-il des actions rendu possible uniquement sous certaines conditions ?
Faire le prototypage d’une première version

## Périmètre du projet
L’application web s’adresse aux développeurs de tous niveaux et son utilisation entraînera de facto l’apprentissage des regex.

## Comment saurons-nous si le projet est réussi ?
Lorsque l’application web permettra de générer des regex, en couvant l’ensemble des possibilités.

L’ensemble des membres de l’équipe pourra mesurer l’avancement du projet et valider chaque étape franchie à chaque sprint.

## Contraintes
* Contraintes technologiques : 
  * Vue v.2 implanté via Vue-CLI (on prévoit un store, et le router ?),
  * Sass,
  * Librairie [Jest](https://jestjs.io/fr/)
* Contraintes de développement/organisationnelle : 
  * Développer en [TDD](https://fr.wikipedia.org/wiki/Test_driven_development), 
  * Utiliser la méthodologie [AGILE](https://fr.wikipedia.org/wiki/M%C3%A9thode_agile) pour la gestion du projet ([SCRUM](https://fr.wikipedia.org/wiki/Scrum_(d%C3%A9veloppement)) ?)
  * Développement [CI/CD](https://www.redhat.com/fr/topics/devops/what-is-ci-cd) (utilisation d’une [Pipeline](https://www.redhat.com/fr/topics/devops/what-cicd-pipeline))
  * Utiliser le modèle de branche [git-flow](https://www.atlassian.com/fr/git/tutorials/comparing-workflows/gitflow-workflow) (l’utilisation de [l’outils/plugin](https://git-flow.readthedocs.io/fr/latest/presentation.html) est à la convenance de chacun)
* Contraintes de temps :
  * Date de livraison : 3 mois

## Approbations
* Qui : L’ensemble de l’équipe sous couvert de l’avis du chef de projet
* Comment : Faire des reviews de code ?