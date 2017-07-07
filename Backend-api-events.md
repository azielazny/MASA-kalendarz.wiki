# Backend API (/events/)
**Content-Type odpowiedzi**: *application/json* (całe API poza /events/image/)

## Events

### Add (/events/add)
Dodawanie wydarzenia  
**Metoda HTTP**: POST  
**Content-Type zapytania**: application/json  
#### Pola zapytania (json)
| nazwa | opis | wymagane dane |
| --------- | ----------------- | ------------------------- |
| title | Title of the event | max. length: 500 |
| picture | base64-encoded picture representing an event | PNG, JPG; max 5MB |
| color | Color for minimalistic event representation | standard RGB color palette |
| visibility | Event visibility | public OR private |
| desc | Event description (w/ Markdown support) | max. length: 65535 |
| time | Defines timestamps and timezone; used to describe event length | N/D |
| * starts | Timestamp when event is starting | Unix-type timestamp |
| * ends | Timestamp when event is ending | Unix-type timestamp |
| * daylong | Indicates if event will take entire starting/ending days | Boolean |
| * timezone | Timezone for the timestamps | '+0100' format |
| location | Defines location where event is taking place | N/D |
| * lat | Latitude coord of the event location | N/D |
| * lon | Longitude coord of the event location | N/D |
| * country | Country where event is being held | N/D |
| * city | City where event is being held | N/D |
| * name | Venue name | N/D |
| * street | Name of the street/alley/etc. of the venue | N/D |
| * bnum | Venue building street number | N/D |
| reminder | Defines if a *reminder* box should appear inside app | N/D |
| * enabled | Sets if event reminder is enabled | Boolean |
| * treshold | Time (in seconds) how much before event starts the reminder should start to be displayed | Unix-type timestamp |
<hr />




### Remove (/events/remove/:eventid)
Usuwa wydarzenie  
**Metoda HTTP**: GET  
**Content-Type zapytania**: N/D
#### Parametry zapytania
| nazwa | opis | wymagane dane |
| --------- | ----------------- | ------------------------- |
| :eventid | ID wydarzenia do usunięcia | (int) |
<hr />




### List (/events/list/:access/:city/:startts/:endts/:page/:limit)
Listuje wszystkie wydarzenia dla danego miasta, poziomu dostępu, w zadanych datach. Sortowanie po dacie rozpoczęcia wydarzenia  
**Metoda HTTP**: GET  
**Content-Type zapytania**: N/A
#### Parametry
| nazwa | opis | wymagane dane |
| ------ | ------------ | ------------------ |
| :access | Poziom dostępu | 'public' ALBO 'private' |
| :city      | Nazwa miasta |  |
| :startts | Znak czasowy początku okresu przeszukiwania |  |
| :endts  | Znak czasowy końca okresu przeszukiwania |  |
| :page   | Strona wyników do zwrócenia |  |
| :limit    | Ilość rekordów na stronę |  |
#### Odpowiedź
```json
{
  "code": 200,
  "status": "OK",
  "count": 1,
  "events": [
    {
      "event_id": 1,
      "user_id": 1,
      "title": "Wydarzenie :D",
      "start_ts": 1495186816,
      "end_ts": 1495286816,
      "loc_name": "Politechnika Gda\u0144ska",
      "loc_street": "Narutowicza",
      "loc_bnum": "11\/12",
      "loc_city": "Gdansk",
      "loc_country": "Polska"
    }
  ]
}
```
<hr />




### Details (/events/details/:eventid)
Zwraca wszystkie dane o wydarzeniu  
**Metoda HTTP**: GET  
**Content-Type zapytania**: N/D
#### Parametry zapytania
| nazwa | opis | wymagane dane |
| --------- | ----------------- | ------------------------- |
| :eventid | ID wydarzenia | (int) |
#### Odpowiedź
```json
{
  "code": 200,
  "event": {
    "event_id": 1,
    "user_id": 1,
    "title": "Wydarzenie :D",
    "creat_ts": 1493186816,
    "mod_ts": 1493186816,
    "start_ts": 1495186816,
    "end_ts": 1495286816,
    "is_day_long": false,
    "timezone": "+0100",
    "visibility": "public",
    "description": "# Formatum populisque portus\r\n\r\n## Illa accingere fata\r\n\r\nLorem markdownum victore lugubris: puella lutea pars ma(...)",
    "loc_name": "Politechnika Gda\u0144ska",
    "loc_street": "Narutowicza",
    "loc_bnum": "11\/12",
    "loc_city": "Gdansk",
    "loc_country": "Polska",
    "loc_lat": "54.3704757",
    "loc_lon": "18.6202317",
    "enabled": true,
    "is_remind_set": true,
    "remind_threshold": 604800,
    "category": 0,
    "attendants": 64
  },
  "status": "OK"
}
```
<hr />


### Image (/events/image/:eventid)
Zwraca zdjęcie dodane do wydarzenia  
**Metoda HTTP**: GET  
**Content-Type zapytania**: N/D
#### Parametry zapytania
| nazwa | opis | wymagane dane |
| --------- | ----------------- | ------------------------- |
| :eventid | ID wydarzenia | (int) |
#### Odpowiedź
Dane binarne zdjęcia, z ustawionym nagłówkiem Content-Type
<hr />



### Enroll (/events/enroll/:eventid)
Zapisuje informację o uczestnictwie w wydarzeniu  
**Metoda HTTP**: GET  
**Content-Type zapytania**: N/A
#### Parametry
| nazwa | opis | wymagane dane |
| ------ | ------------ | ------------------ |
| :eventid | Identyfikator wydarzenia | (int) |
#### Odpowiedź
```json
{
  "code": 200,
  "status": "OK"
}
```
<hr />




### Disenroll (/events/disenroll/:eventid)
Usuwa informację o uczestnictwie w wydarzeniu  
**Metoda HTTP**: GET  
**Content-Type zapytania**: N/A
#### Parametry
| nazwa | opis | wymagane dane |
| ------ | ------------ | ------------------ |
| :eventid | Identyfikator wydarzenia | (int) |
#### Odpowiedź
```json
{
  "code": 200,
  "status": "OK"
}
```
<hr />



### Enrolled (/events/enrolled/:eventid)
Zwraca potwierdzenie uczestnictwa w wydarzeniu  
**Metoda HTTP**: GET  
**Content-Type zapytania**: N/A
#### Parametry
| nazwa | opis | wymagane dane |
| ------ | ------------ | ------------------ |
| :eventid | Identyfikator wydarzenia | (int) |
#### Odpowiedź
```json
{
  "code": 200,
  "status": "OK",
  "enrolled": true
}
```
<hr />