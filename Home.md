Welcome to the wingify-challenge wiki!

## Api Docs

1. Signup
  * [Checking available usernames](https://github.com/ishankhare07/wingify-challenge/wiki/Check-available-usernames)
  * [Signing up](https://github.com/ishankhare07/wingify-challenge/wiki/Signing-up)
2. [Login](https://github.com/ishankhare07/wingify-challenge/wiki/Login)
3. [Using the Api Token](https://github.com/ishankhare07/wingify-challenge/wiki/Using-Api-Token)
4. [Create a new item](https://github.com/ishankhare07/wingify-challenge/wiki/Create-new-Item)
5. [Get Items created by a user](https://github.com/ishankhare07/wingify-challenge/wiki/Get-user-items)
6. [Get Item through `item_id`](https://github.com/ishankhare07/wingify-challenge/wiki/Get-item-through-item-id)
7. [Search items](https://github.com/ishankhare07/wingify-challenge/wiki/Searching-items)

## Getting help

The api is helpful in itself, for example
```python
import requests
response = requests.get('http://wingify-challenge.herokuapp.com/login')
response.json()
{
  'message': {
    'username': 'username is required',
    'password': 'password is required'
  }
}

response = requests.post('http://wingify-challenge.herokuapp.com/item/create')
response.json()
{
  'message': {
    'quantity': 'Missing required parameter in the JSON body',
    'Authorization': 'Authorization header needs to be set with api token',
    'item_name': 'Missing required parameter in the JSON body'
  }
}
```

> This kind of help methods are provided by almost every endpoint that the Api defines, feel free to explore