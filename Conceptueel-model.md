# Entiteiten en Relaties

Dit conceptuele model geeft een duidelijk overzicht van hoe de verschillende onderdelen van de webapp met elkaar in verband staan. Gebruikers schrijven reviews en markeren boeken als favoriet, boeken worden beoordeeld en zijn onderwerp van quizzen, en quizzen kunnen (optioneel) gekoppeld worden aan gebruikers om scores bij te houden. Hierdoor ontstaat een samenhangend systeem waarin elke entiteit een specifieke rol vervult.


**User (Gebruiker)**

    Beschrijving: Een geregistreerde gebruiker van de webapp.
    Relaties:
        Met Review:
            Cardinaliteit: Een User schrijft 1 of meerdere Reviews (1..*).
            Uitleg: Dit betekent dat elke gebruiker ten minste één beoordeling kan schrijven, maar ook meerdere beoordelingen kan schrijven voor verschillende boeken.
        Met Favorite:
            Indirect via Favorietenlijst: De gebruiker markeert boeken als favoriet. De relatie wordt vastgelegd in de Favorite-entiteit.

**Book (Boek)**

    Beschrijving: Een boek met attributen zoals titel, auteur, genre, beschrijving, enz.
    Relaties:
        Met Review:
            Cardinaliteit: Een Book kan meerdere Reviews hebben.
            Uitleg: Meerdere gebruikers kunnen recensies schrijven voor hetzelfde boek.
        Met Favorite:
            Cardinaliteit: Een Book kan in meerdere Favorite-lijsten voorkomen (1..*).
            Uitleg: Dit betekent dat veel gebruikers hetzelfde boek als favoriet kunnen markeren.
        Met Quiz:
            Cardinaliteit: Een Book heeft 1 of meerdere gekoppelde Quizzen (1..*).
            Uitleg: Er kunnen quizzen zijn die vragen bevatten over een specifiek boek.

**Review (Beoordeling)**

    Beschrijving: Een beoordeling van een boek door een gebruiker, met onder meer een score, tekst en datum.
    Relaties:
        Met User:
            Cardinaliteit: Elke Review is geschreven door precies één User.
            Uitleg: Elke beoordeling heeft een auteur.
        Met Book:
            Cardinaliteit: Elke Review hoort bij precies één Book.
            Uitleg: De beoordeling betreft altijd één specifiek boek.

**Favorite (Favoriet)**

    Beschrijving: Houdt bij welke boeken een gebruiker als favoriet heeft gemarkeerd. Dit kan als een lijst of tabel worden opgeslagen.
    Relaties:
        Met User en Book:
            Cardinaliteit: Een Favorite-item koppelt een User aan één of meerdere Books.
            Uitleg: Gebruikers kunnen meerdere boeken markeren als favoriet, en een boek kan door meerdere gebruikers als favoriet worden gemarkeerd.

**Quiz**

    Beschrijving: Bevat quizvragen over boeken, auteurs, genres, enz. Optioneel kan de quiz gekoppeld worden aan een gebruiker om scores op te slaan.
    Relaties:
        Met Book:
            Cardinaliteit: Elke Quiz is gekoppeld aan precies één Book (of groep boeken als thema) en een Book kan meerdere quizzen hebben (1..*).
            Uitleg: Quizzen zijn gericht op specifieke boeken of onderwerpen binnen de boekenwereld.
        Optioneel met User:
            Uitleg: Indien de quizresultaten worden opgeslagen, kan een User gekoppeld worden aan de Quiz om scores of voortgang bij te houden.

![activitydiagram](https://github.com/user-attachments/assets/245da103-f5a1-4f16-99be-1ea32d264421)
![activitydiagram2](https://github.com/user-attachments/assets/e7908c13-7ea5-4215-875e-786a262fc18a)

![usecasediagram](https://github.com/user-attachments/assets/d2eb9137-bf2e-4718-a872-0677d88278f5)

![afbeelding](https://github.com/user-attachments/assets/328b0442-49e3-4311-bd6a-6393927dcb65)
![afbeelding](https://github.com/user-attachments/assets/365a21d0-f9b5-4bbb-9885-2a930963e894)

```mermaid
classDiagram
    class User { 
  - id: Long
  - username: String
  - email: String
  - password: String
  --
  + reviews: List<Review>
  + favorites: List<Favorite>
    }
    class Book { 
 - id: Long
  - title: String
  - author: String
  - genre: String
  - description: String
  - coverImage: String
  - publicationYear: int
  - format: String
  --
  + reviews: List<Review>
  + favorites: List<Favorite>
  + quizzes: List<Quiz>
  + bookTags: List<BookTag>
    }
    class Review {    
- id: Long
  - score: int
  - text: String
  - date: LocalDate
  --
  + user: User
  + book: Book
    }
    class Favorite {      
  - id: Long
  --
  + user: User
  + book: Book
    }
    class Publisher {   
  - id: Long
  - name: String
  - address: String
  --
  + books: List<Book>   
    }
    class Quiz {    
  - id: Long
  - title: String
  --
  + book: Book
  + questions: List<QuizQuestion>
    }
    class QuizQuestion {  
  - id: Long
  - question: String
  - correctAnswer: String
  - options: String
  --
  + quiz: Quiz
    }
    class Tag {      
  - id: Long
  - name: String
  --
  + bookTags: List<BookTag>
    }
    class BookTag {
  - id: Long
  - addedDate: LocalDate
  --
  + book: Book
  + tag: Tag
    }

    %% Relaties
    User "1" --> "0..*" Review : schrijft
    Book "1" --> "0..*" Review : wordt beoordeeld door
    User "1" --> "0..*" Favorite : markeert
    Book "1" --> "0..*" Favorite : wordt gemarkeerd in
    Publisher "1" --> "0..*" Book : publiceert
    Book "1" --> "0..*" Quiz : heeft
    Quiz "1" --> "0..*" QuizQuestion : bevat
    Book "1" --> "0..*" BookTag : is gecategoriseerd via
    Tag "1" --> "0..*" BookTag : wordt toegewezen aan
    BookTag --> Book : koppelt
    BookTag --> Tag : koppelt
