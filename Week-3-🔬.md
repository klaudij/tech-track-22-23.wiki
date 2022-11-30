  ## Monday
In today's class we started the introduction with D3. With the information from the slides and some example codes from the teacher i made a little graph from my Game Of Thrones data. In the graph you can see the total deaths from different allegiance in season 1. ---> https://codepen.io/klaudij/pen/MWXbWNX?editors=1111
<img width="362" alt="Screenshot 2022-11-30 at 10 39 28 AM" src="https://user-images.githubusercontent.com/89772847/204761110-fbc8f8f5-bdb0-49f1-acf3-414ca7abcb18.png">


  

  ## Tuesday
<details> <summary>Open to see more</summary>
<br>

During the freeCodeCamp exercises i made the following graphs
- Bar Chart with a hover and a tooltip
 
<img width="311" alt="Screenshot 2022-11-08 at 1 17 35 PM" src="https://user-images.githubusercontent.com/89772847/200561937-9154254b-5f73-4326-a9da-c178836c3d23.png">

<details> <summary> Open to see the code </summary>

```
    const dataset = [12, 31, 22, 17, 25, 18, 29, 14, 9];

    const w = 500;
    const h = 100;

    const svg = d3.select("body")
                  .append("svg")
                  .attr("width", w)
                  .attr("height", h);

    svg.selectAll("rect")
       .data(dataset)
       .enter()
       .append("rect")
       .attr("x", (d, i) => i * 30)
       .attr("y", (d, i) => h - 3 * d)
       .attr("width", 25)
       .attr("height", (d, i) => d * 3)
       .attr("fill", "navy")
       .attr("class", "bar")
       .append("title")
       .text((d) => d)

    svg.selectAll("text")
       .data(dataset)
       .enter()
       .append("text")
       .text((d) => d)
       .attr("x", (d, i) => i * 30)
       .attr("y", (d, i) => h - (d * 3 + 3))

```

</details>

<br>

- Scatter plot circles with labels
<img width="310" alt="Screenshot 2022-11-08 at 1 35 36 PM" src="https://user-images.githubusercontent.com/89772847/200565443-9f379e55-05ea-447e-a7e0-293f68a07a94.png">


<details><summary>Open to see code</summary>

```
    const dataset = [
                  [ 34,    78 ],
                  [ 109,   280 ],
                  [ 310,   120 ],
                  [ 79,    411 ],
                  [ 420,   220 ],
                  [ 233,   145 ],
                  [ 333,   96 ],
                  [ 222,   333 ],
                  [ 78,    320 ],
                  [ 21,    123 ]
                ];


    const w = 500;
    const h = 500;

    const svg = d3.select("body")
                  .append("svg")
                  .attr("width", w)
                  .attr("height", h);

    svg.selectAll("circle")
       .data(dataset)
       .enter()
       .append("circle")
       .attr("cx", (d, i) => d[0])
       .attr("cy", (d, i) => h - d[1])
       .attr("r", 5);

    svg.selectAll("text")
       .data(dataset)
       .enter()
       .append("text")
       // Add your code below this line
       .attr("x", (d) => d[0] + 5)
       .attr("y", (d) => h - d[1])
       .text((d) => (d[0] + ", " + d[1]))



```

</details>

<br>

- Creating linear scale

```
    const scale = d3.scaleLinear(); ///.scaleLinear() usually used with quantitative data
    const output = scale(50); // Call scale with an argument here

    d3.select("body")
      .append("h2")
      .text(output);

```

- Using pre-defined scale to place elements (in this case a scatter plot) + Axes
<img width="330" alt="Screenshot 2022-11-08 at 2 10 35 PM" src="https://user-images.githubusercontent.com/89772847/200573497-e5bfad7c-6005-461c-9563-6f3161679229.png">



<details><summary>Open to see code</summary>

```
    const dataset = [
                  [ 34,     78 ],
                  [ 109,   280 ],
                  [ 310,   120 ],
                  [ 79,   411 ],
                  [ 420,   220 ],
                  [ 233,   145 ],
                  [ 333,   96 ],
                  [ 222,    333 ],
                  [ 78,    320 ],
                  [ 21,   123 ]
                ];

    const w = 500;
    const h = 500;
    const padding = 60;

    /// Pre-defined scales
    ///The domain() and range() methods set these values for the scale. Both methods take an array of at least two elements as an argument.
    ///Uses the d3.max and d3.min functions to find minimum and maximum values in the dataset
    const xScale = d3.scaleLinear()
                     .domain([0, d3.max(dataset, (d) => d[0])])
                     .range([padding, w - padding]);

    const yScale = d3.scaleLinear()
                     .domain([0, d3.max(dataset, (d) => d[1])])
                     .range([h - padding, padding]);


    const svg = d3.select("body")
                  .append("svg")
                  .attr("width", w)
                  .attr("height", h);

    svg.selectAll("circle")
       .data(dataset)
       .enter()
       .append("circle")
       // To place the circles on place based on data
       .attr("cx", (d) => xScale(d[0]))
       .attr("cy", (d) => yScale(d[1]))
       .attr("r", 5)


       

    svg.selectAll("text")
       .data(dataset)
       .enter()
       .append("text")
       .text((d) =>  (d[0] + ", "
 + d[1]))
       // To place labels on place based on data
       .attr("x", (d) => xScale(d[0] + 10)) ///The labels should be offset to the right of the dots. To do this, add 10 units to the x data value before passing it to the xScale
       .attr("y", (d) => yScale(d[1]))


    /// Defining the Axes
    ///D3 has two methods, axisLeft() and axisBottom(), to render the y-axis and x-axis, respectively.
    ///an axis is just a straight line when it's rendered. Because it is a simple shape, using g works.
    ///The last step is to apply a transform attribute to position the axis on the SVG canvas in the right place. Otherwise, the line would render along the border of SVG canvas and wouldn't be visible.
    ///SVG supports different types of transforms, but positioning an axis needs translate. When it's applied to the g element, it moves the whole group over and down by the given amounts
    const xAxis = d3.axisBottom(xScale);
    const yAxis = d3.axisLeft(yScale);

    svg.append("g") ///the g element. The g stands for group.
       .attr("transform", "translate(0," + (h - padding) + ")")
       .call(xAxis);

      svg.append("g")
       .attr("transform", "translate(" + padding + ",0)")
       .call(yAxis)



```

</details>

After working through the basics of D3, i'ts kind of easier to use in some ways. With D3, it automatically loops through all your data without using a `forEach.` You can easily create new elements and put classes on them for the styling or even add the styling with `.style() `or `.attr()` functions. If you have an array with a bunch of numbers, you can find the min and max with `d3.min(exampleData) & d3.max(exampleData)`

The callback function (example: `.attr("x", (d, i) => i * 30)`) is still something i struggle to understand now and then. 


<br>
<br>
After the exercises i also tried to add some D3 into my own project by changing some function what i made into D3.

```
/// SHOWING TOTAL DEATHS IN HTML TEXT ///
function showTotalDeaths(i){
  ///WITHOUT D3
  // let div = document.querySelector('.deaths')
  // let newElement = document.createElement('h2');
  // newElement.textContent = "total deaths throughout the show: " + i;
  // div.appendChild(newElement);

  /// WITH D3
  d3.select(".deaths")///method selects one element from the document
  .append("h2") ///It appends an HTML node to a selected item, and returns a handle to that node.
  .text("total deaths throughout the show: " + i);///method either sets the text of the selected node, or gets the current text.
}
showTotalDeaths(lastDigit);
```
<br>
<img width="600" alt="Screenshot 2022-11-08 at 2 10 35 PM" src="https://user-images.githubusercontent.com/89772847/200595859-3566d452-2689-4bee-b88e-df0eee262462.png">
<br>
The only problem i have now is that the tooltip only appears when hovering on the first circle, and the data isn't loading..
<br><br>
<details><summary>Open to see code for generating a div for each death</summary>

```
/// Generating circles by appending them into the .theDead div.
d3.select(".theDead").selectAll("div")
    .data(deathsSeason1Array)
    .enter()
    .append("div")
    .attr("class", "personWhoDied")
    .style("background-color", (i) => {
         if (i.allegiance === 'House Lannister'){
            return "#D55656";
          }
          if (i.allegiance === 'House Stark') {
            return "#8F8582";
          }
          if (i.allegiance === 'Dothraki') {
            return "#9B6F46";
          }
          if (i.allegiance === 'Night’s Watch') {
            return "#363636";
          }
          if (i.allegiance === 'House Royce, Night’s Watch') {
            return "#D28C47";
          }
          if (i.allegiance === 'None') {
            return "#99BAC7";
          }
          if (i.allegiance === 'House Arryn') {
            return "#3183B4";
          }
          if (i.allegiance === 'Free Folk') {
            return "#AEE6E6";
          }
          if (i.allegiance === 'House Clegane') {
            return "#363636";
          }
          if (i.allegiance === 'Smallfolk') {
            return "#999999";
          }
          if (i.allegiance === 'House Egen') {
            return "red";
          }
          if (i.allegiance === 'House Targaryen') {
            return "#9A0400";
          }
          if (i.allegiance === 'House Baratheon of King’s Landing') {
            return "#FFD200";
          }
    })

    ///Adding. tooltip. Here is define the general features by giving it a class.
    /// It's visibility is set to "hidden". OS we don't see it by default
    var toolTip = d3.select(".personWhoDied")
        .append("div")
        .attr("class", "toolTip")
        .style("visibility", "hidden")
        .html("<p>Death #${i.order}</p> <h2>${i.character_killed}</h2><p><strong>Allegiance: </strong>${i.allegiance}</p><p><strong>Where: </strong>${i.location}</p><p><strong>When: </strong>season ${i.season}, episode ${i.episode}</p><p><strong>Killer: </strong>${i.killer}</p><p><strong>Method: </strong>${i.method}</p></div>")
  
    ///
    d3.select(".personWhoDied")
        .on("mouseover", function(){return toolTip.style("visibility", "visible");})
        .on("mouseout", function(){return toolTip.style("visibility", "hidden");});

```

</details>


</details>

## Experimenting with D3
I have been browsing through the D3 library and found something cool and wanted it to try it out for my own project. Each circle re-presents a death in season one, and the color is based on their allegiance.

<br>
<img width="300" alt="Screenshot 2022-11-09 at 11 51 56 AM" src="https://user-images.githubusercontent.com/89772847/200811770-fa358c39-bafa-4720-8b51-ee5d7a31ce4f.png">
<img width="300" alt="Screenshot 2022-11-09 at 11 52 28 AM" src="https://user-images.githubusercontent.com/89772847/200811837-8342ad09-163b-495c-bd4d-4cae87717839.png">

<details><summary>Open to see code</summary>

```
// set the dimensions and margins of the graph
var width = 600
var height = 400


// append the svg object to the body of the page
var svg = d3.select("#my_dataviz")
  .append("svg")
    .attr("width", 600)
    .attr("height", 400)


// Initialize the circle: all located at the center of the svg area
var node = svg.append("g")
  .selectAll("circle")
  .data(deathsSeason1Array)
  .enter()
  .append("circle")
    .attr("r", 12)
    .attr("cx", width / 2)
    .attr("cy", height / 2)
    .style("fill", (i) => {
      if (i.allegiance === 'House Lannister'){
        return "#D55656";
      }
      if (i.allegiance === 'House Stark') {
        return "#8F8582";
      }
      if (i.allegiance === 'Dothraki') {
        return "#9B6F46";
      }
      if (i.allegiance === 'Night’s Watch') {
        return "#363636";
      }
      if (i.allegiance === 'House Royce, Night’s Watch') {
        return "#D28C47";
      }
      if (i.allegiance === 'None') {
        return "#99BAC7";
      }
      if (i.allegiance === 'House Arryn') {
        return "#3183B4";
      }
      if (i.allegiance === 'Free Folk') {
        return "#AEE6E6";
      }
      if (i.allegiance === 'House Clegane') {
        return "#363636";
      }
      if (i.allegiance === 'Smallfolk') {
        return "#999999";
      }
      if (i.allegiance === 'House Egen') {
        return "red";
      }
      if (i.allegiance === 'House Targaryen') {
        return "#9A0400";
      }
      if (i.allegiance === 'House Baratheon of King’s Landing') {
        return "#FFD200";
      }
    })

    // Features of the forces applied to the nodes:
var simulation = d3.forceSimulation()
.force("center", d3.forceCenter().x(width / 2).y(height / 2)) // Attraction to the center of the svg area
.force("charge", d3.forceManyBody().strength(0.5)) // Nodes are attracted one each other of value is > 0
.force("collide", d3.forceCollide().strength(.01).radius(30).iterations(1)) // Force that avoids circle overlapping


// Apply these forces to the nodes and update their positions.
// Once the force algorithm is happy with positions ('alpha' value is low enough), simulations will stop.
simulation
    .nodes(deathsSeason1Array)
    .on("tick", function(d){
      node
          .attr("cx", function(d){ return d.x; })
          .attr("cy", function(d){ return d.y; })
    });



```
</details>


source of code:
- https://d3-graph-gallery.com/graph/circularpacking_basic.html


## Wednesday
On Wednesday i have been trying to generate icons in a svg instead of div circles with d3. This worked but the only problem was that the icons only generated in one straight line. This ain't going to work when you end up with almost 7000 icons. 
I ended up asking for help and got an example code on how i could make rows and columns in which the icons could generate. [link to codepen](https://codepen.io/vijnv/pen/VwzqKpG)


<img width="600" alt="Screenshot 2022-11-09 at 11 52 28 AM" src="https://user-images.githubusercontent.com/89772847/201102280-87f4f5b1-9f88-4b1a-8787-c4733a421b49.png">

The colored icons are the ones based on the dataset. The black ones are generated by D3 based on the width/heigth and columns/rows i have given.
<br>

<details><summary>Open to see the code for generating the icons inside the svg</summary>

```

    /// SETTING HOW MANY ICONS I WANT ON THE ROWS AND COLUMNS
    /// SETTING A WIDTH AND HEIGHT
    const numCols = 60;
    const numRows = 21;
    const width = 800;
    const height = 800;

    /// SCALEBAND FUNCTION
    const yScale = d3.scaleBand()
        .range([0, width])
        .domain(d3.range(numRows))

    const xScale = d3.scaleBand()
            .range([0, height])
            .domain(d3.range(numCols))

    /// D3 CALCULATES HOW MANY OF THE ICONS FIT INSIDE THE SVG BASED ON THE GIVIN WIDTH & HEIGHT AND ROWS AND COLUMNS      
    const gridData = d3.range(numCols*numRows)

    console.log("gridData:", gridData)

    /// MAKING A VARIABLE FOR THE SPECIFIC SVG WE WANT TO USE
    const svg = d3.select("svg")
                    .attr("class", "person")
                    .attr("width", width)
                    .attr("height", height)

    /// GENERATING THE ICONS (USE) INSIDE THE SVG  
    svg.selectAll(".person")
      .data(gridData)
      .enter()
      .append("use")
      .attr("href", "#icon")
      .attr('x', d => xScale(d % numCols))
      .attr('y', d => yScale(Math.floor(d/numCols)))
      .data(deathsSeason1Array) /// LOADING DATA FROM MY DATASET
      .style("fill", (i) => {  /// EVERY ALLEGIANCE HAS ITS OWN COLOR
          if (i.allegiance === 'House Lannister'){
              return "#D55656";
            }
            if (i.allegiance === 'House Stark') {
              return "#8F8582";
            }
            if (i.allegiance === 'Dothraki') {
              return "#9B6F46";
            }
            if (i.allegiance === 'Night’s Watch') {
              return "#363636";
            }
            if (i.allegiance === 'House Royce, Night’s Watch') {
              return "#D28C47";
            }
            if (i.allegiance === 'None') {
              return "#99BAC7";
            }
            if (i.allegiance === 'House Arryn') {
              return "#3183B4";
            }
            if (i.allegiance === 'Free Folk') {
              return "#AEE6E6";
            }
            if (i.allegiance === 'House Clegane') {
              return "#363636";
            }
            if (i.allegiance === 'Smallfolk') {
              return "#999999";
            }
            if (i.allegiance === 'House Egen, House Arryn') {
              return "FFFFFF";
            }
            if (i.allegiance === 'House Egen') {
              return "FFFFFF";
            }
            if (i.allegiance === 'House Targaryen') {
              return "#9A0400";
            }
            if (i.allegiance === 'House Baratheon of King’s Landing') {
              return "#FFD200";
            }
      })
      .attr("class","icon") /// GIVING A CLASS FOR WHEN YOU HOVER OVER THE ICONS
      .attr("stroke", "#5D6467") /// GIVING THE ICONS A BORDER & BORDER-WITDH
      .style("stroke-width", 1);

```

</details>


## Thursday
For today i tried adding a tooltip for the icons. With some help from the teacher and [this codepen](https://codepen.io/klaudij/pen/xxzqXVK) and trying out different variants from the code, i finally ended up with a tooltip that works!!! The only thing that needs to change is the styling, but that is for another day •̀.̫•́✧

<img width="1212" alt="Screenshot 2022-11-10 at 9 19 03 PM" src="https://user-images.githubusercontent.com/89772847/201197656-da28a74a-79eb-40b5-807e-394fff89dcee.png">



<details><summary>Open to see tooltip code</summary>

```   
       //Als je muis over een poppetje beweegt, maken we de
       //tooltip <div> zichtbaar en vullen deze met onze data
       //D3 geeft je twee parameters mee voor events, die we
       //hier e en i hebben genoemd. E bevat alle gegevens
       //die je in elk javascript event krijgt, i bevat de game of thrones data
       //die gekoppeld is aan dit element
      .on("mouseover", (e, i) => d3
        .select("#tooltip")
        .transition()
        .duration(175)
        .style("opacity", 1)
        .text(`Death #${i.order} ` + `${i.character_killed} ` + `Allegiance: ${i.allegiance} ` + `Where: ${i.location} ` + `When: season ${i.season}, episode ${i.episode} ` + `Killer: ${i.killer} ` + `Method: ${i.method} `)
      )
       //Als je muis beweegt over de poppetje passen we de positie
       //van de tooltip <div> aan. we halen er pixel vanaf want de tooltip moet boven het poppetje staan,
      .on("mousemove", (e) => d3
        .select("#tooltip")
        .style("left", (e.pageX - 200) + "px")
        .style("top", (e.pageY - 60) + "px")
      )
       //Als de muis weer buiten de poppetje beweegt, dan verbergen
       //we de tooltip <div> weer
      .on("mouseout", (e) => d3.select("#tooltip").style("opacity", 0));

```

</details>


I also added a sword svg with a fun animation.

<img width="271" alt="Screenshot 2022-11-10 at 8 49 51 PM" src="https://user-images.githubusercontent.com/89772847/201192321-d0dacb7b-a39b-4a48-a536-0e3ea2df1df8.png"><img width="271" alt="Screenshot 2022-11-10 at 8 49 45 PM" src="https://user-images.githubusercontent.com/89772847/201192315-6e6b373c-2e23-4357-aea3-77069724733e.png">


All credits to ---> https://codepen.io/hexagoncircle/pen/ExjwZZg?editors=1100 



## Friday
Today i was busy with upgrading my css animation for the title and changing color and background IMG of with javascript

<img width="260" alt="Screenshot 2022-11-10 at 8 49 45 PM" src="https://user-images.githubusercontent.com/89772847/201368907-d2887641-cb77-4dc2-b87b-cdaa447676ae.png"><img width="260" alt="Screenshot 2022-11-10 at 8 49 45 PM" src="https://user-images.githubusercontent.com/89772847/201368927-ff87bf80-473b-4a9d-ba6c-ddc68d96d7c6.png"><img width="285" alt="Screenshot 2022-11-10 at 8 49 45 PM" src="https://user-images.githubusercontent.com/89772847/201368943-6e9d4cbb-2fbc-4433-a7c2-ff76898b7be7.png">




<details><summary>Open to see code</summary>

```
function changeBgColor()	{
  const div = document.querySelector("body");
  const images = ["#565656", 
  "#e12812", 
  "#00173d", 
  "#ffe147", 
  "#000", 
  "#121745",
  "#050"];

  const bg = images[Math.floor(Math.random() * images.length)];

  div.style.backgroundColor = bg;

}

setInterval(changeBgColor, 4200)


function changeBg()	{
  const div = document.querySelector(".logo-background");
  const images = ["url('../images/arryn-logo.png')", 
  "url('../images/baratheon-logo.png')", 
  "url('../images/greyjoy-logo.png')", 
  "url('../images/lannister-logo.png')", 
  "url('../images/martell-logo.png')", 
  "url('../images/stark-logo.png')",
  "url('../images/targaryen-logo.png')",
  "url('../images/tully-logo.png')",
  "url('../images/tyrell-logo.png')"]; 

  const bg = images[Math.floor(Math.random() * images.length)];

  div.style.backgroundImage = bg;
}

setInterval(changeBg, 4200)

```

</details>

Sources that helped me:
- https://codepen.io/Funsella/pen/nEreQq
- https://www.youtube.com/watch?v=NTqmimXu1XM&ab_channel=OnlineTutorials
- https://codepen.io/daveredfern/pen/zBGBJV


Besides this, i also changed some class names, to make them make more sense and added all the colors for each allegiance + added the array that contains all deaths from season 1 to 8.

![Screenshot 2022-11-13 at 1 40 41 PM](https://user-images.githubusercontent.com/89772847/201522161-0283920f-189d-4632-9b6c-0317ede96d4e.png)


