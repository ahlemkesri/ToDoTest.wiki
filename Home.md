
***
# Documentation du code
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
1. Gère la création d'utilisateurs et de super-utilisateurs.
2. La méthode create_user crée un utilisateur normal avec une adresse e-mail.
3. La méthode create_superuser crée un super-utilisateur avec des privilèges administratifs.

> User :
1. Modèle représentant un utilisateur personnalisé pour votre application.
2. Utilise le modèle d'utilisateur abstrait fourni par Django (AbstractBaseUser et PermissionsMixin).
3. Le champ email est utilisé comme nom d'utilisateur unique.
4. created_at enregistre la date de création de l'utilisateur.
5. is_staff indique si l'utilisateur a des privilèges de personnel (utilisateur du personnel).

> Task :
1. Modèle représentant une tâche dans la to-do list.
2. user est une clé étrangère vers le modèle User, liant la tâche à un utilisateur.
3. parent_task est une clé étrangère vers le modèle Task lui-même, permettant la création de tâches imbriquées.
4. Les autres champs comme title, description, complete, created, due_date, et order stockent des informations spécifiques à chaque tâche.
5. La classe Meta spécifie l'ordre par défaut pour les requêtes de tâches.

`from django.db import models
`from django.contrib.auth.models import AbstractBaseUser, BaseUserManager, PermissionsMixin
`class UserManager(BaseUserManager):
    `def create_user(self, email, **extra_fields):
        `if not email:
            `raise ValueError("Email  required")
        `user = self.model(email=self.normalize_email(email), **extra_fields)
        `user.set_unusable_password()  # Définir un mot de passe non utilisable
        `user.save(using=self._db)
        `return user

    `def create_superuser(self, email, **extra_fields):
        `extra_fields.setdefault('is_staff', True)
        `extra_fields.setdefault('is_superuser', True)

        `return self.create_user(email, **extra_fields)


`class User(AbstractBaseUser, PermissionsMixin, models.Model):
    `email = models.EmailField(unique=True)
    `created_at = models.DateTimeField(auto_now_add=True)
    `is_staff = models.BooleanField(default=False)`

    `USERNAME_FIELD = 'email'
    `REQUIRED_FIELDS = [] 
    `objects = UserManager()

    `def __str__(self):
        `return self.email


`class Task(models.Model):
    `user = models.ForeignKey(User, on_delete=models.CASCADE, null=True, blank=True)
    `title = models.CharField(max_length=200)
    `description = models.TextField(null=True, blank=True)
    `complete = models.BooleanField(default=False)
    `created = models.DateTimeField(auto_now_add=True)
    `due_date = models.DateTimeField(null=True, blank=True)
    `parent_task = models.ForeignKey('self', on_delete=models.CASCADE, null=True, blank=True, related_name='subtasks')
    `order = models.PositiveIntegerField(default=0)

    `def __str__(self):
        `return self.title

    `class Meta:`
        `ordering = ['complete', 'order']`

## Authentication

### Connexion

* backends.py 

Le fichier backends.py contient un backend d'authentification personnalisé pour le modèle utilisateur Django. Voici une brève explication du contenu :

> EmailBackend :
1. Cette classe étend ModelBackend, le backend d'authentification par défaut de Django.
2. La méthode authenticate est personnalisée pour rechercher un utilisateur par adresse e-mail plutôt que par nom d'utilisateur.
3. La méthode get_user est également personnalisée pour récupérer un utilisateur par son identifiant.
4. L'utilisation de get_user_model() assure la flexibilité en récupérant le modèle utilisateur spécifié dans les paramètres du projet Django.

Ce backend d'authentification permet à l'application d'authentifier les utilisateurs en utilisant leur adresse e-mail plutôt que leur nom d'utilisateur, offrant ainsi une méthode d'authentification personnalisée.

`from django.contrib.auth.backends import ModelBackend`
`from django.contrib.auth import get_user_model`

`class EmailBackend(ModelBackend):`
    `def authenticate(self, request, email=None, **kwargs):`

        `UserModel = get_user_model()`
        `try:`
            `user = UserModel.objects.get(email=email)`
        `except UserModel.DoesNotExist:`
            `return None`

        `return user`

    `def get_user(self, user_id):`

        `UserModel = get_user_model()`
        `try:`
            `return UserModel.objects.get(pk=user_id)`
        `except UserModel.DoesNotExist:`
            `return None`

* settings.py 

> AUTH_USER_MODEL = 'base.User' :

Cette ligne indique à Django d'utiliser le modèle User situé dans l'application base comme modèle d'utilisateur personnalisé. Cela signifie que vous avez défini votre propre modèle utilisateur personnalisé appelé User dans le fichier models.py de l'application base.

> AUTHENTICATION_BACKENDS = ['base.backends.EmailBackend'] :

Cette ligne spécifie le backend d'authentification à utiliser. Dans ce cas, vous avez créé un backend personnalisé appelé EmailBackend dans le fichier backends.py de l'application base. Ce backend utilise l'adresse e-mail comme identifiant unique pour l'authentification.

> LOGIN_URL = 'login' :

Cela indique à Django l'URL où rediriger les utilisateurs non authentifiés lorsqu'ils essaient d'accéder à une vue nécessitant une authentification. Dans ce cas, les utilisateurs seront redirigés vers l'URL associée à la vue de connexion, qui est 'login' selon le fichier urls.py.

`AUTH_USER_MODEL = 'base.User'`
`AUTHENTICATION_BACKENDS = ['base.backends.EmailBackend']`
`LOGIN_URL = 'login'`

* forms.py

Ce fichier forms.py contient les formulaires Django qui définissent la manière dont les données sont collectées auprès de l'utilisateur. Voici une explication brève du formulaire de connexion :

> EmailAuthenticationForm :

1. Formulaire pour l'authentification par e-mail.
2. Contient un champ email pour saisir l'adresse e-mail.
3. Utilise la méthode authenticate pour vérifier l'authenticité de l'utilisateur avec l'adresse e-mail fournie.

`class EmailAuthenticationForm(forms.Form):`
    `email = forms.EmailField()`

    `def authenticate(self, request, email=None):`
        `user = authenticate(request, email=email)`
        `if user is None:`
            `raise forms.ValidationError("Les informations d'identification ne sont pas valides.")`
        `return user`

* views.py

Ce fichier views.py contient les vues Django qui définissent le comportement de votre application en réponse aux requêtes de l'utilisateur. Voici une explication concise de la vue de connexion:

> login_view :

1. Gère la page de connexion.
2. Utilise EmailAuthenticationForm pour authentifier les utilisateurs par e-mail.
3. Si l'utilisateur est authentifié avec succès, le redirige vers la page des tâches (tasks).

`def login_view(request):`
    `if request.method == 'POST':`
        `form = EmailAuthenticationForm(request.POST)`
        `if form.is_valid():`
            `email = form.cleaned_data['email']`
            `user = form.authenticate(request, email=email)`
            `login(request, user)`
            `return redirect('tasks')`
    `else:`
        `form = EmailAuthenticationForm()`
    `return render(request, 'base/login.html', {'form': form})`

* login.html

`{% extends 'base/main.html' %}`
`{% block content %}`
`<h1>Login</h1>`
`<form method="post" action="{% url 'login' %}">`
  `{% csrf_token %}`
  `{{form.email}}`
  `<input type="submit" value="Login">`
`</form>`
`<a href="{% url 'register' %}">Register </a>`
`{% endblock content %}`

```cpp
#include <iostream>

int main() {
    // Affiche "Hello, World!" sur la console
    std::cout << "Hello, World!" << std::endl;

    return 0;
}