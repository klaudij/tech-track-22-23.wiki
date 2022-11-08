  ### Monday
In today's class we started the introduction with D3. With the information from the slides and some example codes from the teacher i made a little graph from my Game Of Thrones data. In the graph you can see the total deaths from different allegiance in season 1. ---> https://codepen.io/klaudij/pen/MWXbWNX?editors=1111
  

  ### Tuesday
During the freeCodeCamp exercises i made the following graphs
- Bar Chart
 
<img width="311" alt="Screenshot 2022-11-08 at 1 17 35 PM" src="https://user-images.githubusercontent.com/89772847/200561937-9154254b-5f73-4326-a9da-c178836c3d23.png">

<details> <summary> Open to see the code </summary
```
<style>
  .bar:hover {
    fill: brown;
  }
</style>
<body>
  <script>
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

  </script>
</body>

```

</details

meanwhile i have also used D3 in my own project. 
