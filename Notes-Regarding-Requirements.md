Notes Regarding The Requirements 

This is as per [Capston Project 1 pdf file](Capstone%20Project%201.pdf) and [Capston Project 1 md file](Capstone-Requirements-in-markdown-format.md)

"1. Questions and Answers: Prepare a collection of questions and their corresponding answers. Each question should have multiple choices, with only one correct answer."

* How many questions/answer sets are required?
* Does the set need to be extendable without changing the python code?
* Does it need to only be in English?
* Do the questions need to be separated into categories or are they just general knowledge questions?
* Does each question need to be allocated a "value" based upon difficulty or category for each question individually? 

"2. User Interaction: Allow the user to select their answer choice for each question. Provide clear instructions on how to input their answer (e.g., by typing the corresponding letter or number)."

* Do the options need to be restated for every question asked?
* How many goes do they get?
* Does a single failure finish the game?
* Does the user get to select the difficulty level or does the level naturally increase as the game progresses?
* Does the user get to pass on any of the questions?

"3. Scoring and Feedback: Keep track of the player's score throughout the quiz. Provide immediate feedback after each question, indicating whether their answer was correct or incorrect. Display the final score at the end of the quiz."

* When does the quiz end? Can the user halt the game at any point as a natural path?
* Does the user get multiple attempts at each question?
* Do you need to present the correct answer if an incorrect answer is provided?

"4. Timer (Optional): For an additional challenge, you can incorporate a timer for each question. Allow the player a limited amount of time to answer each question and display how much time they have remaining. (High level Challenge)"

* When is the timer supposed to start, when does it finish and how long should it be?
* Does the length of time change at all?
* What should the length(s) of the timer(s) be?

"5. Difficulty Levels (Optional): Implement different difficulty levels for the questions. Assign varying point values to each question based on the difficulty level, providing a more dynamic scoring system."

* Is each point value specific to a particular question or is it broadly grouped against a particular level?
* Do you forfeit points if you get questions wrong, does it have no effect or does the game just end?

"6. High Scores (Optional): Store and display high scores to create a competitive element in the game. Allow players to compare their scores with previous players or themselves."

* Should the program support multiple players in one session? If so what is the maximum?
* Should the program create an offline store of results for historical display?
* How many high scores should be retained? Top 10 or all (and then display a subset)?