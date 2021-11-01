Welcome to the national-team-generator wiki!

## Plan

1. Create National Team Generator
    - [x] Make it so only male first names are queried.
    > <em>Might be a good idea to remove all the female-only names from the Firestore database.
    > It should cut the collection by at least a third.</em>
    - [x] Allow for different queries of the database for different nationalities.
    - [x] Check out the larger database of names https://www.behindthename.com/submit/names.
1. Allow for the saving of generated teams
    - [x] Create a button that allows you to write the data to Firestore in a separate collection.
    - [x] Player data can be written to the user's document in a subcollection
    - [x] Player data then can be fetched with a load button with only one set of saved data at a time (for now)
    - [x] Create a page or section that allows you to load the team data.
1. Add attributes and elements from Football Manager to increase the details of the players.
1. Create an interface that allows for drag-drop functionality so that allows for teams to be created. (Like Football Manager)
    - [x] Create the pitch field and lineup names on the side.
    - [ ] Create the functionality to allow players to be moved from:
      - [x] starters to bench position
      - [x] bench to starters position
      - [x] starter to starter / bench to bench position
    - [x] When dragging, position compatibility should be highlighted.
    - [ ] UI/UX needs to be exceptional in order to be appealing.
1. Create a scoring system and leaderboard to judge the quality of teams created.
1. Create a tournament that can be entered with a generated team that will be simulated like Football Manager.

## Task List
> *** Small changes to be made ***
- [x] Update `getRating()` to allow for greater variation in club reputation and player ratings that is more realistic.
- [x] Update `getClub()` to allow for greater variation and realism.
- [x] Add more teams to `clubs.json` and add a nationality property.
- [x] Add more nationalities to `nations.json`.
- [x] Adjust `getAge()` for better realism in age distribution along with ratings.
- [x] In firestore.service.ts -> `getFirstName()` add all the possible nationalities.
