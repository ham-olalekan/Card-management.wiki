### Look-up a card

`GET {base_url}/card-scheme/verify/{card_number}`

Path-Params -- `card_number` type String

__Response_Body__

```javascripts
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
