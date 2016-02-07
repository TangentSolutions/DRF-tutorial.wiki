Every API should have a health endpoint. In it's simplest form, this is an endpoint that monitoring software can ping to validate that our service is still available. The health endpoint should test the availability of any services on which our API relies. For example: SQL databases, services like Redis, ElasticSearch, or downstream APIs. 

First up, we test that `/health` returns `200 OK`:

```python
class HealthTestCase(TestCase):
    def setUp(self):
        self.c = APIClient()

    def test_health_endpoint(self):
        response = self.c.get('/health')
        assert response.status_code == 200, \
            "Expect 200 OK. got: {}" . format (response.status_code)

```

OK. Let's make this test work. We're adding a simple API endpoint, so we can simply extend `APIView`:

```python
class HealthViewSet(viewsets.ViewSet):

	permission_classes = (AllowAny, )

	def list(self, request, format=None):
		data = { "status": "up" }
		return response.Response(data)	

...
router.register(r'health', HealthViewSet, base_name='health')

```

**Notes:**

* We're using a simple `ViewSet` here. This is the simples of the available ViewSet classes. We'll simply over-ride the `list()` method (`GET /<base-name>/`). 
* We're going to use the `AllowAny` permission so this endpoint is open to the web
* Don't forget to register it! (note: we need to specify a `base_name` because there is no `queryset` from which DRF can infer a base-name. We use `health`. This means that `GET /health/` (`reverse('health-list')` will route to our `list()` method. 

Ok. That worked .. but it's not really much good is it. Let's try get something from the database so we can verify that the database is running: 


```python
class HealthViewSet(viewsets.ViewSet):

	permission_classes = (AllowAny, )

	def list(self, request, format=None):

		## make sure we can connect to the database
		all_statuses = []
		status = "up"
		
		db_status = self.__can_connect_to_db()

		all_statuses.append(db_status)

		if "down" in all_statuses:
			status = "down"

		data = {
			"data": {
				"explorer" : "/api-explorer",
			},
			"status": {
				"db": db_status,
				"status": status 
			}
		}
		return response.Response(data)	
```

Here we try to query the database. If anything goes wrong, we'll assume the DB is down. Not perfect, but it's a start ..

let's test that:

```python
class HealthTestCase(TestCase):
    def setUp(self):
        self.c = APIClient()
        self.status_fields = ['db', 'status']

    def test_health_endpoint_ok(self):
        url = reverse('health-list')
        response = self.c.get(url)
        assert response.status_code == 200, \
            "Expect 200 OK. got: {}" . format (response.status_code)

        expected_fields = ["db", "status"]

        for field in self.status_fields:
            assert response.json().get("status", {}).get(field, None) == "up", \
                "Expected field {} to exist" . format (field)

    @patch.object(User.objects, 'first')
    def test_determine_db_status(self, mock_query):
        """Health should not be ok if it cannot connect to the db"""

        mock_query.side_effect = DatabaseError()
        url = reverse('health-list')
        response = self.c.get(url)

        status = response.json().get("status", {})
        db_status = status.get('db')
        assert db_status == 'down', \
            'Expect DB to be down. Got: {}' . format (db_status)

        status = status.get('status')        
        assert status == 'down', \
            'Expect status to be down. Got: {}' . format (status)

```

**Notes:**

We use patching here: `@patch.object(User.objects, 'first')` mocks this method. We then specify: 

```
mock_query.side_effect = DatabaseError()
```

So that when we run the code: `User.objects.first()` we trigger a `DatabaseError()`. That's pretty neat, cause now we can make sure that our code does what we expect in the case that there is an issue connecting to the database. 

That is all.