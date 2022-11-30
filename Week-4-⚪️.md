## Monday
In todays class we did a quick recap on CSS keyframes & transitions. We also got introduced to GreenSock and we got the time to pay with it with our SVG from week 1 ---->
https://codepen.io/klaudij/pen/ZERYbZy

<img width="324" alt="Screenshot 2022-11-30 at 10 44 48 AM" src="https://user-images.githubusercontent.com/89772847/204762485-53aec720-fb0a-4852-98ca-b642ee584124.png">

<br>

During class i also managed to fix the tooltip. Before i used the .text() function, but the problem was that it puts everything into a single line of text. Which is what i don't want. After some googling, i came across an example with a .html() function. (I sadly forgot to save the link ;( ) But thanks to this example i managed to figure out a solution which works for me !!

<img width="239" alt="Screenshot 2022-11-30 at 10 45 58 AM" src="https://user-images.githubusercontent.com/89772847/204762766-a05314b7-8db4-4480-945e-f16a19064e6a.png">


<details><summary>Open to see solution</summary>

`
.html("<p>Death #" + i.order +"</p> <h2>" + i.character_killed + "</h2><p><strong>Allegiance: </strong>" + i.allegiance + "</p> <p><strong>Where: </strong>" + i.location + "</p> <p><strong>When: </strong>season" + i.season + ", episode " + i.episode + "</p> <p><strong>Killer: </strong>" + i.killer + "</p> <p><strong>Method: </strong>" + i.method + "</p>")
`

</details>






## Tuesday
I started the day with watching the [Oh Snap! presentation](https://www.youtube.com/watch?v=34zcWFLCDIc&t=2678s&ab_channel=WebConferencesAmsterdam). Which was pretty interesting to watch. There are some features i would like to add to my own project, for example the Overscroll effect. My idea is to show the icons one by one on screen while you scroll and when the last death appears on screen thats when the Overscroll effect comes in play.

<img width="602" alt="Screenshot 2022-11-15 at 2 54 14 PM" src="https://user-images.githubusercontent.com/89772847/201936820-92398d63-0b98-4c44-99e3-869c1c0098a8.png">
<br>
<br>




After watching the presentation i added an extra graph to show who the deadliest killer(s) are. 
I also wanted to make the circles draggable but for some reason the function doesn't work like in the example.. ;(


![Screenshot 2022-11-15 at 2 09 45 PM](https://user-images.githubusercontent.com/89772847/201927899-84a42fd6-ed57-4f12-a8c5-e77220cf32ef.png) ![Screenshot 2022-11-15 at 2 09 52 PM](https://user-images.githubusercontent.com/89772847/201927916-70ed5994-f451-45a1-bc83-d184e54684ff.png)


<details><summary>Open to see code</summary>

```
// DATA
///Who has the most kills - by using D3
// Creating new data array with map function
const allKillers = d3.rollups(allDeathsArray, v => v.length, d => d.killer).map(i => {
  return {
    name: i[0],
    totalKills: i[1]
  }
})
// console.log(allKillers)


// set the dimensions and margins of the graph
var width = 550
var height = 550

// append the svg object to the body of the page
var svg = d3.select("#my_dataviz")
  .append("svg")
    .attr("width", 550)
    .attr("height", 550)


  // Size scale for countries
  var size = d3.scaleLinear()
    .domain([0, 1426])
    .range([7,60])  // circle will be between 7 and 55 px wide


    var color = d3.scaleOrdinal()
    .domain([0, 1426])
    .range(d3.schemeSet2);


  // Initialize the circle: all located at the center of the svg area
  var node = svg.append("g")
    .selectAll("circle")
    .data(allKillers)
    .enter()
    .append("circle")
      .attr("class", "node")
      .attr("r", function(d){ return size(d.totalKills)})
      .attr("cx", width / 2)
      .attr("cy", height / 2)
      .style("fill", function(d){ return color(d.totalKills)})
      .style("fill-opacity", 0.8)
      .attr("stroke", "black")
      .style("stroke-width", 1)
      .on("mouseover", (e, i) =>  
      d3.select("#tooltip1")
      .html("<p><u>" + i.name +"</u></p>" + "<p>" + i.totalKills + " kills</p>")
      .transition()
      .duration(175)
      .style("opacity", 1)
    )
    .on("mousemove", (e) => 
       d3.select("#tooltip1")
      .style("left", (e.pageX - 70) + "px")
      .style("top", (e.pageY - 80) + "px")
    )
    .on("mouseout", (e) =>  d3.select("#tooltip1").style("opacity", 0));
    // .call(d3.drag() // call specific function when circle is dragged
    // .on("start", dragstarted)
    // .on("drag", dragged)
    // .on("end", dragended));




  // Features of the forces applied to the nodes:
  var simulation = d3.forceSimulation()
      .force("center", d3.forceCenter().x(width / 2).y(height / 2)) // Attraction to the center of the svg area
      .force("charge", d3.forceManyBody().strength(1)) // Nodes are attracted one each other of value is > 0
      .force("collide", d3.forceCollide().strength(.1).radius(function(d){ return (size(d.totalKills)+6) }).iterations(5)) // Force that avoids circle overlapping

  // Apply these forces to the nodes and update their positions.
  // Once the force algorithm is happy with positions ('alpha' value is low enough), simulations will stop.
  simulation
      .nodes(allKillers)
      .on("tick", function(d){
        node
            .attr("cx", function(d){ return d.x; })
            .attr("cy", function(d){ return d.y; })
      });


//  // What happens when a circle is dragged?
//  function dragstarted(d) {
//   if (!d3.event.active) simulation.alphaTarget(.03).restart();
//   d.fx = d.x;
//   d.fy = d.y;
// }
// function dragged(d) {
//   d.fx = d3.event.x;
//   d.fy = d3.event.y;
// }
// function dragended(d) {
//   if (!d3.event.active) simulation.alphaTarget(.03);
//   d.fx = null;
//   d.fy = null;
// }

```

</details>

source that helped me build it: https://d3-graph-gallery.com/graph/circularpacking_template.html


Besides the graph i also worked on the hierarchy of my HTML & SCSS and started looking into how i could make the icons appear on screen when scrolling one by one + a counter on top which shows the death count.

- https://codepen.io/GreenSock/pen/gOabMXv




## Wednesday
Today we had a guest  lecture from Laura Verkade from NPOop3. 

I also fixed the drag function for the extra graph. The problem was that i used the source code from an older version of D3... (T_T). The only thing i want to work on it for now is that the cicrles dont get dragged beyond the frame and color coding based on allegiance.
<img width="753" alt="Screenshot 2022-11-16 at 5 27 34 PM" src="https://user-images.githubusercontent.com/89772847/202237320-8596ecfc-1785-4589-863d-e02714bd4222.png">



As for my icons, Robert helped me with an animation example (https://codepen.io/klaudij/pen/XWYemjG), so for now i need to make it work on my project which im going to do tomorrow ( ͡° ͜ʖ ͡°)



## Thursday

Today i worked on one of the issues for the extra graph, where the circles are permitted for going beyond the frame. I found an example that worked for me ---> https://observablehq.com/@d3/hello-d3-drag?collection=@d3/d3-drag

```
  function dragged(event, d) {
    // d.fx = event.x;
    // d.fy = event.y;

    // THE CODE I ADDED
    d.fx = Math.max(0, Math.min(width, event.x));
    d.fy = Math.max(0, Math.min(height, event.y));
  }
```


After that i started 


```
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.11.3/gsap.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.11.3/ScrollTrigger.min.js"></script>
```
<br> 

I also experimenten with the scrollTrigger and watched the explanation video on greensock ---> https://greensock.com/scrolltrigger/
While watching, i tried to add the examples that are being shown in the video to my project and see if i could play around with it and make it work for me.

What i tried and wanted to do is to make the death-counter and the icons pop on screen when the titel is out of the screen. 

<img width="753" alt="Screenshot 2022-11-16 at 5 27 34 PM" src="https://user-images.githubusercontent.com/89772847/202458830-fb495a2d-2031-4f0e-8024-e0cea8c7b2ed.png">

(For downloading GreenSock to my project i used the CDN version, for some reason the NPM install doesnt work ;(. )

<details><summary>Open to see gsap. code</summary>

```
  gsap.from('.oneDeathHover', {
        scrollTrigger : { // ScrollTrigger function
          trigger: ".allDeaths", /// Here i want the scroll to be triggered on the SVG
          start:"100px 40%", // Positioning for when the scoll trigger should start
          end: "bottom 300px",// Positioning for when the scoll trigger should end
          // pin: ".death-counter",  /// Tried pinning down the death-counter, but it doesn't work ;( 
          markers: true, /// only during development!
          scrub: .4, /// Locks the animation to scroll. 
          toggleActions:"restart pause pause pause" /// 1. When entering the screen 2. Forward passed the end point 3. For when scrolling back after 2 4. when scrolling all the way back pass the start.
      
        }, /// Animation that plays for each icon when it appears on screen
        y: -50,
        display: 'none',
        stagger: 0.25,
        duration: .25
  });

```

</details>



 