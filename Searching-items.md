##### Searching items
```
GET /search/<search_query>
```

###### Example
```python
response = requests.get('http://wingify-challenge.herokuapp.com/search/programming', headers=headers)
response.json()
{
  'data': [
    {
      'item_id': 1,
      'name': 'Programming Python',
      'description': 'Book on advanced python programming',
      'quantity': 5,
      'user_id': 1
    },
    {
      'item_id': 2,
      'name': 'Learning Erlang',
      'description': 'Introduction to programming in erlang',
      'quantity': 5,
      'user_id': 1
    }
  ]
}
```