##### Signing up with this unique username
```
POST /signup
```
##### JSON
| Name | Type | Description |
|------|-------|------------|
| firstname | string | **Required.** Firstname of the user |
| lastname | string | **Required.** Lastname of the user |
| username | string | **Required.** Desired username|
| password | string | **Required.** Desired password|

##### Response
```json
{
  "api_token": "eyJhbGciOiJIUzI1NiJ9.eyJpZCI6MSwiZXhwaXJlcyI6MTQ2Njk4MTIxMi4yODA0MjMsInVzZXJuYW1lIjoiaXNoYW5raGFyZTA3In0.cRlM0w2u6DSj6wUVLJi6Hyv2-x6ezRPVdpbFgWnX1os", 
  "status": "signup succesful"
}
```

###### Example
```python
import requests
response = requests.post('http://wingify-challenge.herokuapp.com/signup', json=dict(firstname='ishan',
                lastname='khare', username='ishankhare07', password='password'))
response.json()
{
  'api_token': 'eyJhbGciOiJIUzI1NiJ9.eyJpZCI6MSwiZXhwaXJlcyI6MTQ2Njk4MTIxMi4yODA0MjMsInVzZXJuYW1lIjoiaXNoYW5raGFyZTA3In0.cRlM0w2u6DSj6wUVLJi6Hyv2-x6ezRPVdpbFgWnX1os',
  'status': 'signup succesful'
}
```
