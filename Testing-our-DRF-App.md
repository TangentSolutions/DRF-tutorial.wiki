In the previous section: [[Getting started with DRF]] we set up a very basic API using DRF. In this section We'll go over how we can use a TDD approach to build our app.

Code for this tutorial is available [here](https://github.com/TangentSolutions/DRF-tutorial/releases/tag/0.2)

## Test our App: 

Since we believe in TDD, as we write code, we use unit tests to verify that it is working as we expect. 

Django, being the nice chap that it is, has already created a test file for us in `api/tests.py`

Let's ask some questions of our system: 

First, let's auto-run our tests in the docker container:

```
docker-compose run web sniffer
```

Now: whenever we change code we'll get instant feedback letting us know if we've broken anything.

The way we've set it up, DRF is currently serving the following urls:

```
GET /user/
GET /user/{pk}
POST /user/
DELETE /user/{pk}
```

Let's quickly setup some tests to verify that that's happening: 

```python

class UserAPITestCase(TestCase):

    """
    User API
    """

    def setUp(self):
        self.c = Client()

        self.normal_user = User.objects.create_user(
            username="joe", password="password", email="joe@soap.com")
        self.superuser = User.objects.create_superuser(
            username="clark", password="supersecret", email="joe@soap.com")

    def test_can_get_user_list(self):
        """GET /user returns a list of users"""
        assert False is True
    
    def test_get_user_returns_correct_fields(self):
        """GET /user/{pk} returns a user"""
        assert False is True
        
    def test_cannot_create_user_if_not_logged_in(self):
        """POST /user/ returns 401 AUTHENTICATIOD REQUIRED if not logged in"""
        assert False is True
        
    def test_only_staff_can_create_user(self):
        """POST /user/ returns 403 AUTHENTICATIOD REQUIRED for 
a logged in user who is not superuser"""
        assert False is True
        
    def test_can_create_user_if_logged_in(self):
        """POST /user/ returns 201 CREATED for a valid logged in superuser"""
        assert False is True

    def tearDown(self):
        for user in User.objects.all():
            user.delete()

```

* `setUp()` is run before each test. Here, we create two users. One normal, and one superuser. 
  * This is a major advantage of unit testing - the abiliy to reliably create a known environment. For example, in this case, we know that our database has exactly 2 users. 
* `tearDown()` is run _after_ each test. In this case we are making sure that we delete any users which might have been created. This isn't necessarily necessary since Django clears that database between each test anyway. Still. it doesn't hurt ;) 
* This is a blank scaffolding which describes the functionality that we expect from our API. Obviously if we were to run this, all the tests would fail (because we have `assert False is True` in each test. 

Let's start fleshing out our tests: 

**GET /users/**

```python
    def test_can_get_user_list(self):
        """GET /user returns a list of users"""
        url = reverse("user-list")
        response = self.c.get(url)

        assert response.status_code == 200, \
            "Expect 200 OK. got: {}" . format(response.status_code)
        num_users = len(response.json())

        assert num_users == 2, \
            "Expect it to return exactly 2 users. Got: {}" . format(num_users)
```

**Notes:**
* `self.c` is the Test `Client` which we setup in `setUp()`. This is a Django utility which helps for testing views. 
* We make a request to GET /users/ using the Test Client. 
* We validate that we get a 200 OK response
* We make sure that it returns a list of users which is exectly 2 in length (because we know there are exactly 2 users in the database)
* We use Django's `reverse()` to get the url.

**GET /users/{pk}/**

```python
def test_get_user_returns_correct_fields(self):
        """GET /user/{pk} returns a user"""

        expected_fields = ['url', 'username', 'email', 'is_staff']
        url = reverse("user-detail", args=[self.normal_user.pk])
        response = self.c.get(url)

        assert response.status_code == 200, \
            "Expect 200 OK. got: {}" . format(response.status_code)

        assert response.json()["is_staff"] == False
        assert response.json()["username"] == "joe"
        assert response.json()["email"] == "joe@soap.com"
        expected_url = "http://testserver/users/{}/" . format(
            self.normal_user.pk)
        assert response.json()["url"] == expected_url, \
            'Expect url to be set. Got: {}' . format(response.json()["url"])

```
**Notes:**

* Here we check that the correct information is returned. 

**POST /users/**

```python
def test_cannot_create_user_if_not_logged_in(self):
        """POST /user/ returns 401 AUTHENTICATIOD REQUIRED if not logged in"""

        data = {
            "username": "joe2",
            "email": "joe2@soap.com",
            "password": "pass"
        }
        url = reverse("user-list")
        response = self.c.post(url, data)
        assert response.status_code == 403, \
            "Expect 403 AUTHENTICATION REQUIRED. got: {}" . format(
                response.status_code)
        assert User.objects.count() == 2, \
        	'Expect no new users to have been created'

    def test_only_staff_can_create_user(self):
        """POST /user/ returns 403 AUTHENTICATIOD REQUIRED for 
a logged in user who is not superuser"""

        data = {
            "username": "joe2",
            "email": "joe2@soap.com",
            "password": "pass"
        }
        url = reverse("user-list")

        self.c.login(username="joe", password="password")
        response = self.c.post(url, data)

        assert response.status_code == 403, \
            'Expect 403 created. Got: {}' . format (response.status_code)
        assert User.objects.count() == 2, \
        	'Expect no new users to have been created'


    def test_can_create_user_if_logged_in(self):
        """POST /user/ returns 201 CREATED for a valid logged in user"""

        data = {
            "username": "joe2",
            "email": "joe2@soap.com",
            "password": "pass"
        }
        url = reverse("user-list")

        self.c.login(username="clark", password="supersecret")
        response = self.c.post(url, data)

        assert response.status_code == 201, \
            'Expect 201 created. Got: {}' . format (response.status_code)
        assert User.objects.count() == 3, \
        	'Expect a new user to have been created'

```

**Notes:**

* unit testing really comes in handy when it comes to things like testing states and testing permissions. Here we test three different scenarios: a non-loggedin user (`403`). A logged in normal user (`403`) and a superuser (`201`). 
* Again, because we are able to reliably create users that meet our criteria, it's easy to test with users who have the respective credentials. 
  * Simple things like access to pages - which are so easy to unit test - can easily fall through the cracks if you don't take the time to write your tests. 
* We are also able to verify that a user has been created - or has not been created in the case of a 403 - by querying the database: 
        
        assert User.objects.count() == 2, \
        	'Expect no new users to have been created'
        
* That sentance at the end of our assertions: `'Expect 403 created. Got: {}' . format (response.status_code)` is also handy in helping us debug what has gone wrong. 

## Refactoring code

Another place where unit testing is really helpful is when it comes time to change our code. Becuase the tests explain what the code is trying to achieve. As a result, we can make changes and be more confident that: 
1. If there are side-effects to our changes, that the tests will let us know where these are. 
2. That by reading the tests: we can see how the original developer expected the code to run (and based on that we can make an educated decision with regards to our changes - rather than shooting in the dark). 

In the example above: perhaps we now decide that we don't want just anyone to be able to view users (`user-list` and `user-detail`). Let's change it so that only logged in users can view this. 

**Require authentication on our GET views:**

In general, we only want to let authenticated users to view our API. So we'll simply change the default in settings to be: `DjangoModelPermissions`

```python
# Rest framework settings
REST_FRAMEWORK = {
    # Use Django's standard `django.contrib.auth` permissions,
    # or allow read-only access for unauthenticated users.
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.DjangoModelPermissions'
    ]
}
```

Now, when we run our tests, we get 2 failures with the `AssertionError`: _AssertionError: Expect 200 OK. got: 403_. Looking at which tests failed. This isn't surprising, cause this is exactly the change we expect. So we must update our tests to reflect reality: Change the assertions to: 

```python
assert response.status_code == 403, \
  "Expect 403 OK. got: {}" . format(response.status_code)
```

Now our tests should be passing. Let's quickly write a test to make sure that a logged in user can get to these pages: 

```python
	def test_logged_in_user_can_get_list(self):
        """GET /user returns a list of users for a valid logged in user"""
        
        self.c.login(username="joe", password="password")
        url = reverse("user-list")
        response = self.c.get(url)

        assert response.status_code == 200, \
            "Expect 403 OK. got: {}" . format(response.status_code)
        num_users = len(response.json())  
        assert num_users == 2, \
          'Expect exactly 2 users. Got: {}' . format (num_users)  
```

* We log the user in with `self.c.login()`. 
* Verify 200 OK
* Verfiy returns a list of all the users (exactly 2)

I'll let you write the corresponding test for `user-detail`

**Change 2: User A should not be able to view user B's information**

Ok. so Joe should not be able to see Clark's details. That's easy to test. Let's quickly write a test for that: 

```python
    def test_cannot_view_user_detail_of_different_user(self):
        """A user should not be able to get details of another user"""

        self.c.login(username="joe", password="password")
        url = reverse("user-detail", args=[self.superuser.pk])
        response = self.c.get(url)

        assert response.status_code == 403,
            "Expect not to be able to view another user's details. Expected 403. Got: {}" . format (response.status_code)

```

**Notes:**

* Here, we login as Joe and we try to get the details of Clark. 
* We expect this to return a 403. 

Now, since we haven't yet implemented this, this test will fail. Let's go ahead and fix that. 

First; we need to write a permissions class: 

`nano api/permissions.py`

```python
from rest_framework import permissions

class IsSelfOrSuperUser(permissions.BasePermission):
    """
    Object-level permission to only allow owners of an object to edit it.
    Assumes the model instance has an `owner` attribute.
    """

    def has_object_permission(self, request, view, obj):
        
        # Instance must have an attribute named `owner`.
        if request.user.is_superuser:
        	return True
        return obj.pk == request.user.pk
```

Let's test that this class does what we expect. Namely: 


>Permissions test case
- superuser returns true
- can edit self
- cannot edit other user

```python
class MockRequest:
    pass

class PermissionsTestCase(TestCase):

    def setUp(self):            

        self.mock_request = MockRequest()
        self.perms = IsSelfOrSuperUser()
        self.normal_user = User.objects.create_user(
            username="joe", password="password", email="joe@soap.com")
        self.superuser = User.objects.create_superuser(
            username="clark", password="supersecret", email="joe@soap.com")

    def test_superuser_returns_true(self):

        self.mock_request.user = self.superuser
        
        result = self.perms.has_object_permission(self.mock_request, None, self.normal_user)
        assert result is True

    def test_can_edit_self(self):

        self.mock_request.user = self.normal_user
        
        result = self.perms.has_object_permission(self.mock_request, None, self.normal_user)
        assert result is True    

    def test_cannot_edit_other_user(self):

        self.mock_request.user = self.normal_user
        
        result = self.perms.has_object_permission(self.mock_request, None, self.superuser)
        assert result is False

```

**Notes:**

* All pretty straight-forward. Notice how we're able to unit test this class in isolation. With manual testing we would need to work out a way to trigger this piece of code from the front-end .. and that could be trickly. With unit testing we are able to surgically get to the exact piece of code that we want. 
* We use a MockObject: `MockRequest` to create a request which has the user which we need attached to it. Notice how we are able to manipulate the code to exercise the parts that we want to get at. 

We can narrow down the tests that we run to only these ones by adding `api.tests.PermissionsTestCase` to the end of our command: 

```
docker-compose run --rm web python manage.py test api.tests.PermissionsTestCase -s
```

Add our new permissions to the `UserViewSet`

```python
from api.permissions import IsSelfOrSuperUser

...

class UserViewSet(viewsets.ModelViewSet):
    ...
    permission_classes = (IsSelfOrSuperUser, )
```

Now, when we run our tests a couple of the tests are failing: 

```bash

======================================================================
FAIL: POST /user/ returns 401 AUTHENTICATIOD REQUIRED if not logged in
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/code/api/tests.py", line 91, in test_cannot_create_user_if_not_logged_in
    response.status_code)
AssertionError: Expect 403 AUTHENTICATION REQUIRED. got: 201

======================================================================
FAIL: GET /user requires a logged in user
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/code/api/tests.py", line 27, in test_get_list_requires_login
    "Expect 403 OK. got: {}" . format(response.status_code)
AssertionError: Expect 403 OK. got: 200

======================================================================
FAIL: POST /user/ returns 403 AUTHENTICATIOD REQUIRED for
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/code/api/tests.py", line 110, in test_only_staff_can_create_user
    'Expect 403 created. Got: {}' . format (response.status_code)
AssertionError: Expect 403 created. Got: 201

```

Oh. Right. We also need to override the: `has_permission()` method:

```python
def has_permission(self, request, view):
    return request.user.is_authenticated()
```

Run the tests again: 

```bash
======================================================================
FAIL: POST /user/ returns 403 AUTHENTICATIOD REQUIRED for
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/code/api/tests.py", line 133, in test_only_staff_can_create_user
    'Expect 403 created. Got: {}' . format (response.status_code)
AssertionError: Expect 403 created. Got: 201
```

Hmm .. still not quite there. Though we do want our user to have access to edit, we don't want them to be able to _create_ or _delete_ users. We need to make some updates to `has_permissions()`. We need:

- non-logged in user can't access anything 
- logged-in user can access read only methods and `PUT/PATCH`, but can't `CREATE/DELETE`. 
- superuser can do anything.

Let's write some quick test cases. It's nice that we can now focus on just the piece of code we want to edit:

```python
def test_normal_user_cant_create_or_delete(self):
        """An normal user should not be able to create or delete a user"""

        normal_user_cant = ['create', 'delete']

        self.mock_request.user = self.normal_user 

        for action in normal_user_cant:
            self.mock_view.action = action

            result = self.perms.has_permission(self.mock_request, self.mock_view)
            assert result == False, \
                'Expect normal user doesnt not have access to CREATE.'

    def test_normal_user_can_view_and_update(self):

        normal_user_can = ['list', 'detail', 'retrieve', 'update', 'partial_update']

        self.mock_request.user = self.normal_user 

        for action in normal_user_can:
            self.mock_view.action = action

            result = self.perms.has_permission(self.mock_request, self.mock_view)
            assert result == True, \
                'Expect normal user can view and update records'


    def test_not_loggedin_user_cannot_access_anything(self):

        self.mock_request.user = AnonymousUser()
        result = self.perms.has_permission(self.mock_request, self.mock_view)
        assert result == False, \
            'Not logged in always returns False. Got: {}' . format (result)

    def test_superuser_can_do_anything(self):

        self.mock_request.user = self.superuser
        all_actions = ['list', 'detail', 'create', 'retrieve', 'destroy', 'update', 'partial_update']
        for action in all_actions:
            self.mock_view.action = action
            result = self.perms.has_permission(self.mock_request, self.mock_view)
            assert result is True, \
              'Expect superuser can access anything. got: {}' . format (result)


```

.. and then let's make sure these all pass: 

```python
    def has_permission(self, request, view):

        user_not_logged_in = not request.user.is_authenticated()
        if user_not_logged_in:
            return False

        if request.user.is_superuser:
            return True

        # only normal users from here down:
        if view.action in ['create', 'delete']:
            return False

        return True
```

Happiness. They're all passing: 

> Permissions test case
- can edit self
- cannot edit other user
- normal user can view and update
- An normal user should not be able to create or delete a user
- not loggedin user cannot access anything
- superuser can do anything

> User API
- POST /user/ returns 201 CREATED for a valid logged in user
- POST /user/ returns 401 AUTHENTICATIOD REQUIRED if not logged in
- A user should not be able to get details of another user
- GET /user requires a logged in user
- GET /user/{pk} returns 403 for non-loggedin user
- GET /user/{pk} A user should be able to edit their own details
- GET /user returns a list of users for a valid logged in user
- GET /user/{pk} works if a user is logged in
- POST /user/ returns 403 AUTHENTICATIOD REQUIRED for 
a logged in user who is not superuser

Nicely done. 

## The benefits of TDD 

It may seem like a lot of extra work, but in the long run, once you get used to this form of development, you'll find it gets quicker and quicker. Some of the benefits are: 

* Execute exactly the code you want and quickly make changes
* Easily create and test different scenarios which might be difficult to create manually 
* Document the intention of your code as you go
* Capture unexpected side-effects from new code that is added - as you write
* Incredibly short feedback loop from writing to running code
* Code that is easier to test is typically better designed than that that is not


## Getting even more out of our specs: 

So now we have excellent test coverage. But Django has a couple more tools we can use to improve the feedback we're getting from our tests. 

**Add some requirements:**

```bash
pip install nose django_nose pinocchio
```

In `docker_settings.py` add: 

```python
TEST_RUNNER = 'django_nose.NoseTestSuiteRunner'
NOSE_ARGS = ['--with-spec', '--spec-color', 
         '--with-coverage', '--cover-html', 
         '--cover-package=.', '--cover-html-dir=reports/cover']
         
```

Now, when you run tests with: `docker run web python manage.py tests`

You should get nice spec based output as well as a code coverage breakdown:

![ouput](https://s3.amazonaws.com/dropbox.christo/Screen+Shot+2016-02-05+at+2.59.27+PM.png)

It will also generate an html code coverage report at `reports/cover/index.html`

**Let's keep ourselves honest**

`nano .git/hooks/pre-push`

```
docker-compose run web python manage.py test
RESULT=$?
if [ $RESULT -ne 0 ]; then 
    echo ""
    echo ""
    echo "\******************"
    echo "Oh hell no!"
    echo "The tests have failed. Cancelling push"
    echo "------------------"
    echo "If you _really_ want to push this code run: git push origin master --no-verify"
    echo ""
    exit 1
fi
```

This will automatically run the tests before we push to github. If they fail, it will not push.

