#### Creating a new item
```
POST /item/create
```
JSON

|Name|Type|Description|
|----|----|--------|
|item_name|string|**Required.** Name of the item|
|quantity|int|**Required.** Quantity of item|
|description|string|Description of the item|

###### Example
```python
response = requests.post('http://wingify-challenge.herokuapp.com/item/create',
                          headers=headers,
                          json=dict(item_name="Programming Python",
                                    description="Book on advanced python programming",
                                    quantity=5))
response.json()

{
  'item_id': 1,
  'message': 'successfully added item',
  'status': 'success'
}
```