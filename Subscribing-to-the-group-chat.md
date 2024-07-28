User flow:

Користувач коли натискає на країну в випадаючому списку країн, він бачить інформацію по чату (назву країни, кількість підписників і отримує вхідні повідомлення та ін.) але не має змоги відправляти полвідомлення. Для того, щоб підписатися на країну і мати змогу відправляти повідомлення треба натиснути кнопку Join, пілся натискання на цю кнопку з'являється інпут і кнопка відправки.

Коли юзер відкриває країну, запит іде на WS `/chat/countries/open` ендпоінт. В body завжди відпрвляється:

```json
{
 "flagCode": "string"
 "userId": "string",
 "countryName" : "string"
}
```

Відповідь WS /countries/{countryName}: 
* country - country DTO
*  isSubscribed - чи юзер підписаний на країну


```json
{
 "country" : {
    "id": "number",
    "countryName": "string",
    "flagCode": "string",
    "groupMessages": "Message[]",
    "partisipants_amount": "Partisipant[]"
 },
 "isSubscribed" : "boolean"
}



```

При відправці повідомлення, запит іде на WS `/chat/group-messages` ендпоінт. В body відпрвляється:

```json
{
 "content": "string"
 "countryId": "number",
 "senderId" : "number"
}
```

Відповідь WS /countries/{countryName}/messages: 

```json
{
  "id": "number",
  "userName":"string",
  "userEmail":"string",
  "about": "string",
  "creationDate": "string",
  "id": "number",
  "content": "string"
}

```

Приєднання HTTP POST
/countries/{name}/join


```json
{
 "userId": "number",
}
```