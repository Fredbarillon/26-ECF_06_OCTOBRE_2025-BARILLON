# Architecture technique du projet Employee Management
L'application qui a été mise en place a une architecture full-stack composée de deux couches et deux bases de données, une SQL et une NoSQL MongoDB :

- Backend (Spring Boot)
- Frontend (React + Material-UI)

Tout ceci est conteneurisé en utilisant Docker et notamment Docker Compose afin de permettre un déploiement rapide sur n'importe quelle machine.

## Backend :
Cette application Java Spring Boot utilise une API REST pour communiquer avec les bases de données.
Les entités sont mappées en documents pour Mongo et gérées par JPA.
Je ne vois pas d'utilisation de la base SQL pour le moment, peut-être pour un futur incrément du projet.

## Frontend :
Le frontend est une Single Page Application développée avec React,Tailwind et Material UI permet de vite avoir un rendu professionnel et responsive.
Les appels API sont gérés par Axios.
Les routes sont gérées par React Router.

## Docker Compose:
Tous les composants (frontend, backend, bases de données) sont lancés grâce au fichier docker-compose.yml qui permet de lancer toute la stack avec la commande :
docker compose up
Cette conteneurisation permet la claire séparation des couches et facilite le debug et le test.

Il y a aussi un aspect sécurité à ce projet avec la création et la gestion de JWTokens pour garantir l'authentification.

Finalement, il y a aussi une part de test dans l'application front et back prête à être utilisée dans un GitLab pour créer un pipeline de test.