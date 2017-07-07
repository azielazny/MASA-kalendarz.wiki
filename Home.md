# UWAGA! Informacje poniżej zmieniały się wraz z poznawaniem nowych technologii

# Kalendarz 
Organizer do planowania dnia, udostępniania wydarzeń i zapraszania do nich innych użytkowników.
Celem jest optymalizacja wykorzystania dnia, m-ca i roku.

PLAN: Każdy użytkownik ma własny kalendarz, jednocześnie istnieje możliwość importowania zdarzeń z zewnętrznych serwerów, zapraszanie użytkowników i udostępnianie publicznie wydarzeń.

## API
* logowanie z użyciem zewnętrznych kont
* pogoda (przy ustalonym czasie wydarzenia i miejscu)
* mapa (przy ustalonej lokalizacji)

## Technologie
* Angular 2
* GruntJS
* Sass
* bootstrap

* JSUnit
* CI/CD

## Konfiguracja windowsa
Aby wszystko działało jak należy najlepiej najpierw zainstalować ruby, sass i npm/node.js.

Npm zainstalujesz na podstawie instrukcji ze strony https://nodejs.org/en/download/ 
Potem w konsoli możesz sprawdzić wersję wpisując **npm -v**.

Grunt będzie nam automatyzował zadania więc najlepiej zainstalować go globalnie: **npm install -g grunt-cli**. W przeciwnym wypadku będzie dostępna tylko wersja lokalna grunta za pomocą komendy **npm grunt-build**. 

Zadania gruntowe automatyzujące pracę wymagają Ruby i Sass. 
Kolejny krok to instalacja Ruby:
https://www.ruby-lang.org/en/downloads/ 
W windowsie trzeba zmienić zmienne środowiskowe (Panel sterowania | System ->Właściwości | Zmienne środowiska) 
dodając w ścieżce PATH dla systemu lub użytkownika ścieżkę do Ruby **C:\Ruby23-x64\bin** 
Test w konsoli **ruby -v** 

Na koniec instalujemy wszystkie pliki z package.json komendą **npm install** w konsoli w katalogu projektu.
Jeśli po instalacji nie działa polecenie **grunt build** to doinstaluj sass:
**gem install sass**


## Konfiguracja środowiska i komendy

Struktura katalogów:

Źródła (aby nie mieszać z kodem aplikacji):

**Struktura nieangularowa, czyli pliki poboczne, jakby były potrzebne**
**assets: images** (pocięta grafika w jpg,gif,png), **layout** (szablony PSD z wizualizacją kalendarza), **scss** (pliki sass), **templates** (pliki html, które będą przekopiowywane do aplikacji)

**Struktura angularowa - Aplikacja angularowa:**
**src: app** (katalogi angulara)
**assets: images** (pocięta grafika w jpg,gif,png),

**branche**

* **master** wersja finalna
* **develop** na tym pracujemy i tu mergujemy
* **inne** to branche robocze

**Uruchomienie projektu:**
* Sklonowanie repo, przełączenia się na branch do odpalenia, np. develop
* komenda **npm start** do odpalenia serwera angulara
* komenda **grunt build lub npm grunt-build(lokalna instalacja)** do zbudowania projektu
* komenda **grunt watch** włączy nasłuchiwanie zmian w katalogach źródłowych i na bieżąco będzie kopiować i budować pliki 

Pozostałe komendy gruntowe już zdefiniowane:
```
grunt clean -czyszczenie katalogu public **nieaktualna dla angulara**
grunt css -uruchamia konwersję scss do css **nieaktualna dla angulara**
grunt copyfiles -kopiuje pliki ze źródeł do katalogu src **nieaktualna dla angulara**
grunt images -minimalizuje wielkości plików graficznych w src/images
grunt build -wszystkie operacje po wyżej w jednym ciągu **nieaktualna dla angulara**
grunt htmlminify - minimalizuje wielkość plików HTML w katalogu src
grunt cssminify - minimalizuje wielkość plików CSS w katalogu src
grunt watch - nasłuchiwanie zmian w projekcie(wyłączenie CTRL+C, potem Y) **nieaktualna dla angulara**
```

## Serwer
Dostępny jest pod adresem https://masa.ousti.sh  
Wszystkie zapytania powinny być realizowane z wykorzystaniem AJAX. Serwer będzie zwracał dane w formacie JSON.

### Usługi na serwerze
* [wydarzenia](backend-api-events)
* [użytkownicy](backend-api-users)  
* [komentarze](backend-api-comments)  
* [kategorie](backend-api-categories)
(ta sekcja będzie rozwijana w miarę implementacji).

### Definition of Done
DoD dla zadań
* Pliki z kodem są umieszczone w repozytorium i zmergowane do develop 
* Dla zadań nie związanych z kodem zadanie gotowe to zadanie oznakowane etykietą code review z odpowiednim komentarzem i ewentualnym wpisem do wiki. Dopuszczalne są linki do zewnętrznych środowisk.
* Kod ma działać na następujących przeglądarkach: Chrome >49, Firefox >45
* Code Review zostało przeprowadzone przez co najmniej 1 osobę (nie będącą autorem kodu) z zespołu na zasadzie odpalenia kodu i sprawdzenia zawartości
* pokrycie testami jednostkowymi w wysokości 0% [w przyszłości do zmiany]
* Przy każdym merge jest komentarz stwierdzający brak błędów na slacku lub w projekcie
* kod został czytelnie sformatowany według domyślnego standardu Webstorma

DoD dla sprintu
* kod ma się odpalić na 3 komputerach bez błędów [z uwzględnieniem wymaganych przeglądarek]

DoD dla wydania publicznego-dla Mastera
* kod przedstawiony ownerowi i zatwierdzony przyrost do wydania
