# ECF2 Frederic Barillon 
**Projet: Employee Management Full-Stack Application

# Commande pour lancer le projet ( a partir de la racine):
docker compose up

test api: http://localhost:8085/api/employees
test front: http://localhost:3000
!! il faut creer un profil via login!!


# Comment j'ai approché le projet
J'ai commencé par ouvrir le dossier 26-ecf-06_octobre_2025 pour examiner les fichiers principaux, notamment package.json et package-lock.json, afin de vérifier les dépendances du projet React. Ensuite, étudié l’architecture du backend Java, avec le fichier pom.xml et le wrapper mvnw.
En constatant qu’il n’y avait pas de Dockerfile pour le backend, je l’ai créé en m’inspirant de celui du frontend, en y intégrant l'image Maven pour la compilation et OpenJDK pour l’exécution.
j’ai ensuite configuré un docker-compose pour faire tourner le backend, le frontend, MongoDB et MySQL en parallèle, avec les bons ports mappés (8085 pour api  et 3000 pour REACT)
Une fois le compose lancé, j’ai remarqué qu’il manquait deux fichiers: EmployeeForm et EmployeeList. Je les ai donc recréés en m’appuyant sur la structure de DepartmentForm et DepartmentList, pour rester cohérent avec le reste de l’application.
Enfin, j’ai testé mon API avec Postman, identifié que le backend tournait sur le port 8085, et corrigé mes appels en conséquence. Tout fonctionne désormais : les endpoints répondent, les données s’affichent, et le formulaire d’ajout ou d’édition d’un employé est opérationnel.
