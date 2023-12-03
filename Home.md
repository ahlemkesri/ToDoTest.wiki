
***
**# Documentation du code **
## Définition des models et configuration de la BDD 

* Installer MySQL Python Connector:

La commande  est utilisée pour installer le module Python appelé "mysqlclient".Ce module est une interface pour accéder à une base de données MySQL à partir d'une application Python.

`pip install mysqlclient`

* Configurer Django Settings 

Cette configuration Django indique au framework comment se connecter à une base de données MySQL nommée "todolist" en utilisant l'utilisateur "todolist" et le mot de passe "amchiche09". La base de données est hébergée localement sur le port 3306.
***


`DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'todolist',
        'USER': 'todolist',
        'PASSWORD': 'amchiche09',
        'HOST': 'localhost',  
        'PORT': '3306',       
    }
}`

* models.py 
Ce fichier models.py définit les modèles de données de l'application Django. Voici une brève explication :

> UserManager :
Gère la création d'utilisateurs et de super-utilisateurs.
La méthode create_user crée un utilisateur normal avec une adresse e-mail.
La méthode create_superuser crée un super-utilisateur avec des privilèges administratifs.

> User :
Modèle représentant un utilisateur personnalisé pour votre application.
Utilise le modèle d'utilisateur abstrait fourni par Django (AbstractBaseUser et PermissionsMixin).
Le champ email est utilisé comme nom d'utilisateur unique.
created_at enregistre la date de création de l'utilisateur.
is_staff indique si l'utilisateur a des privilèges de personnel (utilisateur du personnel).

> Task :
Modèle représentant une tâche dans la to-do list.
user est une clé étrangère vers le modèle User, liant la tâche à un utilisateur.
parent_task est une clé étrangère vers le modèle Task lui-même, permettant la création de tâches imbriquées.
Les autres champs comme title, description, complete, created, due_date, et order stockent des informations spécifiques à chaque tâche.
La classe Meta spécifie l'ordre par défaut pour les requêtes de tâches.