## Monday
Today i tried adding the counter to how the number of deaths while scrolling.
On google i found the following codepen that helped me + help from the teacher : https://codepen.io/mikeK/pen/rNxRNJd

<details><summary>Open to see code</summary>

```
var startCount = 0,
    num = {var:startCount};

gsap.timeline({
    scrollTrigger: {
      trigger: "#numbers",
      pin: true,  
      start: "0px 68px", 
      end: function() {
        return document.querySelector('#section1').offsetHeight;
      },
      scrub: 1, 
      markers:true
      }
  })
  .to(num, {var: 6887, duration: 19, ease:"none", onUpdate:changeNumber})
  .to({}, {duration:1})

function changeNumber() {
  numbers.innerHTML = (num.var).toFixed();
}

```
</details>

## Tuesday

https://codepen.io/MathijsLemmers/pen/rNLyJQb

https://greensock.com/docs/v3/Plugins/ScrollTrigger/static.batch()


I tried adding the AOS library to my project but for some reason it doesn't work. So i'll be looking into this on another day.
source library: https://michalsnik.github.io/aos/