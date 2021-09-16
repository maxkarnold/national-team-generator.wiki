Welcome to the national-team-generator wiki!

## Plan / Task List

1. Create National Team Generator
    - [x] Make it so only male first names are queried.
    > <em>Might be a good idea to remove all the female only names from the firestore database.
    > It should cut the collection by at least a third.</em>
    - [ ] Allow for different queries of the database for different national teams.
    - [x] Rewrite lastNames JSON files to Firestore.
    - [ ] Check out larger database of names https://www.behindthename.com/submit/names.
1. Allow for saving of generated teams
    - [x] Create a button that allows you to write the data to Firestore in a separate collection.
    - [ ] Player data can be written to the user's document in a subcollection
    - [ ] Player data then can be fetched with a load button with only one set of saved data at a time (for now)
    - [x] Create a page or section that allows you to load the team data.
    - [ ] This can be loaded instead of the generate team html and can be closed out of.
1. Add attributes and elements from Football Manager to increase the details of the players.
1. Create an interface that allows for drag-drop functionality so that allows for teams to be created. (Like Football Manager)
1. Create a scoring system and leaderboard to judge the quality of teams created.
1. Create a tournament that can be entered with a generated team that will be simulated like Football Manager.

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