#### Using the Api token

The backend tries to authorize a request by looking for the api token under the `Authorization` request header. Best way to manage this is
```python
headers = {
'Authorization': api_token
}

# follow each request with this header
response = requests.get('http://wingify-challenge/item/346', headers=headers)
```
> Note: Api tokens are typically valid only for 2 hours