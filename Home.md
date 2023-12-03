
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

```python
from django.db import models
from django.contrib.auth.models import AbstractBaseUser, BaseUserManager, PermissionsMixin

class UserManager(BaseUserManager):
    def create_user(self, email, **extra_fields):
        if not email:
            raise ValueError("Email required")
        user = self.model(email=self.normalize_email(email), **extra_fields)
        user.set_unusable_password()  # Définir un mot de passe non utilisable
        user.save(using=self._db)
        return user

    def create_superuser(self, email, **extra_fields):
        extra_fields.setdefault('is_staff', True)
        extra_fields.setdefault('is_superuser', True)

        return self.create_user(email, **extra_fields)

class User(AbstractBaseUser, PermissionsMixin, models.Model):
    email = models.EmailField(unique=True)
    created_at = models.DateTimeField(auto_now_add=True)
    is_staff = models.BooleanField(default=False)

    USERNAME_FIELD = 'email'
    REQUIRED_FIELDS = []
    objects = UserManager()

    def __str__(self):
        return self.email

class Task(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE, null=True, blank=True)
    title = models.CharField(max_length=200)
    description = models.TextField(null=True, blank=True)
    complete = models.BooleanField(default=False)
    created = models.DateTimeField(auto_now_add=True)
    due_date = models.DateTimeField(null=True, blank=True)
    parent_task = models.ForeignKey('self', on_delete=models.CASCADE, null=True, blank=True, related_name='subtasks')
    order = models.PositiveIntegerField(default=0)

    def __str__(self):
        return self.title

    class Meta:
        ordering = ['complete', 'order']
```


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

```python
from django.contrib.auth.backends import ModelBackend
from django.contrib.auth import get_user_model

class EmailBackend(ModelBackend):
    def authenticate(self, request, email=None, **kwargs):
        UserModel = get_user_model()
        try:
            user = UserModel.objects.get(email=email)
        except UserModel.DoesNotExist:
            return None

        return user

    def get_user(self, user_id):
        UserModel = get_user_model()
        try:
            return UserModel.objects.get(pk=user_id)
        except UserModel.DoesNotExist:
            return None
```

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

```python
class EmailAuthenticationForm(forms.Form):
    email = forms.EmailField()

    def authenticate(self, request, email=None):
        user = authenticate(request, email=email)
        if user is None:
            raise forms.ValidationError("Les informations d'identification ne sont pas valides.")
        return user
```

* views.py

Ce fichier views.py contient les vues Django qui définissent le comportement de votre application en réponse aux requêtes de l'utilisateur. Voici une explication concise de la vue de connexion:

> login_view :

1. Gère la page de connexion.
2. Utilise EmailAuthenticationForm pour authentifier les utilisateurs par e-mail.
3. Si l'utilisateur est authentifié avec succès, le redirige vers la page des tâches (tasks).

```python
def login_view(request):
    if request.method == 'POST':
        form = EmailAuthenticationForm(request.POST)
        if form.is_valid():
            email = form.cleaned_data['email']
            user = form.authenticate(request, email=email)
            login(request, user)
            return redirect('tasks')
    else:
        form = EmailAuthenticationForm()
    return render(request, 'base/login.html', {'form': form})
```

* login.html

1. * Page de connexion avec un formulaire d'e-mail.
2. * Utilisation de jetons CSRF pour la sécurité.
3. * Possibilité de passer à la page d'inscription via un lien.
4. * Intégration avec la mise en page de base.

```html
{% extends 'base/main.html' %}
{% block content %}
<h1>Login</h1>
<form method="post" action="{% url 'login' %}">
  {% csrf_token %}
  {{form.email}}
  <input type="submit" value="Login">
</form>
<a href="{% url 'register' %}">Register </a>
{% endblock content %}
```

### Inscription

* forms.py

> UserRegistrationForm :

1. Formulaire pour l'inscription d'un nouvel utilisateur.
2. Contient un champ email pour saisir l'adresse e-mail.
3. Utilise le modèle User pour créer un nouvel utilisateur avec l'adresse e-mail fournie.

```python
class UserRegistrationForm(forms.ModelForm):
    email = forms.EmailField()

    class Meta:
        model = User
        fields = ('email',)
```

* views.py

> register_view :

1. Gère la page d'inscription.
2. Utilise UserRegistrationForm pour créer un nouvel utilisateur.
3. Authentifie automatiquement l'utilisateur nouvellement créé et le redirige vers la page des tâches (tasks).

```python
def register_view(request):
    if request.method == 'POST':
        form = UserRegistrationForm(request.POST)
        if form.is_valid():
            user = form.save()
            login(request, user)
            return redirect('tasks')
    else:
        form = UserRegistrationForm()

    return render(request, 'base/register.html', {'form': form})
```

## Gestion des Tasks
### Bibliothèques et classes utilisées

> ListView :

1. Rôle : Affiche une liste d'objets d'un modèle spécifique.
2. But : Fournit une vue paginée avec la liste des objets, généralement utilisée pour afficher plusieurs instances d'un modèle. 

> DetailView :

1. Rôle : Affiche les détails d'un objet d'un modèle spécifique.
2. But : Fournit une vue détaillée d'une instance du modèle, souvent utilisée pour afficher les informations complètes d'un objet.

> CreateView :

1. Rôle : Gère la création d'un nouvel objet pour un modèle spécifique.
2. But : Fournit une vue avec un formulaire pour créer une nouvelle instance du modèle.

> UpdateView :

1. Rôle : Gère la mise à jour d'un objet existant pour un modèle spécifique.
2. But : Fournit une vue avec un formulaire pré-rempli pour mettre à jour les informations d'une instance existante du modèle.

> DeleteView :

1. Rôle : Gère la suppression d'un objet d'un modèle spécifique.
2. But : Fournit une vue de confirmation pour supprimer une instance du modèle, avec une option pour confirmer ou annuler la suppression.

### Creation 

* forms.py

définit un formulaire pour le modèle Task en utilisant la bibliothèque Django Forms. Il spécifie les champs à inclure dans le formulaire (title, description, due_date, order, parent_task, et complete). De plus, il utilise un widget pour le champ due_date afin de permettre la sélection d'une date et d'une heure à l'aide d'une interface de type datetime-local.

```python
class TaskForm(forms.ModelForm):
    class Meta:
        model = Task
        fields = ['title', 'description', 'due_date', 'order', 'parent_task', 'complete']
        widgets = {
            'due_date': forms.DateTimeInput(attrs={'type': 'datetime-local'}),
        }
```
* views.py
> La classe TaskCreate

classe TaskCreate est une vue basée sur une classe qui utilise la bibliothèque Django et hérite de LoginRequiredMixin et CreateView. Elle est associée au modèle Task et utilise le formulaire TaskForm défini précédemment. Lorsqu'un formulaire est valide, elle associe la tâche à l'utilisateur actuel et utilise la méthode form_valid de la classe parente pour terminer le processus de création de la tâche. En cas de succès, elle redirige l'utilisateur vers la page des tâches (success_url).

```python
from django.contrib.auth.mixins import LoginRequiredMixin
from django.urls import reverse_lazy
from django.views.generic.edit import CreateView
from .forms import TaskForm
from .models import Task

class TaskCreate(LoginRequiredMixin, CreateView):
    model = Task
    form_class = TaskForm
    success_url = reverse_lazy('tasks')

    def form_valid(self, form):
        form.instance.user = self.request.user
        return super(TaskCreate, self).form_valid(form)
```
* task_form.html

cette page affiche le formulaire de création d'une task les composant du formulaire sont  ceux définis dans TaskForm

```html
{% extends 'base/main.html' %}
{% block content %}

<h3>Task Form</h3>
<a href="{% url 'tasks' %}">Go back</a>
<form method="POST" action="{% url 'task-create' %}" id="add-todo-form">
    {% csrf_token %}
    {{form.as_p}}
    <input type="submit" value="submit">
</form>

{% endblock content %}
```
###  Update

* views.py 

>  La classe TaskUpdate

 La classe TaskUpdate est une vue basée sur une classe qui utilise la bibliothèque Django et hérite de LoginRequiredMixin et UpdateView. Elle est associée au modèle Task et utilise le formulaire TaskForm défini précédemment. Lorsqu'un formulaire est soumis et valide, elle met à jour la tâche correspondante dans la base de données et redirige l'utilisateur vers la page des tâches (success_url).

```python
class TaskUpdate(LoginRequiredMixin, UpdateView):
    model = Task
    form_class = TaskForm
    success_url = reverse_lazy('tasks')
```

### Suppression

* views.py

> La classe TaskDelete

 La classe TaskDelete est une vue basée sur une classe qui utilise la bibliothèque Django et hérite de LoginRequiredMixin et DeleteView. Elle est associée au modèle Task. Lorsqu'une tâche est supprimée avec succès, elle redirige l'utilisateur vers la page des tâches (success_url).

* task_confirm_delete.html

définit un bloc de contenu. Il affiche un lien "Go Back" pour revenir à la liste des tâches. Ensuite, il présente un formulaire de confirmation de suppression pour la tâche spécifiée. Si l'utilisateur confirme la suppression, le formulaire est soumis via une requête POST.
```html
{% extends 'base/main.html' %}
{% block content %}

<a href="{% url 'tasks' %}">Go Back</a>
<form method="post">
  {% csrf_token%}
   <p> Are you sure you want to delete the task? "{{task}}" </p>
  <input type="submit" value="Delete">
</form>

{% endblock content %}
```
### Consulter les tasks

* views.py 
> La classe TaskList

 une classe basée sur la vue générique ListView de Django. Il s'agit d'une liste de tâches, accessible uniquement aux utilisateurs connectés (LoginRequiredMixin). Les tâches sont extraites du modèle Task, et la liste filtrée par utilisateur. La vue renvoie également des données contextuelles supplémentaires telles que le nombre de tâches incomplètes et une entrée de recherche si elle est fournie.

```python
class TaskList(LoginRequiredMixin, ListView):
    model = Task
    context_object_name = 'tasks'

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['tasks'] = context['tasks'].filter(user=self.request.user)
        context['count'] = context['tasks'].filter(complete=False).count()

        search_input = self.request.GET.get('search-area') or ''
        if search_input:
            context['tasks'] = context['tasks'].filter(title__startswith=search_input)

        context['search_input'] = search_input
        return context
```

* task_list.html

cette page offre une expérience utilisateur complète avec des fonctionnalités de recherche, d'ajout, de mise à jour et de suppression de tâches, ainsi que la possibilité de réorganiser les tâches par glisser-déposer.

1. Affichage de l'utilisateur connecté : La page s'adresse à l'utilisateur connecté et lui souhaite la bienvenue.
2. Statistiques des tâches : Affiche le nombre de tâches incomplètes et ajuste la formulation en fonction du nombre.
3. Barre de recherche : Permet à l'utilisateur de rechercher des tâches spécifiques via un champ de recherche.
4. Options de connexion/déconnexion : Affiche un lien de déconnexion si l'utilisateur est connecté et un lien de connexion s'il ne l'est pas.
5. Ajout d'une nouvelle tâche : Un lien "+" permet à l'utilisateur d'ajouter de nouvelles tâches.
6. Liste des tâches : Affiche les tâches existantes avec des options pour les marquer comme complètes, les mettre à jour ou les supprimer.
7. Fonctionnalité de glisser-déposer : Utilise la bibliothèque Sortable.js pour permettre à l'utilisateur de réorganiser les tâches par glisser-déposer.
8. Script JavaScript : Gère la mise à jour des positions des tâches lors du réarrangement et soumet le formulaire pour enregistrer ces changements.
9. Gestion du cas où aucune tâche n'est créée : Affiche un message lorsque l'utilisateur n'a pas encore créé de tâches.

```html
{% extends 'base/main.html' %}
{% block content %}

<script src="https://cdn.jsdelivr.net/npm/sortablejs@latest/Sortable.min.js"></script>
<div class="header-bar">
    <div>
        <h1>Hello {{request.user|title}}</h1>
        <h3 style="margin:0"> You have <i>{{count}}</i>incomplete task{{count|pluralize:"s"}}</h3>
    </div>
    {% if request.user.is_authenticated %}
           <a href="{% url 'logout' %}">Logout</a>
    {% else %}
           <a href="{% url 'login' %}">Login</a>
    {% endif %}
</div>

<div id="search-add-wrapper">
    <form method="GET" style="display: flex;">
        <input type='text' name='search-area' placeholder="Search your task" value="{{search_input}}">
        <input class="button" type="submit" value='Search'>
    </form>
    {% if tasks|length > 0 %}
    <a class="add-link" href="{% url 'task-create' %}">&#x2b;</a>
    {% endif %}
</div>

<div id="tasklist" class="task-items-wrapper">
    {% for task in tasks %}
    <div class="task-wrapper" data-position="{{task.pk}}">
        <div class="task-title">
            {% if task.complete %}
            <div class="task-complete-icon"></div>
            <i><s><a href="{% url 'task-update' task.id %}">{{task}}</a></s></i> {% else %}
            <div class="task-incomplete-icon"></div>
            <a href="{% url 'task-update' task.id %}">{{task}}</a> {% endif %}
        </div>
        <div class="task-controls">
            <a class="delete-link" href="{% url 'task-delete' task.id %}">&#215;</a>
            <span class="handle">&nbsp;&#10247;</span>
        </div>
    </div>

    {% empty %}
    <div style="text-align: center; padding-bottom: 10px; line-height: 1em;">
        <h3>No new tasks are created.</h3>
        <h3>Create a <a style="text-decoration: none; color: #e53935;" href="{% url 'task-create' %}">New task</a> ! </h3>
    </div>
    {% endfor %}
</div>
<script>
    var taskList = document.getElementById("tasklist");
    var reorderForm = document.getElementById("reorderForm");
    var positionInput = document.getElementById("positionInput");

    let sortable = Sortable.create(taskList, {
        handle: '.handle',
        ghostClass: 'dropArea',
        chosenClass: 'selectedTask',

    });

    function reordering() {
        const rows = document.getElementsByClassName("task-wrapper");
        let pos = [];
        for (let row of rows) {
            pos.push(row.dataset.position);
        }
        console.log(pos.join(","))
        positionInput.value = pos.join(',');
        reorderForm.submit();
    }

    document.ondrop = reordering
</script>

{% endblock content %}
```

## Envoi des E-mails

* views.py

> send_overdue_task_reminders

Cette vue  envoie des rappels par e-mail pour les tâches en retard aux utilisateurs connectés. Elle utilise la fonction send_mail de Django et redirige ensuite les utilisateurs vers la page des tâches. Seuls les utilisateurs authentifiés peuvent accéder à cette fonction.

```python
@login_required
def send_overdue_task_reminders(request):
    print("Inside send_overdue_task_reminders")
    overdue_tasks = Task.objects.filter(user=request.user, due_date__lt=timezone.now(), complete=False)

    for task in overdue_tasks:
        print(f"Task: {task.title}, Due Date: {task.due_date}, User Email: {task.user.email}")
        subject = f"Reminder: Task overdue - {task.title}"
        message = f"The task '{task.title}' is overdue. Please complete it as soon as possible."
        from_email = task.user.email
        recipient_list = [task.user.email]

        send_mail(subject, message, from_email, recipient_list)

    return redirect('tasks')
```
* settings.py


Cela configure le backend d'e-mail de Django pour afficher les e-mails dans la console au lieu de les envoyer réellement

`EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend" `

> Resultat:

`Inside send_overdue_task_reminders`
`Task: eat, Due Date: 2023-12-02 15:35:00+00:00, User Email: kesriahlem@gmail.com`
`Content-Type: text/plain; charset="utf-8"`
`MIME-Version: 1.0`
`Subject: Reminder: Task overdue - eat`
`From: kesriahlem@gmail.com`
`To: kesriahlem@gmail.com`
`Date: Sat, 02 Dec 2023 16:58:39 -0000`
`Message-ID: <170153631943.11512.7366371096904113354@NELI>`

`The task 'eat' is overdue. Please complete it as soon as possible.`
`-------------------------------------------------------------------------------`
`[02/Dec/2023 17:58:39] "GET /send-overdue-reminders/ HTTP/1.1" 302 0`


## Les url

Ces configurations de urlpatterns définissent les URL pour les vues de  l'application Django. Voici un résumé des patterns et de leur utilité :

> '/login/' :

1. Pattern : Déclenche la vue login_view pour gérer l'authentification des utilisateurs.
2. Nom : 'login'

> '/register/' :

1. Pattern : Déclenche la vue register_view pour gérer l'enregistrement des utilisateurs.
2. Nom : 'register'

> '/send-overdue-reminders/' :

1. Pattern : Déclenche la vue send_overdue_task_reminders pour envoyer des rappels de tâches en retard.
2. Nom : 'send_overdue_task_reminders'

> '/logout/' :

1. Pattern : Déclenche la vue LogoutView pour gérer la déconnexion des utilisateurs.
2. Nom : 'logout'

> '' :

1. Pattern : Déclenche la vue TaskList pour afficher la liste des tâches.
2. Nom : 'tasks'

> '/task/[int:pk](javascript:void(0))/' :

1. Pattern : Déclenche la vue TaskDetail pour afficher les détails d'une tâche spécifique.
2. Nom : 'task'

> '/create-task/' :

1. Pattern : Déclenche la vue TaskCreate pour créer une nouvelle tâche.
2. Nom : 'task-create'

> '/task-update/[int:pk](javascript:void(0))/' :

1. Pattern : Déclenche la vue TaskUpdate pour mettre à jour une tâche existante.
2. Nom : 'task-update'

> '/task-delete/[int:pk](javascript:void(0))/' :

1. Pattern : Déclenche la vue TaskDelete pour supprimer une tâche spécifique.
2. Nom : 'task-delete'







