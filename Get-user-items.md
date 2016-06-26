##### Get items created by user
```
GET /<username>
```

###### Example
```python
response = requests.get('http://wingify-challenge.herokuapp.com/ishankhare07', headers=headers)

response.json()

{
  'data': [
    '{
      "quantity": 5,
      "user_id": 1,
      "description":
      "Book on advanced python programming",
      "item_id": 1, "name": "Programming Python"
     }',
    '{
      "quantity": 5,
      "user_id": 1,
      "description": "Introduction to programming in erlang",
      "item_id": 2, "name": "Learning Erlang"
    }'
  ],
  'status': 'success'
}
```