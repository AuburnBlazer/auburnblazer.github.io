Strength of Record (SOR) Requirements

Goal

Create a Strength of Record (SOR) metric that measures how many more (or fewer) games a team won compared to what an average FBS team would be expected to win against the exact same schedule.

This metric should be resume-based and independent from the main team rating.

Average Team

Create an AverageTeam object.
Before calculating SOR, compute the average rating of every team in teamList.
Formula:
Average Rating = Sum of all team ratings / Number of teams

Assign this rating to AverageTeam.
Expected Wins

For every team:

Iterate through every game on the team’s schedule.
Use the existing Game Predictor with AverageTeam replacing the actual team.
Predict the probability that AverageTeam would win each game.
Sum all win probabilities.
Example:

ECU 0.82
FSU 0.47
Georgia 0.19
Auburn 0.66
Expected Wins = 2.14

Strength of Record Formula

SOR = Actual Wins - Expected Wins

Examples:

Actual Record: 8-2
Expected Wins: 4.03
SOR = +3.97
Actual Record: 5-5
Expected Wins: 6.28
SOR = -1.28

Positive values indicate the team exceeded expectations against its schedule.

Negative values indicate the team underperformed relative to an average team.

Display

Include SOR as a column in the rankings table.
Display to two decimal places.
Positive values may optionally include a “+” sign for readability.