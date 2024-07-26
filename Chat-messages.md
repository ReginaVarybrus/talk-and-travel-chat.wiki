Create message:
WS ``` /group-messages ```
```json
{
 "content": "string",
 "countryId": "number",
 "senderId": "number"
}
```

Subscribe to receive chat messages of a specific country:
WS ``` /countries/{name}/messages ```
```json
{
 "id": "number",
 "content": "string",
 "creationDate": "number",
 "user": {
     "id": "number",
     "userName": "string",
     "userEmail": "string",
     "about": "string"
  }
}
```