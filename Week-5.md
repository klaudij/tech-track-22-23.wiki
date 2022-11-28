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
Today i've been working on refining the death-counter and a smooth fade-up for the second graph. When you scroll, the second graph should fade-up on the screen just when the death-counter & icons are out of viewport.

sources that helped me today:
- https://codepen.io/MathijsLemmers/pen/rNLyJQb
- https://greensock.com/docs/v3/Plugins/ScrollTrigger/static.batch()
- https://greensock.com/cheatsheet/
- https://greensock.com/forums/topic/25337-toggleclass-on-elements-entering-viewport-with-scrolltrigger/
- https://developer.mozilla.org/en-US/docs/Web/CSS/backdrop-filter
- https://ihatetomatoes.net/scrolltrigger-tutorial-toggleactions-toggleclass/#how-to-use-scrolltrigger-toggle-actions


<br>
I also tried adding the AOS library to my project but for some reason it doesn't work. So i'll be looking into this on another day.

source library: https://michalsnik.github.io/aos/



## Wednesday
Today i continued working on my death-counter and the icons. It stopped working and i had no idea why.. But i managed to repair/fix it by changing the start position from `start: "0px 68px", ` to `start: function() {return document.querySelector('.allDeaths').offsetwidth;},`
And tweaking the start position for the icons.

After this i worked on the css animation i made for the titel etc. The animation were glitching and not working properly so i have been trying to tweak the code a bit, but it was not working how i wanted it to.. So googling for an alternative library and i have found one! [Animate.css](https://animate.style/#documentation). i tried it first out by using CDN. After everything worked how i wanted i installed it with NPM

`$ npm install animate.css --save`


Sources i used today:
- https://greensock.com/forums/topic/34061-stumped-pin-section-throws-off-scrolltrigger-start-positions-for-other-elements/
- https://greensock.com/forums/topic/31823-start-positions-for-animations-are-off-due-to-pinned-element/
- https://greensock.com/cheatsheet/
- https://animate.style/#documentation

## Thursday
Today i didn't do anything major. just changing the animation on some places. For example the title.

How it looked before:

<img width="374" alt="Screenshot 2022-11-24 at 1 29 13 PM" src="https://user-images.githubusercontent.com/89772847/203785065-e574ac2d-02b6-4002-be1d-238d6485dc52.png">

How it looks now:

<img width="396" alt="Screenshot 2022-11-24 at 1 29 40 PM" src="https://user-images.githubusercontent.com/89772847/203785129-fc6447c7-6601-4263-bec6-0d3432d9a4d6.png">


The sword has a floating animation. Everytime the sword hits the 'ground', the background color and logo change. For now it looks okay, but i may change it later..

Source for the floating animation: https://codepen.io/itslit/pen/brzGYo

I also started looking into LottieFiles and started playing with some of their animations

<img width="381" alt="Screenshot 2022-11-24 at 1 52 09 PM" src="https://user-images.githubusercontent.com/89772847/203789069-041a4ed1-ddbb-4c20-ac7b-c3b0f709272b.png">


source: https://lottiefiles.com/19799-sword

## Friday

During class we had a workshop on how to deploy our site, using [Netlify](https://www.netlify.com/), [Vercel](https://vercel.com/) and github actions.

I tried deploying my site using Vercel but got some errors :( 
But with some help, we fixed it by
adding a new vite.config.js file with the following code:

```
import { defineConfig } from 'vite'

export default defineConfig({
  base: "./"
})
```
for the other error. I put an `await` outside of an async, and that's what caused the error. So we put everything `async function()` for it to work.




## Saturday
I added extra graphs to show the total deaths for each season. 

<img width="325" alt="Screenshot 2022-11-26 at 3 03 39 PM" src="https://user-images.githubusercontent.com/89772847/204092743-f71081d5-6b95-47d9-b83a-4828c44d29b2.png">

<img width="361" alt="Screenshot 2022-11-26 at 3 04 15 PM" src="https://user-images.githubusercontent.com/89772847/204092747-3531c269-9866-4104-9b2b-7ca3f086160c.png">



This is a proof of concept and can be found with the following link: https://codepen.io/klaudij/pen/xxzzGmZ?editors=1111
