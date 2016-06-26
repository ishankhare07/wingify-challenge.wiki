#### Login
```
GET /login
```
JSON

| Name | Type | Description |
|-------|-------|-----------|
| username | string | username for the account |
| password | string | password for the account |

###### Example
```python
import requests
response = requests.get('http://wingify-challenge.herokuapp.com/login',
                         json=dict(username='ishankhare07', password='password'))
response.json()
{
  'api_token': 'eyJhbGciOiJIUzI1NiJ9.eyJpZCI6MSwiZXhwaXJlcyI6MTQ2Njk4MzIyOS4wODg0NjcsInVzZXJuYW1lIjoiaXNoYW5raGFyZTA3In0.As1QPWAqkjJlKI537Et23hznJyywdFy0V8qofrrfmxk',
  'status': 'login successful'
}
```