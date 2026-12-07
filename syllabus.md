# Syllabus du module DORA : Mesurer la performance de livraison logicielle

## 1. Fiche signalétique

| Rubrique | Information |
|---|---|
| Intitulé du module | DORA : Mesurer la performance de livraison logicielle |
| Titre RNCP | RNCP40573, "Expert en informatique et systèmes d'information", niveau 7 |
| Certificateur | 3W ACADEMY |
| Bloc visé | RNCP40573BC06, "Concevoir et déployer des infrastructures DevOps automatisées" (bloc optionnel) |
| Durée | 2 jours, soit 14 heures |
| Mode de déroulement | Mixte : la formation peut se dérouler en présentiel, à distance ou en mode mixte |
| Encadrement | Formation animée par un formateur ou une formatrice, sur place ou à distance selon le mode retenu |
| Version du cours documentée | v1.3.2 |
| Dépôt du cours | https://github.com/DiginamicAcademy/DORA-Metrics |
| Fiche France Compétences | https://www.francecompetences.fr/recherche/rncp/40573/ |
| Mise à jour | 7 décembre 2026 |

## 2. Public visé

Ce module s'adresse aux personnes qui préparent le titre RNCP40573 "Expert en informatique et systèmes d'information" (niveau 7) et qui suivent le bloc optionnel BC06 "Concevoir et déployer des infrastructures DevOps automatisées".

## 3. Prérequis

- Git 2.30 ou plus ; vérification : `git --version`.
- Python 3.9 ou plus ; vérification : `python --version`, ou `py --version` sous Windows.
- Un compte GitHub, nécessaire pour le fork et le jeton d'accès utilisés pendant le TD.
- Un poste de travail disposant d'un accès à Internet.

La création du jeton GitHub est guidée pas à pas au début du TD. Le collecteur ne dépend que de la bibliothèque standard de Python : aucune bibliothèque supplémentaire n'est à installer.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin du module, l'apprenant ou l'apprenante sait :

1. Énoncer les cinq métriques DORA et les définir sans ambiguïté opérationnelle.
2. Expliquer pourquoi la recherche DORA sépare le débit et l'instabilité, et pourquoi "vitesse contre qualité" est un faux dilemme.
3. Instrumenter une chaîne de livraison pour produire ces métriques à partir des données déjà présentes dans le système de gestion de version (Git), la CI/CD (GitHub, GitLab) et l'outil de suivi d'incidents.
4. Interpréter les résultats sans tomber dans les pièges classiques : loi de Goodhart, comparaisons entre équipes, évaluation individuelle.
5. Choisir les *capabilities* à travailler en priorité selon le profil de contrainte de l'équipe.

### Contribution au bloc BC06

Le module travaille les compétences suivantes du bloc BC06 :

- Analyser l'infrastructure et les processus de développement existants, en évaluant les besoins en automatisation et en intégration continue, afin d'élaborer une stratégie DevOps alignée sur les objectifs business et l'éco-responsabilité.
- Concevoir et implémenter des pipelines CI/CD en utilisant des outils d'automatisation et des pratiques GitOps, afin d'optimiser le cycle de développement tout en garantissant la qualité et la sécurité du code.
- Mettre en œuvre une stratégie de monitoring et d'observabilité en implémentant des outils de surveillance et d'analyse, afin d'anticiper les incidents et d'optimiser les performances des applications.

L'analyse des processus existants est conduite à partir des métriques de livraison et de leurs sources. La conception et l'implémentation de pipelines CI/CD sont travaillées en émettant des évènements de déploiement depuis GitHub Actions et GitLab CI, puis en instrumentant un fork. La stratégie de monitoring et d'observabilité porte sur l'instrumentation des déploiements et des incidents, sur le rattachement d'un incident au déploiement qui l'a causé et sur la mesure du temps de restauration.

## 5. Programme minuté

Chaque journée se déroule de 9h00 à 12h30 et de 13h30 à 17h00, soit 7 heures d'enseignement, avec une pause déjeuner de 12h30 à 13h30.

### Jour 1, 7 heures

| Séquence | Contenu | Début | Fin |
|---|---|---|---|
| Accueil et cadrage | Présentation du module, des objectifs et du déroulé ; tour de table. | 9h00 | 9h15 |
| Chapitre 1, Origines et évolutions | De 2014 à 2026 : les variables initiales, la dualité débit/stabilité, le passage de quatre à cinq métriques, le recentrage sur l'IA. | 9h15 | 10h00 |
| Chapitre 2, Les cinq métriques | Change lead time, deployment frequency, failed deployment recovery time, change fail rate et deployment rework rate : définitions, formules et pièges de calcul. | 10h00 | 11h30 |
| Pause | | 11h30 | 11h45 |
| Chapitre 3, Ce que DORA ne mesure pas | Fiabilité, métriques produit, SPACE, DevEx et cartographie du flux de valeur : ce que les cinq métriques ne mesurent pas. | 11h45 | 12h30 |
| Pause déjeuner | | 12h30 | 13h30 |
| Chapitre 4, Repères de performance | Niveaux elite, high, medium et low, distribution 2024, sept profils de 2025 et lecture non isolée des métriques. | 13h30 | 14h15 |
| Pause | | 14h15 | 14h30 |
| Chapitre 5, Instrumenter la chaîne | Les trois sources d'évènements, le contrat de définitions, l'émission depuis GitHub Actions et GitLab CI, la requête SQL de référence et les outils disponibles. | 14h30 | 16h45 |
| Synthèse de la journée | Points clés, questions et préparation du TD. | 16h45 | 17h00 |
| **Total** | **7 heures d'enseignement** | | |

### Jour 2, 7 heures

| Séquence | Contenu | Début | Fin |
|---|---|---|---|
| Retour sur la journée 1 | Questions, rappels et articulation avec le TD. | 9h00 | 9h15 |
| Chapitre 6, Améliorer | Catalogue de capabilities, boucle d'amélioration et réduction de la taille des lots. | 9h15 | 10h05 |
| Chapitre 7, Pièges et anti-patterns | Loi de Goodhart, interdit de l'évaluation individuelle et erreurs d'implémentation fréquentes. | 10h05 | 10h45 |
| Pause | | 10h45 | 10h55 |
| Chapitre 8, DORA et l'IA | L'IA comme amplificateur, adoption et confiance, sept capabilities et paradoxe de la plateforme. | 10h55 | 11h30 |
| TD, phase 0 : le contrat | Remplir le contrat de définitions avant tout outil et figer les définitions. | 11h30 | 11h50 |
| TD, phase 1 : reconnaissance | Explorer les environnements et les statuts de déploiement dans l'API GitHub. | 11h50 | 12h30 |
| Pause déjeuner | | 12h30 | 13h30 |
| Pause du TD | | 13h30 | 13h45 |
| TD, phase 2 : collecte outillée | Lancer le collecteur sur un dépôt réel et obtenir les premiers chiffres. | 13h45 | 14h35 |
| TD, phase 3 : le proxy | Approximer les incidents par un label, confronter le résultat à l'interface GitHub. | 14h35 | 15h15 |
| TD, phase 4 : produire la donnée | Instrumenter un fork : pipeline de déploiement, incident simulé et rattaché, nouvelle mesure. | 15h15 | 16h05 |
| TD, phase 5 : lecture critique | Examiner les outils recommandés et leur état de maintenance. | 16h05 | 16h30 |
| Restitution collective | Présentation de 3 minutes par binôme et discussion finale. | 16h30 | 16h55 |
| Clôture du module | Bilan, questions et suites à donner. | 16h55 | 17h00 |
| **Total** | **7 heures d'enseignement** | | |

Le TD, de la phase 0 à la restitution, dure 4 h 25, pause comprise, conformément à son sujet.

## 6. Méthodes pédagogiques

- Apports interactifs appuyés sur le support de cours et les diapositives.
- Étude de cas sur un dépôt open source réel, excalidraw/excalidraw, pour rencontrer les données et les erreurs d'instrumentation d'un projet en production.
- TD en binômes, mené en deux temps : calcul des métriques à partir de données publiques, puis production des données manquantes sur un fork.
- Mise en pratique d'un pipeline GitHub Actions, d'un contrat de définitions et d'un rattachement incident-déploiement.
- Restitution collective, confrontation des résultats entre binômes et auto-évaluation.
- Application de la boucle d'amélioration DORA : mesurer, se concerter, choisir une contrainte, agir, re-mesurer.
- Un formateur ou une formatrice anime les apports, accompagne les binômes et conduit la restitution ; selon le mode retenu, il ou elle intervient sur place ou à distance.

## 7. Moyens

- Support de cours et diapositives.
- Sujet du TD, guide pas à pas, contrat-type de définitions et collecteur de métriques.
- Postes de travail utilisés en binômes, avec Git, Python et un accès Internet.
- Un compte GitHub et un jeton d'accès de portée `public_repo`.
- Le dépôt public excalidraw/excalidraw et un fork personnel pour la phase d'instrumentation.
- La formation peut se dérouler en présentiel, à distance ou en mode mixte. Un formateur ou une formatrice anime les séances et accompagne les binômes, sur place ou à distance selon le mode retenu.
- Les supports sont diffusés en Markdown et en PDF.

## 8. Modalités d'évaluation

L'évaluation est formative et continue. Elle s'appuie sur les productions du TD :

- le contrat de définitions rempli en phase 0, avec l'heure à laquelle il a été figé ;
- le tableau de résultats de la phase 2 ;
- les réponses numérotées 1 à 24 ;
- les métriques mesurées sur le fork en phase 4 ;
- la restitution collective de 3 minutes par binôme.

Le rendu attendu est un fichier de réponses nommé reponses.md, poussé sur le fork, contenant le contrat de définitions, le tableau de résultats, les réponses et les métriques de la phase 4. Une grille d'auto-évaluation, fournie à la fin du sujet du TD, permet à chaque apprenant ou apprenante de situer sa maîtrise des notions travaillées.

## 9. Accessibilité

La formation peut se dérouler en présentiel, à distance ou en mode mixte. Les supports sont numériques et disponibles en Markdown ; les diapositives et le syllabus peuvent être diffusés en PDF. Le TD se déroule sur un poste disposant de Git, de Python et d'un accès Internet, et nécessite un compte GitHub ainsi qu'un jeton d'accès. Les contenus ne reposent sur aucun support audio ou vidéo obligatoire. Les besoins d'aménagement peuvent être examinés avec l'organisme de formation en amont de la session.

## 10. Ressources

### Chapitres du support de cours

**Chapitre 1, Origines et évolutions.** Le chapitre retrace l'histoire de DORA de 2014 à 2026, des variables initiales à la dualité entre débit et stabilité, puis au passage de quatre à cinq métriques et au recentrage sur l'IA. Il montre pourquoi le change fail rate a d'abord été écarté, pourquoi le MTTR est devenu le failed deployment recovery time et comment le modèle s'est structuré en deux facteurs.

Portée pédagogique : il fonde l'objectif 1, en donnant le sens et l'origine de chacune des cinq métriques, et l'objectif 2, en expliquant pourquoi la recherche sépare le débit et l'instabilité et pourquoi "vitesse contre qualité" est un faux dilemme.

**Chapitre 2, Les cinq métriques.** Le chapitre définit le change lead time, la deployment frequency, le failed deployment recovery time, le change fail rate et le deployment rework rate, avec leurs formules, leurs conventions de calcul et leurs pièges. Il suit le chemin du commit à la production et indique, pour chaque métrique, ce à quoi elle est la plus sensible.

Portée pédagogique : il porte directement l'objectif 1, fournit à l'objectif 3 les données à instrumenter et éclaire l'objectif 4 par les pièges de calcul, notamment la médiane et le P90.

**Chapitre 3, Ce que DORA ne mesure pas.** Le chapitre distingue la performance de livraison de la fiabilité et présente les cadres complémentaires : métriques produit, SPACE, DevEx et cartographie du flux de valeur. Il indique à quelles questions les cinq métriques ne répondent pas, notamment l'évaluation individuelle.

Portée pédagogique : il contribue à l'objectif 4, en évitant de faire dire aux métriques ce qu'elles ne mesurent pas, et prépare l'objectif 5, en situant DORA parmi les outils de diagnostic disponibles.

**Chapitre 4, Repères de performance.** Le chapitre présente les niveaux elite, high, medium et low, la distribution 2024, l'anomalie de 2024 et les sept profils d'équipe de 2025. Il insiste sur le caractère mouvant des frontières et sur la lecture conjointe des métriques.

Portée pédagogique : il nourrit l'objectif 4, en particulier la comparaison entre équipes et la lecture non isolée des résultats, et l'objectif 5, puisque le profil de contrainte oriente le choix des capabilities à travailler.

**Chapitre 5, Instrumenter la chaîne.** Le chapitre décrit les trois sources d'évènements (commits, déploiements, incidents), le contrat de définitions, l'émission d'évènements depuis GitHub Actions et GitLab CI, une requête SQL de référence et les outils disponibles. Il identifie le rattachement entre un incident et le déploiement qui l'a causé comme le maillon faible de l'instrumentation.

Portée pédagogique : il porte directement l'objectif 3, en montrant comment produire les métriques à partir des données existantes, et il sert l'objectif 4, en rendant visibles les limites d'un proxy et l'importance de la qualité des données.

**Chapitre 6, Améliorer.** Le chapitre présente le catalogue des capabilities techniques, de processus et de culture, la boucle d'amélioration en sept étapes et la réduction de la taille des lots comme levier principal. Il montre aussi que les comités d'approbation externes n'améliorent pas la stabilité et coûtent du débit.

Portée pédagogique : il porte directement l'objectif 5, en reliant le choix des capabilities au profil de contrainte de l'équipe, et il rappelle à l'objectif 4 que mesurer ne suffit pas si l'on n'agit pas.

**Chapitre 7, Pièges et anti-patterns.** Le chapitre recense les sept pièges, détaille la loi de Goodhart et l'interdit de l'évaluation individuelle, puis passe en revue les erreurs d'implémentation fréquentes. Il explique pourquoi un change fail rate de 0 % est souvent une alerte plutôt qu'un résultat.

Portée pédagogique : il porte directement l'objectif 4, en fournissant les clés d'une interprétation prudente et collective des résultats.

**Chapitre 8, DORA et l'IA.** Le chapitre synthétise le rapport 2025 sur l'IA : l'IA comme amplificateur, l'adoption massive et la confiance limitée, les sept capabilities qui amplifient ses bénéfices et le paradoxe de la plateforme. Il recommande de mesurer les cinq métriques avant et après l'adoption.

Portée pédagogique : il prolonge l'objectif 4, en apprenant à lire les résultats dans un contexte d'adoption de l'IA, et l'objectif 5, en identifiant les capabilities qui rendent cette adoption bénéfique, notamment les petits lots et la gestion de version rigoureuse.

### Travaux pratiques

**TD, mesurer DORA sur un dépôt réel.** Le TD conduit les binômes de la phase 0, le contrat de définitions, à la phase 5, la lecture critique des outils, en passant par la reconnaissance de l'API GitHub, la collecte outillée sur excalidraw/excalidraw, le proxy des incidents par le label bug et l'instrumentation d'un fork. Il se conclut par une restitution collective de 3 minutes par binôme.

Portée pédagogique : il met en œuvre les objectifs 1 et 3, en appliquant les définitions et en instrumentant une chaîne réelle, il confronte à l'objectif 4 par les proxies et les écarts entre binômes, et il contribue à l'objectif 5 par la lecture critique des outils et la discussion finale sur la première action à engager.

### Documentation officielle DORA

- Définitions des cinq métriques : https://dora.dev/guides/dora-metrics/
- Histoire et évolution du modèle : https://dora.dev/insights/dora-metrics-history/
- Catalogue des capabilities : https://dora.dev/capabilities/
- Auto-évaluation Quick Check : https://dora.dev/quickcheck/
- Questions pour animer une discussion d'équipe : https://conversations.dora.dev/
- Communauté de pratique : https://dora.community/

### Rapports

- *State of AI-assisted Software Development* (septembre 2025).
- *DORA AI Capabilities Model* (décembre 2025).
- *Accelerate State of DevOps Report* 2024 et éditions antérieures : https://dora.dev/research/

### Ouvrages

- Forsgren, N., Humble, J., Kim, G., *Accelerate: The Science of Lean Software and DevOps* (2018).
- Farley, D., *Modern Software Engineering* (2021).
- Reinertsen, D. G., *The Principles of Product Development Flow* (2009).
- Rother, M., Shook, J., *Learning to See* (1998).
- Edmondson, A. C., *The Fearless Organization* (2019).

### Outils et données du TD

- Projet d'étude : https://github.com/excalidraw/excalidraw
- API Deployments de GitHub : https://docs.github.com/en/rest/deployments
- API Deployments de GitLab : https://docs.gitlab.com/ee/api/deployments.html
- Apache DevLake : https://devlake.apache.org/
- Middleware : https://github.com/middlewarehq/middleware
- Plugin DORA pour Backstage : https://github.com/liatrio/backstage-dora-plugin
- OpenDORA : https://github.com/DevoteamNL/opendora

## 11. Mise à jour

- Dernière mise à jour du syllabus : 7 décembre 2026.
- Version du cours documentée : v1.3.2.
- Référentiel RNCP consulté le 7 décembre 2026 : https://www.francecompetences.fr/recherche/rncp/40573/
