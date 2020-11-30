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

## Pytania
### Typy pytań:
* Skala (odpowiedź na pytanie przez zaznaczenie wartości na skali, skala może zaczynać się od 0 lub 1)
* Wielokrotny wybór (wybór jednej lub wielu odpowiedzi w pytaniu) / Jednokrotny wybór (wybór jednej odpowiedzi w pytaniu)
* Ocena (odpowiedź na pytanie przez zaznaczenie odpowiedniej liczby gwiazdek)
* Suwak (odpowiedź na pytanie przez przesunięcie na odpowiednią wartość)

![Typy odpowiedzi](https://github.com/Maaateusz/Projekt_Zespolowy_2020/blob/main/Documentation/typy_odpowiedzi.png)

## Diagram encji
![Diagram Encji](https://github.com/Maaateusz/Projekt_Zespolowy_2020/blob/main/Documentation/Diagram%20Encji.png)

## Joined Strategy / Table per subclass
* Java
```java
@Entity
@Inheritance(strategy=InheritanceType.JOINED)
@DiscriminatorColumn(name="Discriminator", discriminatorType=DiscriminatorType.STRING)
public abstract class Pytanie {
    @Id
    private Long id;     
    private String name;   
    ...
}
 
@Entity
@DiscriminatorValue("Ocena")
public class Ocena extends Pytanie {
      private int min;
      private int max;
      private ENUM typ;
      ...
}

@Entity
@DiscriminatorValue("Skala")
public class Skalaextends Pytanie {
      private int min;
      private int max;
      private String left;
      private String right;
      ...
}
```

* PostgreSQL
```PLpgSQL
CREATE TABLE Pytanie(
    id INTEGER,
    tresc VARCHAR,
    primary key id
);

CREATE TABLE Ocena(
    min INTEGER,
    max INTEGER,
    typ ENUM
) INHERITS (Pytanie);

CREATE TABLE Skala(
    left VARCHAR,
    right VARCHAR
) INHERITS (Pytanie);
```
## Diagram przypadków użycia
![Diagram przypadków użycia](https://github.com/Maaateusz/Projekt_Zespolowy_2020/blob/main/Documentation/diagramprzypadkowuzycia.png)

## Diagramy aktywności
### Tworzenie ankiety
![Diagram tworzenia ankiety](https://github.com/Maaateusz/Projekt_Zespolowy_2020/blob/main/Documentation/diagramaktywnosci_tworzenieankiet.png)

### Oddawanie głosu
![Diagram oddawania głosu](https://github.com/Maaateusz/Projekt_Zespolowy_2020/blob/main/Documentation/diagramaktywnosci_oddawanieglosu.png)

### Pobieranie wyników w formie PDF
![Diagram pobierania wyników](https://github.com/Maaateusz/Projekt_Zespolowy_2020/blob/main/Documentation/diagramaktywnosci_pobraniewynikow.png)
