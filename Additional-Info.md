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

## Name Resources
* [Website with all the given / first names in the database](https://behindthename.com)
* [Website with all the surnames / last names in the database](https://surnames.behindthename.com)
* [Wikipedia article with naming conventions for different countries](https://en.wikipedia.org/wiki/Surnames_by_country)
* [Look up all the ethnic groups/countries on this website for more naming convention details](https://www.familysearch.org/wiki/en/Azerbaijan_Personal_Names)

