**DOKUMENTACJA**

Przed integracją API logowania nalezy najpiers stworzyć projekt i skonfigurować Console API Google .
I. Przejdź do API Console https://console.developers.google.com/projectselector/apis/library.
II.Stwórz tam projekt.
III. Na pasku bocznym wybierz Dane logowania a następnie ekranem zgody OAuth. Wybierz/Wpisz adres email oraz podaj nazwę produktu i nacisńij zapisz.

![](https://lh5.googleusercontent.com/FP2Anz0YBgu342I9PJsrlrfyhDfVEYqqhLQC59Vmk_DBXeFnWWuF-msePCVMUX-mJabuiiM71zmJaBk=w1920-h925-rw)
IV.Następnie przejź do zakładki Dane logowania, naciśnij utwórz dane logowania i wciśnij ID klienta OAuth.

![api2](https://lh5.googleusercontent.com/FP2Anz0YBgu342I9PJsrlrfyhDfVEYqqhLQC59Vmk_DBXeFnWWuF-msePCVMUX-mJabuiiM71zmJaBk=w1920-h925-rw)
 
V. Potem otworzy się okienko z wyborem typu aplikacji należy wcisnąć "Aplikacja Internetowa"  i otworzy się 

 ![api3](https://lh5.googleusercontent.com/Bj4z3knAODDw-kmks7sEjXimr2d89G02x9T1iEVJLkqpyk0-G2dXY-uj2_DCshhoPqq_IpYhKPK6XqM=w1920-h974-rw)
Należy zarejestrować pochodzenia z którego ma dostęp apliakcja API Google.
a) W miejscu Autoryzowane źródła Java Script należy wprowadzić pochodzenie aplikacji
nazwe domeny/numer localhost.
VI. Gdy powstanie klient OAuth należy skopiować identyfikator klienta w kodzie należy w meta name w miejscu content wpisać ID clienta.
![BIBILO2](https://lh6.googleusercontent.com/KEntunFjc9wpe1zuqE8VRNReTAI7svOOZVmIQ5S1xBfizpcblFC4eOoZsDeaTNmqIm_Zif6lVAXdZTE=w1920-h925-rw)

VII. W scripcie należy załadować bibliotekę 
![BIBLIO](https://lh6.googleusercontent.com/Y41G_yKp2OSw-SiUw_nP6jnAM-Z86jqrgmgTtSWXPiGiV-AInpvoxZNrCmOmEWevEAUK61hGHwHKpVI=w1920-h925-rw)
VIII.Dodać przycisk zaloguj się oraz dodać do scriptu funkcję która będzie pobierać dane o użytkowniku z konta google.
![script_funckja_api](https://lh4.googleusercontent.com/xJ0eNI_Lusw16Nj9mDwGm7bZ5O9rAIbyLld8WFWpYkNSojNFzRHR7ZBMpU_ZQmadt0dqDCCINoo72sQ=w1920-h974-rw)
IX. Po zalogowaniu się przez konto google pokażą się dane użytkownika.
![informację_google](https://lh3.googleusercontent.com/_CRu2_JaDdDu86AwboylgUHTjbjLlqXjOm3UP2Uyqot-ab0CkNSO3KilOYMDC70pjL5nIGO2v7kNMRY=w1920-h974-rw)



