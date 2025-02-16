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

```mermaid
classDiagram
    class User {
        userId int
        username string
        email string
        createdAt datetime
    }
    class Review {
        reviewId int
        rating int
        comment string
        createdAt datetime
    }
    class Book {
        bookId int
        title string
        author string
        isbn string
        genre string
    }
    class Favorite {
        favoriteId int
        addedAt datetime
    }
    class Quiz {
        quizId int
        title string
        description string
    }

    User "1..*" -- "1..*" Review : writes
    Book "1..*" -- "1..*" Review : receives

    User "1..*" -- "1..*" Favorite : adds to
    Book "1..*" -- "1..*" Favorite : is favorited

    Book "1..*" -- "1..*" Quiz : has

