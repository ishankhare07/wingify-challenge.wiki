##### Getting item through item id
```
GET /item/<item_id>
```

###### Example
```python
response = requests.get('http://wingify-challenge.herokuapp.com/item/2', headers=headers)

response.json()

{
  'data': '{
    "quantity": 5,
    "user_id": 1,
    "description": "Introduction to programming in erlang",
    "item_id": 2,
    "name": "Learning Erlang"
  }'
}
```