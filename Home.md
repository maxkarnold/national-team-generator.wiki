Welcome to the national-team-generator wiki!

## Plan

1. Create National Team Generator
    - [x] Make it so only male first names are queried.
    > <em>Might be a good idea to remove all the female-only names from the Firestore database.
    > It should cut the collection by at least a third.</em>
    - [ ] Allow for different queries of the database for different nationalities.
    - [ ] Check out the larger database of names https://www.behindthename.com/submit/names.
1. Allow for the saving of generated teams
    - [x] Create a button that allows you to write the data to Firestore in a separate collection.
    - [ ] Player data can be written to the user's document in a subcollection
    - [x] Player data then can be fetched with a load button with only one set of saved data at a time (for now)
    - [x] Create a page or section that allows you to load the team data.
1. Add attributes and elements from Football Manager to increase the details of the players.
1. Create an interface that allows for drag-drop functionality so that allows for teams to be created. (Like Football Manager)
    - [x] Create the pitch field and lineup names on the side.
    - [ ] Create the functionality to allow players to be moved from:
      - [x] starters to bench position
      - [x] bench to starters position
      - [ ] starter to starter / bench to bench position
    - [x] When dragging, position compatibility should be highlighted.
    - [ ] UI/UX needs to be exceptional in order to be appealing.
1. Create a scoring system and leaderboard to judge the quality of teams created.
1. Create a tournament that can be entered with a generated team that will be simulated like Football Manager.

## Task List
> *** Small changes to be made ***
- [ ] Update `getRating()` to allow for greater variation in club reputation and player ratings that is more realistic.
- [ ] Update `getClub()` to allow for greater variation and realism.
- [ ] Add more teams to `clubs.json` and add a nationality property.
- [ ] Add more nationalities to `nations.json`.
- [ ] Adjust `getAge()` for better realism in age distribution along with ratings.
- [ ] In firestore.service.ts -> `getFirstName()` add all the possible nationalities.

## How Random Firestore Queries Work
<p>Check out this 
<a href="https://stackoverflow.com/questions/46798981/firestore-how-to-get-random-documents-in-a-collection">Stack Overflow thread</a>
that explains different ways to grab random documents in Firestore.</p>
<p>In this section, I will explain which methods I use for grabbing random documents for the <strong>National Team Generator</strong>.</p>
<p>
<ol> 
<li>For each First Name and Last Name document, there is a randomNum field. This field is a map, not an array. This is important. It includes 5 randomly generated numbers. We are using the <em>random integer</em> version from the stackoverflow thread.</li>
<li>The next step is the <em>bi-directional</em> method.</li>
<li>The next step is <em>rinse and repeat</em> method. Although, the <em>keep it coming</em> method should be looked into. </li>
<li>As you could guess from the first step, we're using the <em>multi-random</em> method for ongoing randomness.</li>
</ol>
</p>

## Clubs
Find information on how each player is assigned a club in this 
[markdown file](https://github.com/maxkarnold/national-team-generator/blob/angular/src/app/data/clubs/help.md)