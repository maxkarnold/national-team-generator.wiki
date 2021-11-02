# Tournament
We establish a tournament mode that will simulate a tournament in a World Cup style.

## Table of Contents  
* [Visual UI/UX](#visual)
  * [New Tournament](#new-tournament)
  * [Load Tournament](#load-tournament)
  * [Tournament Home Page](#tournament-home-page)
    * [Home](#home)
    * [Lineup](#lineup)
    * [Matches](#matches)
    * [Table](#table) 
    * [Bracket](#bracket)
* [Code](#code) 

<a name="visual"/>

# Visual UI/UX
There should be a link at the top of the page that will say Tournament. A user will click on this and it will send them to the tournament page. On this tournament page, there should only be a New Tournament button and a Load Tournament button if the user doesn't have any saved games.
> Insert picture here
<a name="new-tournament"/>

## New Tournament
Once a player chooses to start a new tournament they are offered a choice of their submitted rosters.

> Insert picture here

Once chosen, they will need to choose a team name if they are not a nation. Once that is selected they may also upload a picture (.SVG only) as a nation flag if not they will use the default flag/picture. Once that is chosen, You may now click "FINISH" to submit your team name and flag. This will direct you to a new page where you can see the tournament layout. 

> Insert picture here

Here are some resources for flags:
* [Random Flag Generator](https://flag-designer.appspot.com/)
* [Flag Designer](https://tennessine.co.uk/flags/)

Each Group will be laid out in their respective tables. The user's team will be highlighted on the page. The user will then be prompted to save the current tournament for later. From now on the tournament page will have a button in the top right that will allow the player to save or delete/cancel the tournament. This is the tournament home page.
<a name="load-tournament"/>

## Load Tournament
You should get a dropdown of current tournaments that you can choose from. Once you select a tournament and confirm that you want that tournament, you will be loaded to the home page of the tournament.
<a name="tournament-home-page"/>

## Tournament Home Page
The tournament home page will have several tabs at the top of the browser, underneath the navigation bar/header. The Save/Delete buttons will be right underneath in the top-right. In the top-right will be a Continue/Play Next Game/Simulate Next Game button in order to move forward in the tournament. The other tabs that will be at the top will include:
* Home
* Lineup
* Matches
* Table
* Bracket

### Home
> Insert picture here

This will display a general overview of the current status of the tournament. 
### Lineup
> Insert picture here

The lineup tab will include the `pitchGridComponent` as a visual but will be a Fantrax layout for mobile-sized viewports. Users can edit their teams with this lineup editor using the 23 players in their roster. The players will have additional data on them in Tournament mode including:
* Fitness
* Injury Status
* Form

Click "Save Lineup Changes" to save the lineup.


### Matches
> Insert picture here

This will display:
* Home Team v Away Team
* Time and Date of match
* Odds for the result (W-D-L) or Actual Result score
* Shows Goal scorers and what time they scored those goals.

When a result that is finished is clicked on you can see additional details on the match result page:

* Goalscorer, and assister
* Yellow Card
* Red Card
* Penalty scored
* Penalty missed
* VAR goal disallowed (foul, offside)
* Penalty shootout
* Player Ratings for both teams
* Formation for both teams

### Table
> Insert picture here

This will show all of the groups with the current results with the user team highlighted. There will also be an indicator when a team has qualified from the group and/or has secured 1st/2nd.

### Bracket
> Insert picture here

This will show the bracket empty but will fill up as the teams secure spots from the group. Each match will either show the date or the result. If you click on a completed match/result it will take you to the match result page.



# Code
TBD