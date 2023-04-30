## Usage 

![menu](https://user-images.githubusercontent.com/94681624/235331980-5680c9e9-e16d-489e-be28-9f3ac25d41ca.png)

Once you have the app up and running within IntelliJ, you can now begin using the menu-driven interface to perform various tasks. 


### Adding a Player 
To add a player select 1, then you will fill in information such as playerName, playerDOB, playerRating (scale of 1-10 based on skill) and finally is the player is pro or not.

### Listing Players
 List all Players - Lists every player

### Update Player
To update an existing player select 3, you will be listed all the players that are in the Array List and will be asked to enter the index of the player you wish to update, upon entering the index you will be asked to re-enter the name,DOB,rating and if the player is pro again.

### Delete Player
To delete a player, select 4, you will be listed all of the players and will be asked to enter the index of the player you wish to delete. When you enter the index and select enter you will be notified that the player is deleted, and the player will now get removed from the Array List.

### Turn Pro
A function that prints a list of players and prompts the user to select a player by entering their ID. If the player exists, it calls the turnPro() method of the playerAPI object to mark the player as a pro player.

## Match Menu

### Add match to player
A function that prints a list of players and prompts the user to select a player by entering their ID. If the player exists, it prompts the user to enter details about a new match for the player. It then calls the addMatch() method of the playerAPI object to add the new match to the player's list of matches.

### Update match contents
A function that prints a list of players and prompts the user to select a player by entering their ID. If the player exists, it prints the list of matches for the player and prompts the user to select a match by entering its ID.

### Delete match from player
A function that prints a list of players and prompts the user to select a player by entering their ID. If the player exists, it prints the list of matches for the player and prompts the user to select a match to delete by entering its ID.

### Mark match as won
A function that prints a list of players and prompts the user to select a player by entering their ID. If the player exists, it prints the list of matches for the player and prompts the user to select a match to select to win by entering its ID.

## Report Menu for Players

### Search for players by name
Prompts user to input name and then searches all players for that name.

### Search by date of birth
Prompts user to enter date of birth and gets all players born after that date.

### List above X rating 
Prompts user to enter a rating from 1-10. It will then get all players who are equal or above that rating and display them.

### List from best to worst
When selecting this option prompts user two options 1) Best-Worst 2) Worst-Best . These options will list players based on their ratings.

## Report Menu for matches

### Search for all matches
Prompts users for minutes played and then displays the players and the matches with that time played.

### List lost matches
List all the matches that are marked as lost. Displays the player first then the matches after it.

### List players with good game time
For this function it takes any player who has played more than 60 minutes in a match and lists them out with their normal info and other matches.

### Suggest players to turn pro
Takes any player that has a high rating, good play time and has won a match and lists them to the user to show them they should go pro.

### Count number of pros and amateurs
Displays a count for number of pro players on app and number of amateur players


### Save and Load
These save and load to/from external files.

### Exit
To exit the app, select 0. This will close the console application.
