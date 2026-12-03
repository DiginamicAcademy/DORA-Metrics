# Syllabus — DORA : Mesurer la performance de livraison logicielle

## 1. Fiche signalétique

| Rubrique | Information |
|---|---|
| Intitulé du module | DORA : Mesurer la performance de livraison logicielle |
| Titre RNCP | RNCP40573 — Expert en informatique et systèmes d'information |
| Bloc visé | BC06 — Concevoir et déployer des infrastructures DevOps automatisées (bloc optionnel) |
| Durée | 2 jours, soit 14 heures |
| Version du cours documentée | v1.3 |
| Dépôt du cours | <https://github.com/DiginamicAcademy/DORA-Metrics> |
| Fiche France Compétences | <https://www.francecompetences.fr/recherche/rncp/40573/> |
| Mise à jour | 3 décembre 2026 |

## 2. Public visé

Ce module s'adresse aux personnes qui préparent le titre RNCP40573 « Expert en informatique et systèmes d'information » et qui suivent le bloc optionnel BC06 « Concevoir et déployer des infrastructures DevOps automatisées ».

## 3. Prérequis

- Git 2.30 ou plus ; vérification : `git --version`.
- Python 3.9 ou plus ; vérification : `python --version`, ou `py --version` sous Windows.
- Un compte GitHub, nécessaire pour le fork et le jeton d'accès utilisés pendant le TD.
- Un poste de travail disposant d'un accès à Internet.

La création du jeton GitHub est guidée pas à pas au début du TD. Le collecteur ne dépend que de la bibliothèque standard de Python : aucune bibliothèque supplémentaire n'est à installer.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin du module, l'apprenant·e sait :

1. Énoncer les cinq métriques DORA et les définir sans ambiguïté opérationnelle.
2. Expliquer pourquoi la recherche DORA sépare le débit et l'instabilité, et pourquoi « vitesse contre qualité » est un faux dilemme.
3. Instrumenter une chaîne de livraison pour produire ces métriques à partir des données déjà présentes dans le système de gestion de version (Git), la CI/CD (GitHub, GitLab) et l'outil de suivi d'incidents.
4. Interpréter les résultats sans tomber dans les pièges classiques : loi de Goodhart, comparaisons entre équipes, évaluation individuelle.
5. Choisir les *capabilities* à travailler en priorité selon le profil de contrainte de l'équipe.

### Contribution au bloc BC06

Le module travaille les compétences suivantes du bloc BC06, telles que déclarées dans `RNCP.yaml` :

- Analyser l'infrastructure et les processus de développement existants, en évaluant les besoins en automatisation et en intégration continue, afin d'élaborer une stratégie DevOps.
- Concevoir et implémenter des pipelines CI/CD en utilisant des outils d'automatisation et des pratiques GitOps.
- Mettre en œuvre une stratégie de monitoring et d'observabilité en implémentant des outils de surveillance et d'analyse, afin d'anticiper les incidents et d'optimiser les performances.

L'analyse des processus existants est conduite à partir des métriques de livraison et de leurs sources. La conception et l'implémentation de pipelines CI/CD sont travaillées en émettant des évènements de déploiement depuis GitHub Actions et GitLab CI, puis en instrumentant un fork. La stratégie de monitoring et d'observabilité porte sur l'instrumentation des déploiements et des incidents, sur le rattachement d'un incident au déploiement qui l'a causé et sur la mesure du temps de restauration.

## 5. Programme minuté

### Jour 1 — 7 heures

| Séquence | Contenu | Durée |
|---|---|---:|
| Accueil et cadrage | Présentation du module, des objectifs et du déroulé ; tour de table. | 15 min |
| Chapitre 1 — Origines et évolutions | De 2014 à 2026 : les variables initiales, la dualité débit/stabilité, le passage de quatre à cinq métriques, le recentrage sur l'IA. | 45 min |
| Chapitre 2 — Les cinq métriques | Change lead time, deployment frequency, failed deployment recovery time, change fail rate, deployment rework rate : définitions, formules, pièges de calcul. | 90 min |
| Pause | | 15 min |
| Chapitre 3 — Ce que DORA ne mesure pas | Fiabilité, métriques produit, SPACE, DevEx, cartographie du flux de valeur. | 35 min |
| Chapitre 4 — Repères de performance | Niveaux *elite/high/medium/low*, distribution 2024, sept profils de 2025, lecture non isolée des métriques. | 45 min |
| Pause | | 15 min |
| Chapitre 5 — Instrumenter la chaîne | Les trois sources d'évènements, le contrat de définitions, l'émission depuis GitHub Actions et GitLab CI, la requête SQL de référence, les outils disponibles. | 145 min |
| Synthèse de la journée | Points clés, questions et préparation du TD. | 15 min |
| **Total** | | **420 min, soit 7 h** |

### Jour 2 — 7 heures

| Séquence | Contenu | Durée |
|---|---|---:|
| Retour sur la journée 1 | Questions, rappels et articulation avec le TD. | 15 min |
| Chapitre 6 — Améliorer | Catalogue de *capabilities*, boucle d'amélioration, réduction de la taille des lots. | 50 min |
| Chapitre 7 — Pièges et anti-patterns | Loi de Goodhart, interdit de l'évaluation individuelle, erreurs d'implémentation fréquentes. | 40 min |
| Chapitre 8 — DORA et l'IA | L'IA comme amplificateur, adoption et confiance, sept *capabilities*, paradoxe de la plateforme. | 35 min |
| Pause | | 15 min |
| TD — Phase 0 : le contrat | Remplir `dora-definitions.yml` avant tout outil et figer les définitions. | 20 min |
| TD — Phase 1 : reconnaissance | Explorer les environnements et les statuts de déploiement dans l'API GitHub. | 40 min |
| Pause | | 15 min |
| TD — Phase 2 : collecte outillée | Lancer le collecteur sur un dépôt réel et obtenir les premiers chiffres. | 50 min |
| TD — Phase 3 : le proxy | Approximer les incidents par un label, confronter le résultat à l'interface GitHub. | 40 min |
| TD — Phase 4 : produire la donnée | Instrumenter un fork : workflow de déploiement, incident simulé et rattaché, nouvelle mesure. | 50 min |
| TD — Phase 5 : lecture critique | Examiner les outils recommandés et leur état de maintenance. | 25 min |
| Restitution collective | Présentation de 3 minutes par binôme et discussion finale. | 25 min |
| **Total** | | **420 min, soit 7 h** |

Les durées du TD reprennent celles du sujet (`TD/Readme.md`), y compris sa pause et sa restitution.

## 6. Méthodes pédagogiques

- Apports interactifs appuyés sur le support de référence et les diapositives.
- Étude de cas sur un dépôt open source réel, `excalidraw/excalidraw`, pour rencontrer les données et les erreurs d'instrumentation d'un projet en production.
- TD en binômes, mené en deux temps : calcul des métriques à partir de données publiques, puis production des données manquantes sur un fork.
- Mise en pratique d'un workflow GitHub Actions, d'un contrat de définitions et d'un rattachement incident-déploiement.
- Restitution collective, confrontation des résultats entre binômes et auto-évaluation.
- Application de la boucle d'amélioration DORA : mesurer, se concerter, choisir une contrainte, agir, re-mesurer.

## 7. Moyens

- Support de cours `Readme.md` et diapositives `slides.md`.
- Sujet du TD `TD/Readme.md` et guide pas à pas `TD/Guide.md`.
- Contrat-type `TD/outils/dora-definitions.yml`.
- Collecteur `TD/outils/dora_metrics.py`, sans dépendance externe.
- Postes de travail utilisés en binômes, avec Git, Python et un accès Internet.
- Un compte GitHub et un jeton d'accès de portée `public_repo`.
- Le dépôt public `excalidraw/excalidraw` et un fork personnel pour la phase d'instrumentation.

## 8. Modalités d'évaluation

L'évaluation est formative et continue. Elle s'appuie sur les productions du TD :

- le `dora-definitions.yml` rempli en phase 0, avec l'heure à laquelle il a été figé ;
- le tableau de résultats de la phase 2 ;
- les réponses numérotées 1 à 24 dans `reponses.md` ;
- les métriques mesurées sur le fork en phase 4 ;
- la restitution collective de 3 minutes par binôme.

Le rendu attendu est un fichier `reponses.md` poussé sur le fork, contenant le contrat de définitions, le tableau de résultats, les réponses et les métriques de la phase 4. Une grille d'auto-évaluation, fournie à la fin du sujet, permet à chaque apprenant·e de situer sa maîtrise des notions travaillées.

## 9. Accessibilité

Les supports sont numériques et disponibles en Markdown ; les diapositives et le syllabus peuvent être diffusés en PDF. Le TD se déroule sur un poste disposant de Git, de Python et d'un accès Internet, et nécessite un compte GitHub ainsi qu'un jeton d'accès. Les contenus ne reposent sur aucun support audio ou vidéo obligatoire. Les besoins d'aménagement peuvent être examinés avec l'organisme de formation en amont de la session.

## 10. Ressources

### Documentation officielle DORA

- Définitions des cinq métriques : <https://dora.dev/guides/dora-metrics/>
- Histoire et évolution du modèle : <https://dora.dev/insights/dora-metrics-history/>
- Catalogue des *capabilities* : <https://dora.dev/capabilities/>
- Auto-évaluation Quick Check : <https://dora.dev/quickcheck/>
- Questions pour animer une discussion d'équipe : <https://conversations.dora.dev/>
- Communauté de pratique : <https://dora.community/>

### Rapports

- *State of AI-assisted Software Development* (septembre 2025).
- *DORA AI Capabilities Model* (décembre 2025).
- *Accelerate State of DevOps Report* 2024 et éditions antérieures : <https://dora.dev/research/>.

### Ouvrages

- Forsgren, N., Humble, J., Kim, G. — *Accelerate: The Science of Lean Software and DevOps* (2018).
- Farley, D. — *Modern Software Engineering* (2021).
- Reinertsen, D. G. — *The Principles of Product Development Flow* (2009).
- Rother, M., Shook, J. — *Learning to See* (1998).
- Edmondson, A. C. — *The Fearless Organization* (2019).

### Outils et données du TD

- Projet d'étude : <https://github.com/excalidraw/excalidraw>
- API Deployments de GitHub : <https://docs.github.com/en/rest/deployments>
- API Deployments de GitLab : <https://docs.gitlab.com/ee/api/deployments.html>
- Apache DevLake : <https://devlake.apache.org/>
- Middleware : <https://github.com/middlewarehq/middleware>
- Plugin DORA pour Backstage : <https://github.com/liatrio/backstage-dora-plugin>
- OpenDORA : <https://github.com/DevoteamNL/opendora>

## 11. Mise à jour

Ce syllabus a été établi le 3 décembre 2026 à partir de la version v1.3 du cours « DORA : Mesurer la performance de livraison logicielle ». Il est régénéré à chaque version publiée du cours ; la version de référence est celle consignée dans `CoursPublic.lock`.
