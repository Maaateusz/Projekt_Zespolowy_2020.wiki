# Welcome to the Projekt_Zespolowy_2020 wiki!

## Wymagania funkcjonalne:
* możliwość tworzenia ankiet 
* jeden użytkownik może stworzyć maksymalnie 3 ankiety dziennie
* ustalanie daty zakończenia ankiety (z ograniczeniem do 28 dni)
* brak możliwości modyfikacji już stworzonych ankiet
* głosowanie w ankietach: anonimowe odpowiedzi na pytania, bez zapisu informacji kto jak odpowiadał
* przedstawianie wyników w postaci wykresów kołowych, słupkowych itp.
* przeglądanie najnowszych ankiet (na specjalnej podstronie)
* przeglądanie wyników trwającej ankiety (analiza na bieżąco)
* przeglądanie wyników zakończonej ankiety
* przechowywanie ankiet zarchiwizowanych (zakończonych) do miesiąca po ich zakończeniu
* po miesiącu od zakończenia ankiety wszystkie dane z nią powiązane zostaną usunięte 
* możliwość pobrania wyników zakończonej ankiety do momentu jej usunięcia z bazy danych
* wersja strony zarówno w języku polskim jak i angielskim
* możliwość wygenerowania wyników ankiety w pliku PDF

## Wymagania niefunkcjonalne:
* działanie na najpopularniejszych przeglądarkach tj. Chrome, Edge, FireFox
* dostępność dla użytkownika 24 godziny przez 7 dni w tygodniu
* maksymalnie 200 użytkowników korzystających jednocześnie ze strony
* szybkość reakcji aplikacji na zapytania: ankiety tworzone są automatycznie i umieszczane na stronie
* REST API
* repozytorium na GitHub
* hosting w chmurze Heroku
* użytkownik zapamiętywany (identyfikowany) po połączeniu odcisku palca przeglądarki i IP

## Technologie
* Backend: Java, JDK 11, Spring Boot 2.3, Maven 3.6
* Frontend: Vue.js 2.6
* Database: PostgreSQL