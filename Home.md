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

## Wymagania niefunkcjonalne:
* działanie na najpopularniejszych przeglądarkach tj. Chrome, Edge, Firefox
* dostępność dla użytkownika 24 godziny przez 7 dni w tygodniu
* maksymalna liczba użytkowników korzystających jednocześnie ze strony: 200
* szybkość reakcji aplikacji na zapytania: ankiety tworzone są automatycznie i umieszczane na stronie
* wyniki ankiet przekazywane w formie PDF
* REST API
* repozytorium na GitHub
* hosting w chmurze Heroku
* użytkownik zapamiętywany po połączeniu odcisku palca przeglądarki/IP

## Technologie
* Backend: Java, JDK 11, Spring Boot 2.3, Maven 3.6
* Frontend: Vue.js 2.6
* Database: PostgreSQL