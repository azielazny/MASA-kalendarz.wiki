# Backend API (/comments/)
**Content-Type odpowiedzi**: *application/json* (całe API)

## Comments

### List (/comments/list/:eventid/:lastknowncid)
Listowanie komentarzy dla danego eventu (:eventid), rozpoczynając od komentarza o wyższym id niż :lastknowncid  
**Metoda HTTP**: GET  
**Content-Type zapytania**: N/D  
**UWAGA!** Zapytanie CORS musi być odpowiednio zdefiniowane (odpowiednie nagłówki), tak aby wygenerowało *de facto* dwa 
#### Parametry zapytania
| nazwa | opis | wymagane dane |
| --------- | ----------------- | ------------------------- |
| :eventid | numer id wydarzenia | (int) |
| :lastknowncid | ostatni znany identyfikator komentarza | (int) |
#### Odpowiedź
```json
{
  "code": 200,
  "status": "OK",
  "count": 3,
  "comments": [
    {
      "comment_id": 5,
      "event_id": 25,
      "user_id": 1,
      "user_name": "",
      "creat_ts": 1496339982,
      "comment": "Testowy komentarz."
    },
    {
      "comment_id": 6,
      "event_id": 25,
      "user_id": 2,
      "user_name": "",
      "creat_ts": 1496340007,
      "comment": "Nie."
    },
    {
      "comment_id": 7,
      "event_id": 25,
      "user_id": 0,
      "user_name": "Testowy U\u017cytkownik Niezalogowany",
      "creat_ts": 1496342160,
      "comment": "I zn\u00f3w testowy komentarz..."
    }
  ],
  "users": {
    "u1": {
      "user_id": null,
      "external_id": null,
      "create_ts": null,
      "create_ip": null,
      "s_login_ts": null,
      "s_login_ip": null,
      "email": "oustish@gmail.com",
      "name": "Szymon Oracki",
      "avatar": "https:\/\/lh3.googleusercontent.com\/-pn-VLS9wNy8\/AAAAAAAAAAI\/AAAAAAAAAFE\/Vpd032prcEY\/s96-c\/photo.jpg",
      "settings": null
    },
    "u2": {
      "user_id": null,
      "external_id": null,
      "create_ts": null,
      "create_ip": null,
      "s_login_ts": null,
      "s_login_ip": null,
      "email": "szymon.oracki@oustish.pl",
      "name": "Szymon Oracki",
      "avatar": "https:\/\/lh5.googleusercontent.com\/-cLRLmV7ltMc\/AAAAAAAAAAI\/AAAAAAAAAAA\/AHalGhpgbuANXkdXWrYfzIhz0Zza57_73A\/s96-c\/photo.jpg",
      "settings": null
    }
  }
}
```
<hr />



### Add (/comments/add/:eventid)
Dodawanie komentarza do wydarzenia  
**Metoda HTTP**: POST  
**Content-Type zapytania**: application/json  
**UWAGA!** Należy zapytanie zdefiniować jako zapytanie CORS w używanej bibliotece!
#### Parametry zapytania
| nazwa | opis | wymagane dane |
| --------- | ----------------- | ------------------------- |
| :eventid | numer id wydarzenia | (int) |
#### Pola zapytania
| nazwa | opis | wymagane dane |
| --------- | ----------------- | ------------------------- |
| username | nazwa użytkownika | maks. znaków: 300; należy wypełnić automatycznie nazwą użytkownika jeżeli jest zalogowany |
| comment | treść komentarza | maks. znaków: 65 535 |
 #### Odpowiedź
```json
{
    // tbd
}
```
<hr />



### Remove (/comments/remove/:commentid)
Usuwanie komentarza  
**Metoda HTTP**: GET  
**Content-Type zapytania**: N/D  
#### Parametry zapytania
| nazwa | opis | wymagane dane |
| --------- | ----------------- | ------------------------- |
| :commentid | numer id komentarza | (int) |
 #### Odpowiedź
```json
{
    // tbd
}
```
<hr />