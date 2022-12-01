## Monday


Last week i noticed that the background images disappeared on the live version and in the console there were some errors because it couldn't find the images. The images were also not added into the dist folder. 
I tried using css animation for changing the background images instead of using javascript and it worked on the live website. So i decided to use css animation for changing the bg-images and the bg-color.


For the second graph i wanted the colors to match their allegiance. But in my data, the killers aren't assigned to an allegiance so i had to do this manually with a function 
`.style("fill", killerFill)`. In this case `killerFill()` is the function where i assign the colors based on the allegiance.

<img width="555" alt="Screenshot 2022-11-28 at 3 38 30 PM" src="https://user-images.githubusercontent.com/89772847/204304873-1e5b7f41-dc26-4c61-a66f-24638d2d3949.png">


## Tuesday
Today i worked on my read.me (An instructions to download, run and deploy my application.)

## Wednesday
Today i worked on my Wiki, making sure everything is complete etc.

I ended up removing the sword svg because it my the site a little buggy when you reload.

sword svg:

<img width="91" alt="Screenshot 2022-11-30 at 11 30 05 AM" src="https://user-images.githubusercontent.com/89772847/204773083-a7cd92a0-3b52-4ca3-9141-3fb18526c338.png">


Also added a scroll down hint, just in case people don't know what to do.

<img width="183" alt="Screenshot 2022-11-30 at 3 19 04 PM" src="https://user-images.githubusercontent.com/89772847/204819796-4a11d172-fda8-4c96-b73a-300d0219c78a.png">


I've also changed the death-counter. Previously the numbers only showed up while scrolling, but i've found a small mistakes which was the reason for this. It was a really stupid one, i accidentally gave the death counter a class (which was also used by another div) and somehow this was the reason for a bug💀

<img width="348" alt="Screenshot 2022-11-30 at 3 19 15 PM" src="https://user-images.githubusercontent.com/89772847/204819905-c3db09a7-a169-4b94-a16b-025afe052c24.png">

and I have changed the code for when the second graph shows up on screen. The first code (in red background) is more for when you have multiple elements with the same gsap animation. 

<img width="636" alt="Screenshot 2022-11-30 at 4 30 37 PM" src="https://user-images.githubusercontent.com/89772847/204839821-f0085fd2-89fd-4254-baa3-adf6f5cbddce.png">


## Thursday
Today i finished my project, some finishing touches and making sure everything worked as it should. And finished my reflection !

