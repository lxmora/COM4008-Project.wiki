# User Interface

Handles Score and Text Display

### Attributes

* int score - stores the current running score

* int topScore - stores the top local score

* int speed - obstacle speed value derived from the current score

* Font font - creates text at with a defined font and size

### Functions

increaseScore(self, amount : int) - increases the score by a set amount (Default = 60)

resetScore(self) - sets score to 0

updateSpeed(self) - sets speed to a value derived from the score

startGame(self) - posts the STARTGAME event 

updateTopScore(self) - updates and saves current score if current score is greater than top score

getTopScore(self) - gets top score

saveTopScore(self) - writes the topScore into a file

loadTopScore(self) - returns the top score from a file
 