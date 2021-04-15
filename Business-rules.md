# 2. Business Rules
To ensure clarity with the stakeholders, business rules were established. The
following rules explain every aspect and detail of the data that is stored in the
database. Starting with basic arrangements with the client concerning basic
functionalities and moving on to more detailed discussion about specific
elements.

## Arrangements with the client:
* system provides quick access to all the information about clients, artists, artworks
* in the gallery one or more different exhibitions can be held simultaneously
* each exhibition has a different topic
* many artists can exhibit their artworks in one exhibition
* some exhibitions are only appropriate for adults
* each artwork has its own, unique id number
* there are two types of tickets (adult and child) with different prices for each exhibition
* tickets have different ranges of access (full and partly) with different prices
* clients can buy as many artworks as they want during the visit in the gallery
* there is a list of all sold artworks, containing the date they were sold (day, week, month, year)
* there is information about clients’ entering and leaving time, in case of some thefts
* artworks’ descriptions should be in many languages

## Artwork
* gallery must have at least one exhibition
* an artist ID, name, birthplace, date of birth, and date of death (which is null for living artists) is recorded for each artist
* birth date can’t exceed the day of death of the artist
* one artist can be assigned to many artworks, (but one artwork can have only one author)
* each artwork has a unique ID
* each work of art is described by an item code, title, artist, artstyle, year of creation, price and a short description of its content
* artworks are categorized by their art styles
* a work of art is developed by an artist, but the artist for some works might be unknown
* when the artist is unknown the value of its corresponding field is NULL
* when the artstyle is unknown the value of its corresponding field is NULL
* when the year of creation is unknown the value of corresponding field is NULL

## ArtStyle
* each art style has a unique id
* each art style is identified by a name and has a start date describing time in which it was created
* each art style has a description explaining basic characteristics of the style

## Exhibition
* an exhibition is presenting one or more artworks
* each exhibition has a unique id
* some exhibitions have an age restriction, as some artworks aren’t suitable for young viewers
* each exhibition has start and end date
* end date can’t exceed the day of the beginning of the exhibition
* date should be filled according to pattern day/month/year

## Person
* each person has a unique id
* information of all stakeholders of the gallery, such as name, surname, being of legal age and city should be stored
* person can be a visitor or/and a buyer
* when a person is under age this fact should be noted
* person that is underage cannot become a buyer

## Visitor
* each visitor has a unique id
* each customer can visit the gallery by purchasing a ticket
* for visitors the time of entrance should be stored
* for each visit in the gallery a person must obtain a new ticket and new time of entrance
* time of entrance should represent the day and time visitors buys ticket and enter the gallery exhibition each ticket has a unique id

## Ticket
* each ticket has a range of access - information about witch exhibitions
* could be viewed by owner of this ticket, price and type (normal, discount)
* range of access corresponds to an exhibition id to which the ticket allows
* entrance, or a general range, allowing entrance everywhere
* ticket has a type that defines whether the price is lowered by a predefined percent
* price describes how much visitor must pay for a ticket

## Buyer
* each buyer has an unique id
* buyer can purchase an artwork by placing an order
* placing an order is a necessary step to buy an artwork
* one buyer can place many orders
* buyer must provide additional information about themselves such as address (home number, street, zip code) and phone number

## Order
* each order has a unique id
* one order can contain many artworks
* each order has its own unique ID, date of order, type of payment and information about which painting is being ordered
* payment is a sum of costs of all artworks and optional fees that are to be paid by the buyer
* date of order should follow a pattern DD-MM-YYYY and shouldn’t exceed the date of the artwork creation