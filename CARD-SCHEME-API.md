### Look-up a card

`GET {base_url}/card-scheme/verify/{card_number}`

Path-Params -- `card_number` type String

__Response_Body__

```javascript
{
    "success": true,
    "message": "successful",
    "payload": {
        "scheme": "Verve",
        "type": "DEBIT",
        "bank": "Access Bank"
    }
}
```

### Number of hits (Hit Count) 

`GET /card-scheme/stats?start=0&limit=3`

Path-Params -- `start`: type -> `int`; `limit`: type -> `int`

__Response_Body__

```javascript
{
    "success": true,
    "start": 0,
    "limit": 2,
    "size": 1,
    "payload": {
        "506104": 1
    }
}
```
               


