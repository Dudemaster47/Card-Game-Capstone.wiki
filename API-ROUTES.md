# USER
* GET ALL USERS ("/api/users/")
* GET A USER BY ID ("/api/users/:userId")
* CREATE A USER PROFILE ("/api/users/")
* UPDATE A USER PROFILE ("/api/users/:userId")
* DELETE A USER PROFILE ("/api/users/:userId")

# GAME
* GET ALL GAMES ("/api/games")
* GET A GAME BY ID ("/api/games/:gameId")
* POST A GAME ("/api/games")
* UPDATE A GAME ("/api/games/:gameId")
* DELETE A GAME ("/api/games/:gameId")

# DECK
* GET DEFAULT DECK ("/api/decks")
* GET ALL CUSTOM DECKS BELONGING TO A PLAYER ("/api/users/:userId/decks")
* GET A CUSTOM DECK BY ID  ("/api/decks/:deckId")
* POST A CUSTOM DECK ("/api/decks")
* UPDATE A CUSTOM DECK ("/api/decks/:deckId")
* DELETE A CUSTOM DECK ("/api/decks/:deckId")
* _THERE IS NO POST ROUTE FOR THE DEFAULT DECK ON PURPOSE._
* _THERE IS NO PUT/PATCH ROUTE FOR THE DEFAULT DECK ON PURPOSE._
* _THERE IS NO DELETE ROUTE FOR THE DEFAULT DECK ON PURPOSE._
* _IT IS IMMUTABLE._

# CARD
* GET ALL CARDS ("/api/cards")
* GET ONE CARD ("/api/cards/:cardId")
* _THERE IS NO POST ROUTE FOR CARDS ON PURPOSE._
* _THERE IS NO PUT/PATCH ROUTE FOR CARDS ON PURPOSE._
* _THERE IS NO DELETE ROUTE FOR THE DEFAULT DECK ON PURPOSE._
* _THEY ARE IMMUTABLE._
