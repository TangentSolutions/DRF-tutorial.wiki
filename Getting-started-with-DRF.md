# DRF TodoMvc

> This follows along roughly with the [official getting started tutorial outlined](http://www.django-rest-framework.org/\#)

## Setting up DRF

### Add DRF to the project

**Add DRF settings in `docker_settings.py`**

`/todoapi/docker_settings.py`

```python
"""
NB: All custom configuration for the project be done here
Never edit settings.py directly
"""

from django.conf import settings
import os 

## connect to the linked docker postgres db
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'postgres',
        'USER': 'postgres',
        'HOST': 'db',
        'PORT': 5432,
    }
}

## we extend INSTALLED_APPS here. 
## Any apps you want to install you can 
## just add here (or use app.py)
settings.INSTALLED_APPS.extend([
	'rest_framework',
])

## Rest framework settings
REST_FRAMEWORK = {
    # Use Django's standard `django.contrib.auth` permissions,
    # or allow read-only access for unauthenticated users.
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.DjangoModelPermissionsOrAnonReadOnly'
    ]
}

## We set the static root to the mapped volume /code
## When you run docker-compose run web python manage.py collectstatic
## You will notice that it creates a `static` directory in the 
## root folder of the project
STATIC_ROOT = '/code/static/'

```

I've annotated the code with comments explaining the various bits. 

We now need to make sure that Django uses our `docker_settings`. To the bottom of `todoapi/settings.py` add the following: 

```
if os.environ.get('WITH_DOCKER', False) == 'True': 
  from todoapi.docker_settings import *
```

**Notes:**

* Will only include out `docker_settings` _if_ the environment variable `WITH_DOCKER` is set. We set this in our `Docerfile` with the line: `ENV WITH_DOCKER True`

### Add our first API views

Let's start an app for our API: 

```
docker-compose run web python manage.py startapp api
```

**Notes:**

* because we believe in microservices, our app should be fairly small. If it gets bigger, consider moving it out into multiple apps or even projects. Thus the fairly generic name `api` is OK. The projectname bears the specifics of the API. 

To get started, we'll simply expose Django's `User` object in our API:

```python 
from django.contrib.auth.models import User
from rest_framework import routers, serializers, viewsets

# Serializers define the API representation.
class UserSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = User
        fields = ('url', 'username', 'email', 'is_staff')

# ViewSets define the view behavior.
class UserViewSet(viewsets.ModelViewSet):
    queryset = User.objects.all()
    serializer_class = UserSerializer

# Routers provide an easy way of automatically determining the URL conf.
router = routers.DefaultRouter()
router.register(r'users', UserViewSet)
```

* The basic parts are annoted with comments in the code above

### Add our API to urls

Finally, we need to add our api to `urls.py` so that we can access the API from thw web:

`todoapp/urls.py`: 

```python

# you'll need to add the include import
from django.conf.urls import url, include
from django.contrib import admin

# here we import the router from our views.py
# the router handles all url mapping for our app
from api.views import router 

from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    url(r'^admin/', admin.site.urls),

    # This includes all our registered ViewSets
    url(r'^', include(router.urls)),
    
    # This provides the ability to login to the app
    url(r'^api-auth/', include('rest_framework.urls', namespace='rest_framework'))

] 

## Setting up static files for development:
if settings.DEBUG == True:
  urlpatterns = urlpatterns + static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)

```

## View our App

You can not fire up the server and you should see the DRF browsable API:

```
docker-compose up
```

Find the server's IP:

```
$ docker-machine ip default
> 1.2.3.4
```

Open in the browser: `1.2.3.4:8000`