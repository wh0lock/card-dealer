# card-dealer
A Python program that deals cards to the user as if they were playing a game against the computer.
```
Start with the provided starter code. For the sake of documentation, I will write 
pseudocode for the starter code provided.  
Create constant variable “NUMCARDS” to represent the number of cards in the deck. Set 
“NUMCARDS” to 52.  
Create tuple “RANKNAME” to represent the various ranks in a deck of cards. Set 
“RANKNAME” tuple (treated as a constant) as (“Ace”, “Two”, “Three”, “Four”, “Five”, “Six”, 
“Seven”, “Eight”, “Nine”, “Ten”, “Jack”, “Queen”, “King”). 
Create tuple “SUITNAME” to represent the various suits in a deck of cards. Set “SUITNAME” 
tuple (treated as a constant) as (“clubs”, “hearts”, “spades”, “diamonds”). 
Create tuple “HANDS” to represent the various hands in the card game. Set “HANDS” tuple 
(treated as a constant) as (“deck”, “player”, “computer”). 
Create constant variable “DECK” and set “DECK” to 0.  
Create constant variable “PLAYER” and set “PLAYER” to 1. 
Create constant variable “COMPUTER” and set “COMPUTER” to 2.  
*Note: previous 3 constant variables values align with their location in the “HANDS” tuple. 
create function "main":
    create variable “cardDB”; initialize 
    for i in range(5) *iterating 5 times*: 
        function “assignCard()” with parameters “cardDB” and “PLAYER” 
        function “assignCard()” with parameters "cardDB” and “COMPUTER” 
    function “showDB()” with parameter “cardDB” (shows card database – not ideal for a real game) 
    function “showHand()” with parameters “cardDB” and “PLAYER” 
    function “showHand()” with parameters "cardDB” and “COMPUTER” 
create function "initCards":
    cardDB = [] empty list 
    assign 52 entries of 0 
    return cardDB
create function "assignCard":
    - parameters: cardDB, hand
    random number between 0-51 
    assign parameter “hand” based on random number 
    figure out – how to ensure the same number isn’t picked twice 
        added while loop to filter out duplicates
create function "showDB":
    - parameters: cardDB 
    steps through the card database: 
        prints card number, name (getCardName()), and location
create function "showHand":
    - parameters: cardDB, hand
    steps through the card database:
        if card in hand, print card name
create function "getCardName":
    - parameters: cardNum
    integer divide cardNum by 13 -> suit 
    modulus of cardNum and 13 -> rank 
    use SUITNAME and RANKNAME tuples to get string name 
    return card name
```