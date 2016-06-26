#### Login
```
GET /login
```
JSON

| Name | Type | Description |
|-------|-------|-----------|
| username | string | **Required.** Username for the account |
| password | string | **Required.** Password for the account |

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