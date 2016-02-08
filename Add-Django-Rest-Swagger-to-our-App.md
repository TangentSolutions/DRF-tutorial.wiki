# Add DRF-swagger

Installing swagger is easy:

**Add to requirements**

```python
django-rest-swagger
```

Add to installed apps;

```python
INSTALLED_APPS = (
        ...
        'rest_framework_swagger',
    )
```

Add to urls:

```python
patterns = ('',
    ...
    url(r'^explorer/', include('rest_framework_swagger.urls')),
)
```

Finally, you'll need to `collectstatic`:

```bash
docker-compose run --rm web python manage.py collectstatic 
```

All done. 

_But wait there's more_

## Configuring Swagger for fun and profit

* All global conigurations can be found [here](http://django-rest-swagger.readthedocs.org/en/latest/settings.html)
* YAML API annotations can be found [here](http://django-rest-swagger.readthedocs.org/en/latest/yaml.html)

### 1. Let's make logging in a more effortless process 

**Require login:**

in `docker_settings.py`:

```
SWAGGER_SETTINGS = {
    'is_authenticated': True,
    'permission_denied_handler': 'api.permissions.swagger_permission_denied_handler',
    'info': {
        'contact': 'team-lead@tangentsolutions.co.za',
        'title': 'UserService API',
        'description': """
Welcome to the docs for the UserService

<h2>Authentication</h2>

<p>This API users TOKEN authentication. 
Get the token for an existing user, 
and make sure to add the AUTHORIZATION header to all rquests.
</p>
e.g.:<br/>
<pre><code>curl -X GET http://127.0.0.1:8000/users/ \\
  -H 'Authorization: Token 1234...'
</code></pre>

""",        
    },
}
```

The description field is useful, because you can use it to document any other behaviour that is general to the API as a whole. Examples that you might document here are: 

* Authentication 
* General API standards 
* .. etc

**Note:** unfortunately the docs appear not to support markdown, they do however parse regular HTML. 


Write our permission denied handler:

`permissions.py`
```
def swagger_permission_denied_handler(request):

    redirect_url = "/api-auth/login/?next=/explorer/"
    return HttpResponseRedirect(redirect_url)
```

Verify that our permissions handler is doing what it's supposed to do:

>Swagger login redirect
- anon user is redirected
- logged in user is not redirected

```python
class SwaggerLoginRedirect(TestCase):


    def setUp(self):
        self.c = Client()
        self.explorer_url = '/explorer/'


    def test_anon_user_is_redirected(self):

        response = self.c.get(self.explorer_url, follow=True)
        
        expected_redirect_chain = ('/api-auth/login/?next=/explorer/', 302)
        
        assert response.redirect_chain[0] == expected_redirect_chain, \
            'Expect 302 Temp redirect to API auth screen. Got: {}' . format (response.redirect_chain)


    def test_logged_in_user_is_not_redirected(self):

        user = User.objects.create_user("joe", "joe@soap.com", password="pass")
        self.c.login(username="joe", password="pass")

        response = self.c.get(self.explorer_url)
        assert response.status_code == 200, \
          'Expect a logged-in user to be able to view the explorer. Got: {}' . format (response.status_code)

```

### 2. Marking up our API with YAML docstrings

You can use YAML to provide improved documentation for the API. 

Here is an example where we have marked up our `UserViewSet` to provide some better documentation:

```python
class UserViewSet(viewsets.ModelViewSet):

    queryset = User.objects.all()
    serializer_class = UserSerializer
    permission_classes = (IsSelfOrSuperUser, )

    def list(self, request, *args, **kwargs):
        """
        List all users. 

        **Notes:**

        * Requires authenticated user

        **Example usage:**
        
            import requests
            response = requests.get('/users/')

        **Example response:**

            [
              {
                "url": "http://192.168.99.100:8000/users/1/",
                "username": "admin",
                "email": "a@b.com",
                "is_staff": true,
                "first_name": "",
                "last_name": ""
              }
            ]



        ---
        responseMessages:
        - code: 403
          message: Not authenticated

        consumes:
            - application/json
        produces:
            - application/json
        """
        return super(UserViewSet, self).list(request, *args, **kwargs)

```

Unfortunately, for `ViewSets` you will need to over-ride the base method so as to provide the documentation that is needed. As you can see, we simply provide the method and call it's parent:

```python
def list(self, request, *args, **kwargs):
    """
    ...
    """
    return super(UserViewSet, self).list(request, *args, **kwargs)
```

See the [ViewSet docs](http://www.django-rest-framework.org/api-guide/viewsets/#marking-extra-actions-for-routing) to understand the base methods which are inherited

**Notes**

* If you have `markdown` installed, you can use markdown in your docstrings. 
* Before the `---` is devoted to your description. After the `---` is where you provide your Django Rest Swagger parameters etc. 


---
Read the docs [here](http://django-rest-swagger.readthedocs.org/en/latest/yaml.html) for further examples

## Final Result

With the example above, we should get a nice enhanced Swagger interface looking something like this:

**Overview**

![Overview of documentation](https://s3.amazonaws.com/dropbox.christo/overview.png)

**GET /users/**

![Users docsn](https://s3.amazonaws.com/dropbox.christo/users.png)