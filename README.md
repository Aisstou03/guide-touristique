# API de gestion des guides touristiques

## Présentation

Cette API REST gère le parcours d’un guide touristique : création de son profil,
enregistrement de son CV, soumission d’une candidature à une session d’examen,
convocation, évaluation et publication du résultat.

Le contrat OpenAPI utilisé est :
`src/main/resources/templates/guide-touristique.yml`

## Prérequis

- Java 21
- Maven
- Postman pour envoyer des requêtes à l’API

## Lancer le projet

Depuis le dossier racine du projet :

```bash
./mvnw spring-boot:run

L’API démarre à l’adresse "http://localhost:8080".

Pour lancer les vérifications et les tests :
./mvnw clean verify

Base de données
Le projet utilise H2, configurée dans src/main/resources/application.yaml.
La base est configurée en mode fichier afin de conserver les données après l’arrêt de l’application. La console H2 est disponible à http://localhost:8080/h2-console. Les paramètres de connexion sont ceux définis dans application.yaml.
Comptes de démonstration
L’authentification utilise HTTP Basic pour les essais locaux.
Rôle	Identifiant	Mot de passe
Administrateur	admin	admin123
Gestionnaire	gestionnaire	gestionnaire123
Évaluateur	evaluateur	evaluateur123
Guide	numéro du guide	candidat123

Hypothèses et règles métier
- Un guide est créé avec le statut BROUILLON.
- La candidature nécessite un profil et un CV complet.
- La confirmation d’exactitude doit être égale à true.
- Une copie du CV est conservée avec la candidature lors de sa soumission.
- Une candidature est acceptée seulement si la session est OUVERTE, si sa capacité n’est pas atteinte et si le guide n’a pas déjà une candidature active à cette session.
- Une convocation est créée uniquement pour une candidature au statut SOUMISE.
- Le résultat est enregistré en BROUILLON. Le candidat peut le consulter après sa publication.
- La note est calculée sur 20 selon la formule (somme des notes / somme des notes maximales) × 20, arrondie à deux décimales.
- Le seuil d’admission est défini dans application.yaml.
Choix de conception
Le code est organisé par domaines : guides, CV, candidatures, sessions, convocations et évaluations. Les entités JPA sont séparées des DTO échangés par l’API. Les règles métier sont appliquées dans les services et les erreurs sont renvoyées avec les champs code, message et details.
Tests
Les tests d’intégration se trouvent dans src/test/java. Ils vérifient notamment le parcours de convocation, d’évaluation, de publication et la consultation du résultat par le candidat.
