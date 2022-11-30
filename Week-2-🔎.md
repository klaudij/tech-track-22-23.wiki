# - Research on possible subjects

## Intresting subjects
- 1: Game of Thrones - deaths through all 8 seasons
- 2: Marvel MCU timeline chronological order
- 3: Attack on Titan timeline

## Datasets
1: https://raw.githubusercontent.com/washingtonpost/data-game-of-thrones-deaths/master/game-of-thrones-deaths-data.csv from https://github.com/washingtonpost/data-game-of-thrones-deaths/blob/master/README.md

2: for this data set i have to compile 2/3 different datasets i found online
- https://docs.google.com/spreadsheets/u/0/d/1u5cCkjDIdmtiC4_7L_3_pMGrnhYUGHO14fC4wq9X_f4/htmlview
- https://docs.google.com/spreadsheets/u/0/d/1yeGRFBBm2HUVpR4ztg-ChrdItw6Q78WiSUGOH6IXxBs/htmlview#
- https://docs.google.com/spreadsheets/u/0/d/1Xfe--9Wshbb3ru0JplA2PnEwN7mVawazKmhWJjr_wKs/htmlview

3: sadly there is no pre-made dataset on this subject, so i will have to make my own dataset based on the following articles: 
- https://www.slashfilm.com/915963/the-entire-attack-on-titan-timeline-explained/
- https://www.slashfilm.com/915963/the-entire-attack-on-titan-timeline-explained/
- https://attackontitan.fandom.com/wiki/Timeline/Anime

## Interesting visualizations
On https://graphics.reuters.com i found this dataviz where they show many deaths there are while you scroll. This could be a cool way to visualize the data from my first idea:
https://graphics.reuters.com/HEALTH-CORONAVIRUS/DEATHS/xlbpgobgapq/index.html

<br>
For my 2e and 3rd idea i wanted to do something with a timeline, below i found some cool examples of different timelines:

- https://pudding.cool/2020/10/photo-history/
- https://codepen.io/knyttneve/full/bgvmma
- https://codepen.io/TylerBerry/full/LEzrXm

<br>
On ThePudding website i found intresting visualisation how they potrait a 'short history' of the past 100 years.

- https://pudding.cool/2018/12/brief-history/ 

(Via ThePudding) Like the way the page is scrolling. Could be a fun way to use this into the 'timeline' idea https://graphics.reuters.com/HEALTH-CORONAVIRUS/VACCINE/nmovabblmpa/



# - Final choice
The subject I'm choosing for my final assignment is subject 1: Game of Thrones - deaths through all 8 seasons, because I've been watching House Of the Dragon (which was recently released) and i've been a game of thrones fan, so i thought why not. Plus i already have c ool idea for the visualization.
<br>


# - Fetching the data
After deciding what i wanted as for my subject, i started with fetching the [data](https://raw.githubusercontent.com/washingtonpost/data-game-of-thrones-deaths/master/game-of-thrones-deaths-data.csv) i found. This didn't go as easy as i thought...  ༼ಢ_ಢ༽

The data that i found is a csv string. I started looking into how i could download a csv string in the form of a url into a csv file, i sadly didn't get wiser.. After i started looking into how i could convert the csv string into JSON with javascript. Didn't found much that could help me, however what i did found was a [codepen where you can convert your csv string into JSON](https://codepen.io/theprojectsomething/pen/OwppWW) and vice versa. 


So i used this method to convert the csv string into a JSON file. With help of this converter i also downloaded the csv file.
Next i exported the csv.file into google sheets. 

Thanks to the code below i found the [hosted API for getting your google sheets as JSON](https://github.com/benborgers/opensheet#readme) i could fetch the data:
```
	fetch('https://opensheet.elk.sh/1tO9SS1f9RQZ0Ay0BmkczJVkCxWcAhzGtcSDpzheKTZI/responses')
		.then(res => res.json())
		.then(data => {
```


First tried fetching data [on my codepen](https://codepen.io/klaudij/pen/dyKMwBe?editors=1111) to see if worked. Once this worked i started playing around and prepping some data for the next steps.(^o^)

<details>
<summary> Scources i used/found</summary>

- G.O.T data ---> https://raw.githubusercontent.com/washingtonpost/data-game-of-thrones-deaths/master/game-of-thrones-deaths-data.csv

- csv string converter ---> https://codepen.io/theprojectsomething/pen/OwppWW

- Converting CSV string to a 2D array of objects in ES6 ---> https://medium.com/@sanderdebr/converting-csv-to-a-2d-array-of-objects-94d43c56b12d

- google sheets to json ---> https://github.com/benborgers/opensheet#readme
</details>

<br>

**Data in boiler plate**

After playing around the data on my [codepen](https://codepen.io/klaudij/pen/dyKMwBe?editors=1111), i transferred everything into my Boiler Plate ლ(´ڡ`ლ)

<details><summary> See codes</summary>

```
const newArray = data.map(i => {
  return {
    order: i.order,
    season: i.season,
    character_killed: i.character_killed,
    allegiance: i.allegiance
  }
}).filter (i => {
  return i.season <= "1";
})


const totalDeath = newArray.map(i => {
  return i.order
})

function totalDeathOne(){
  let div = document.querySelector('.deaths')
  let newElement = document.createElement('h2');
  newElement.textContent = "total deaths in season 1: " + lastDigit;
  div.appendChild(newElement);
}
totalDeathOne();

  function generateTable() {
    /* Continue using the code from thursday-1.js */
    let table = document.querySelector('table'); 
    let tHeading = document.querySelector('thead tr'); 
    let tBody = document.querySelector('tbody') 


     Object.keys(newArray[0]).forEach(i => {
        let newElement = document.createElement('th');
        newElement.textContent = i;
        tHeading.appendChild(newElement);
     })


    newArray.forEach(i => {
      let tr = document.createElement('tr');
      tBody.appendChild(tr);

      for (const [j, k] of Object.entries(i)) {
              let td = document.createElement('td');
              td.textContent = k; 
              tr.appendChild(td) 
      }
    })
}

generateTable()

```

</details>

## Installing SASS
I worked with SASS before so i used the opportunity to install this to my package.JSON. to expand my SASS knowledge 
`npm install node-sass`

# - Prepping data
Next i started prepping my data by creating a new array with only what's necessary. And from here i created a new array with only the deaths from season 1. 

<details><summary>Open codes</summary>

```
const allDeathsArray = data.map(i => { 
  return {
    order: i.order,
    season: i.season,
    character_killed: i.character_killed,
    allegiance: i.allegiance
  }
})

const deathsSeason1Array = allDeathsArray.filter (i => {
  return i.season <= "1";
})
console.log(deathsSeason1Array);

```

</details>

With my `deathsSeason1Array` array (for now) i could start generating divs in the HTML with each their own color based on the allegiance. And while your hover over a div, more information is revealed. With a little help i wrote the following function 👇🏻 👇🏻 👇🏻 👇🏻 👇🏻 👇🏻



<details><summary>Open to see function</summary>

```
function generateCircle() {
  ///Calling the div where i'll generate the circles and put this in a variable
  let area = document.querySelector('.theDead');

  ///Looping though the array and for each object creating a div with a class
  deathsSeason1Array.forEach(i => {
    let oneDeath = document.createElement('div');
    oneDeath.classList.add('personWhoDied');  
   
    ///Adding colors based on their allegiance
    if (i.allegiance === 'House Lannister'){
      oneDeath.style.backgroundColor = "#D55656";
    }
    if (i.allegiance === 'House Stark') {
      oneDeath.style.backgroundColor = "#8F8582";
    }
    if (i.allegiance === 'Dothraki') {
      oneDeath.style.backgroundColor = "#9B6F46";
    }
    if (i.allegiance === 'Night’s Watch') {
      oneDeath.style.backgroundColor = "#363636";
    }
    if (i.allegiance === 'House Royce, Night’s Watch') {
      oneDeath.style.backgroundColor = "#D28C47";
    }
    if (i.allegiance === 'None') {
      oneDeath.style.backgroundColor = "#99BAC7";
    }
    if (i.allegiance === 'House Arryn') {
      oneDeath.style.backgroundColor = "#3183B4";
    }
    if (i.allegiance === 'Free Folk') {
      oneDeath.style.backgroundColor = "#AEE6E6";
    }
    if (i.allegiance === 'House Clegane') {
      oneDeath.style.backgroundColor = "#363636";
    }
    if (i.allegiance === 'Smallfolk') {
      oneDeath.style.backgroundColor = "#999999";
    }
    if (i.allegiance === 'House Egen') {
      oneDeath.style.backgroundColor = "red";
    }
    if (i.allegiance === 'House Targaryen') {
      oneDeath.style.backgroundColor = "#9A0400";
    }
    if (i.allegiance === 'House Baratheon of King’s Landing') {
      oneDeath.style.backgroundColor = "#FFD200";
    }

    ///Creating a div for showing more info when hovering on 'oneDeath'
    let moreInfoHtml = ` 
    <div class="moreInfo">
      <p>Death #${i.order}</p>
      <h2>${i.character_killed}</h2>
      <p><strong>Allegiance: </strong>${i.allegiance}</p>
      <p><strong>Where: </strong>${i.location}</p>
      <p><strong>When: </strong>season ${i.season}, episode ${i.episode}</p>
      <p><strong>Killer: </strong>${i.killer}</p>
      <p><strong>Method: </strong>${i.method}</p>
    </div>`;

    ///Parses the 'moreInfo' div as HTML inside the 'oneDeath' div.
    oneDeath.insertAdjacentHTML('beforeend', moreInfoHtml);
    /// Adds the generated circles to the end of the list of the div 'area'.
    area.appendChild(oneDeath);
  })

}
///Calling the function
generateCircle();

```

</details>


Below is the code i wrote for showing total deaths through all 8 seasons in HTML
<details><summary>See code</summary>

```
// GET LAST DIGIT OF TOTAL DEATHS///
const totalDeath = allDeathsArray.map(i => {
  return i.order
})
const lastDigit = totalDeath.slice(-1).pop(); 


/// SHOWING TOTAL DEATHS IN HTML TEXT ///
function totalDeathOne(i){
  let div = document.querySelector('.deaths')
  let newElement = document.createElement('h2');
  newElement.textContent = "total deaths throughout the show: " + i;
  div.appendChild(newElement);
}
totalDeathOne(lastDigit);


```

</details>
With some styling it now looks like this👇🏻👇🏻👇🏻:
<br>
<img width="502" alt="Screenshot 2022-11-07 at 5 42 43 PM" src="https://user-images.githubusercontent.com/89772847/200369357-488539df-950b-40eb-b9fd-025b4fda6df3.png">


All credits to [a fellow Game Of Thrones fan](https://github.com/Rhut-virani/Game_Of_Thrones) for the font and background idea :)
