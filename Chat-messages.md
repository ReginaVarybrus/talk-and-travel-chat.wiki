# Create message:
WS ``` /group-messages ```
```json
{
 "content": "string",
 "countryId": "number",
 "senderId": "number"
}
```

# Subscribe to receive chat messages of a specific country:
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

# Messages pagination
## Unread messages
Не залежно від того який чат відкриє юзер:
* приватний
* новий чат
* чат на який він вже підписаний
Лічильник непрочитаних повідомлень буде показуватись.

Якщо користувач уже відкривав чат то список повідомлень буде формуватись відносно поля ```lastReadMessageId```.
Коли юзер читає чат, на сервер відправляється запит на оновлення поля ```lastReadMessageId```. \
HTTP PUT```/countries/{id}/last-read-message```
```json
{
  "userId" : "number", 
  "newLastReadMessageId" : "number"
}
```

Наприклад:
Нехай зараз у чаті Albania 300 повідомлень, на момент коли користувач відкрив чат вперше було 150 повідомлень,
тоді коли він відкриє його зараз то прийде список повідомлень від 125 до 175, тобто список сформувався відносно поля ```lastReadMessageId```
який вказував на 150 повідомлення як останнє прочитане.

## Pagination
Завантаження повідомлень в чат відбувається асинхронно через HTTP запит\
HTTP GET ```/countries/{name}/messages ```
Параметри:
* userId  - id користувача який відкрив чат
* fromMessageId  - id повідомлення від якого буде відраховуватись новий список
* direction - направлення, вверх або вниз
* size  - максимальний розмір списку

Відповідь
```
MessageDto[]
```