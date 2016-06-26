##### Check for available usernames
```
GET /check_existing/<username>
```
###### Example
```python
import requests
response = requests.get('http://wingify-challenge.herokuapp.com/check_existing/ishankhare07')
response.json()
{'message': 'ishankhare07 unique', 'status': 'success'}
```