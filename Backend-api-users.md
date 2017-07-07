# Backend API (/users/)
**Content-Type odpowiedzi**: *application/json* (całe API)

## Users

### Login (/users/login)
Logowanie użytkownika i ustawienie sesji    
**Metoda HTTP**: POST  
**Content-Type zapytania**: application/json  
**UWAGA!** Zapytanie CORS musi być odpowiednio zdefiniowane (odpowiednie nagłówki), tak aby wygenerowało *de facto* dwa zapytania (OPTIONS i POST).
#### Pola zapytania
| nazwa | opis | wymagane dane |
| --------- | ----------------- | ------------------------- |
| provider | nazwa agenta logowania | obsługiwane: "google" |
| userid | identyfikator użytkownika zwrócony po logowaniu lokalnym |  |
#### Odpowiedź
```json
{
    "code": 200,
    "status": "OK"
}
```
<hr />



### Logout (/users/logout)
Wylogowywanie użytkownika    
**Metoda HTTP**: GET  
**Content-Type zapytania**: N/D  
#### Odpowiedź
```json
{
    "code": 200,
    "status": "OK"
}
```
<hr />