Welcome to the game-utilities-app wiki!

# Description
This website is a composition of several helpful game utilities for game lovers everywhere.  Many times friends want to get together and enjoy a variety of games, but often they lack needed materials, like dice, or a scoreboard, or even a tournament bracket system.  As well, they want simply want a place to find interesting game ideas to try out, and then share their own ideas with the world.  This website has the answers to that.


Basic functionality is present in each part of the website:
### Ideas
Any visitor to the site can submit an idea, which consists of a title and a description.  All visitors can see these posts to find great game ideas.  These ideas can be deleted as well by a user.

Adding an idea:
![Adding an idea](https://github.com/jordanchip/game-utilities-app/blob/master/wiki_photos/addingidea.PNG)

Posting an idea:
![Posting an idea](https://github.com/jordanchip/game-utilities-app/blob/master/wiki_photos/ideaposted.PNG)

### Dice
Several different kinds of dice are present here to be used as needed, including a 4, 6, 8, 10, 12, 16, and 20 sided dice.  Up to 5 dice may be rolled at once.  The results are shown on screen, below the dice.

Thrown Die:
![Thrown Die](https://github.com/jordanchip/game-utilities-app/blob/master/wiki_photos/dice.PNG)

### Scoreboard
Here users can keep track of numeric scores, and add players as needed, or reset the entire scoreboard.  Typing a number into the field and pressing update will change that user's score.  Currently, there is no delete player button, so reset needs to be used to start the scoreboard over.

Example Scoreboard:
![Example Scoreboard](https://github.com/jordanchip/game-utilities-app/blob/master/wiki_photos/scoreboard.PNG)

### Tournament
Here users create their own bracket system to make a tournament.  The bracket will update dynamically depending on what scores players receive.  Winners will advance onto the next bracket, and 1st, 2nd, 3rd will be awarded once the tournament is over.  A valid user that has logged in can save their tournament to bring up later.

Example Tournament Bracket:
![Tournament Bracket](https://github.com/jordanchip/game-utilities-app/blob/master/wiki_photos/tournament.PNG)


The '+' icon doubles the amount of players in the tournament.

The '-' icon divides the number of players by 2.

The 'de/se' icon changes the tournament from double elimination brackets to single elimination brackets.

Tournaments can be saved if the user logs in.  The last used tournament will be brought up when the user visits the page again.

### Login
Users can login to enable additional functionality (mainly saving data).

Successful login:
![Successful login](https://github.com/jordanchip/game-utilities-app/blob/master/wiki_photos/login.PNG)

### Register
Allows the user to create themselves as a user.  Duplicate usernames will be rejected.

Successful register:
![Successful Register](https://github.com/jordanchip/game-utilities-app/blob/master/wiki_photos/register.PNG)

### Logout
Logs a user out if they already are signed in.  Displays an error message if no user is currently signed in.

Successful logout:
![Successful Logout](https://github.com/jordanchip/game-utilities-app/blob/master/wiki_photos/logout.PNG)



# Database Schema

### Users
    name: String,
    username: {type: String, index: true, unique: true},
    password_hash: String,

It stores the user information and it contains name of the user, username and password_hash.


### Ideas
    title: String,
    text: String,
    index: String,

It stores data for the 'Ideas posts'. It stores basic information for the posts and it contains the title, text(content of the idea), and index.

### Scoreboard
    playerName: {type: String, unique: true},
    score: {type: String}

It simply stores the name of the players and score in the scoreboard.


### Tournaments
    user: {type: ObjectId, ref: 'users'},
    title: String,
    data: Mixed

It stores the tournament information. User for the which user saved the tournament information and the title for the tournament title. And data has the information that is needed for the tournament bracket.

# Future Work


The roadmap for the future development would be like 
1. Better User Interface for the user register/login. 
2. More functions in tournament/scoreboard and they can work together. Results from tournaments be saved in the scoreboard.
3. More functions for the users in Idea menu.

Given more time, here are several functions/changes we would like to expand upon:

* we would like to clean up many visual elements of the page, including a more interactive login/logout screen, removing the need for popups.
* Ability to save multiple different tournaments for a single user
* Interactivity between the tournament page and the scoreboard page
* Better design for homepage
* Persistent indication for who is logged in
* Ability to vote for the best idea (possibly a like system)
* Limits to how many people you can add to a tournament (max 128)
* "Created by" subbar at the bottom of the page
* Search bar to lookup specific ideas
* More ability to style ideas