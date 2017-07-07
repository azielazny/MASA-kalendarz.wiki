**DOKUMENTACJA**

Przed integracją API logowania nalezy najpiers stworzyć projekt i skonfigurować Console API Google .
I. Przejdź do API Console https://console.developers.google.com/projectselector/apis/library.
II.Stwórz tam projekt.
III. Na pasku bocznym wybierz Dane logowania a następnie ekranem zgody OAuth. Wybierz/Wpisz adres email oraz podaj nazwę produktu i nacisńij zapisz.

![](https://lh5.googleusercontent.com/FP2Anz0YBgu342I9PJsrlrfyhDfVEYqqhLQC59Vmk_DBXeFnWWuF-msePCVMUX-mJabuiiM71zmJaBk=w1920-h925-rw)
IV.Następnie przejź do zakładki Dane logowania, naciśnij utwórz dane logowania i wciśnij ID klienta OAuth.

![api2](/uploads/eaf1eeeef96c74c732f203b53451a96b/api2.png)
 
V. Potem otworzy się okienko z wyborem typu aplikacji należy wcisnąć "Aplikacja Internetowa"  i otworzy się 

 ![api3](/uploads/daa0863e54b79a0713f3ecb7d9938477/api3.png)
Należy zarejestrować pochodzenia z którego ma dostęp apliakcja API Google.
a) W miejscu Autoryzowane źródła Java Script należy wprowadzić pochodzenie aplikacji
nazwe domeny/numer localhost.
VI. Gdy powstanie klient OAuth należy skopiować identyfikator klienta w kodzie należy w meta name w miejscu content wpisać ID clienta.
![BIBILO2](/uploads/d597aa89ee2ee79413ddc733fb09fad4/BIBILO2.png)

VII. W scripcie należy załadować bibliotekę 
![BIBLIO](/uploads/38121e791082bddeb13e221b978ebbfe/BIBLIO.png)
VIII.Dodać przycisk zaloguj się oraz dodać do scriptu funkcję która będzie pobierać dane o użytkowniku z konta google.
![script_funckja_api](/uploads/948b622d2ab936ca1f9b2e9a90060faf/script_funckja_api.jpg)
IX. Po zalogowaniu się przez konto google pokażą się dane użytkownika.
![informację_google](/uploads/b15790c9a9cafd1c394a1fca57309fd8/informację_google.png)



