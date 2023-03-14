# CARD GAME APP

By Alex Hiller

## Intro

This is an app with which one can play card games against other people and compete to be the ultimate card champion! Ideally. Right now I'm still working on getting the simplest card game I can think of, War, to a state where it's playable. 


## Index

- [API DOCUMENTATION](https://github.com/Dudemaster47/Card-Game-Capstone/wiki/API-ROUTES)
- [DATABASE SCHEMA](https://github.com/Dudemaster47/Card-Game-Capstone/wiki/Database-Schema)
- [FRONTEND ROUTES](https://github.com/Dudemaster47/Card-Game-Capstone/wiki/Front-End-Routes)
- [USER STORIES](https://github.com/Dudemaster47/Card-Game-Capstone/wiki/User-Stories)
- [MVP LIST](https://github.com/Dudemaster47/Card-Game-Capstone/wiki/MVP-LIST)
- [OH GOD IT'S RECURSING](https://github.com/Dudemaster47/Card-Game-Capstone/wiki/README)

## Technologies Used

- Javascript
- React/Redux
- Python
- CSS
- Flask/SQLAlchemy

## Overview

A full stack application with heavy front end focus in developing card games for users to play against each other.

The currently functional CRUDS are extremely simple: the ability to add a game to the database (it'll be playable soon i promise) and the ability to create custom decks for use in the game. Custom decks being decks with art on the backs of cards that you upload yourself. The cards aren't customizable. For good reason.

The next set of CRUDs require a fully functional game as well as multiplayer to implement: leaderboards that compare users against each other and a messaging system so users can trash talk each other while playing. 

![image](https://user-images.githubusercontent.com/97640520/218576811-eb2c59ec-0e3e-4443-96d7-61fb7135b8de.png)
(This is the home page)

The home page is variable, having different renders for when a user is logged out, logged in but has no game rooms created, and logged in with a game room. Thus far all you can do is create an inaccessible game room as well as modify the settings and delete a game room, but eventually it will be the primary hub through which games are searched for, created, joined, etc. 

![image](https://user-images.githubusercontent.com/97640520/218577241-8a3b558e-83ea-4038-8524-a2fd1add1912.png)
(This is the profile page)

The profile page is where the stuff that you show off to other players is managed. You can see your winning and losing statistics as well as manage which deck is to be used in game.

![image](https://user-images.githubusercontent.com/97640520/224870502-821a3265-8f93-479f-a011-37b3a598dd52.png)

The game page is where you play CARD GAMES. Right now, it only plays War. Single player. Eventually, it will likely play OTHER card games. But that takes time and a lot of effort. 

Also, there's a help page. It's pretty self explanatory and doesn't actually do anything particularly impressive. It just provides helpful instructions.


## Sample Code

![image](https://user-images.githubusercontent.com/97640520/224870966-9317236e-764f-48d1-a9c1-eb310ead26c4.png)
BEHOLD: SPAGHETTI

this is but one of the 20 or so intertwined helper functions working behind the scenes to play the game of war. It is _surprisingly complex_ despite being an incredibly simple game. If you look to the right, you'll notice that there are around 500 lines of spaghetti code making this thing work. Seriously.

Debugging it was a nightmare.
  
## My journey

Listen, I wanna impress by going above and beyond but got a tad bogged down during the first two months of work. Now that I have a functional game, I foresee the third month going much smoother and rocketing ahead to something truly cool. Or at least, kind of impressive to have built from scratch.

## Future updates (in order)

- Implement animations
- Implement Multiplayer functionality
- Implement Leaderboards
- Implement P2P chat ingame
- Implement Better Card Games- Gin Rummy and Blackjack are on the table. It's unlikely that Gin Rummy will have a 1P mode, but Blackjack can.
- Yassify the website. It's pretty barebones, tbh. Needs more clip art and animated gifs.