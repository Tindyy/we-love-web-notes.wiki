[Cassie Evans ](https://www.cassie.codes/)

[GSAP demo](https://gsap.com/community/forums/topic/9002-read-this-first-how-to-create-a-codepen-demo/)

## Beyond Tweening

[GSAP](https://gsap.com/) is an animation library built for the web. 

GSAP [core overview](https://gsap.com/docs/v3/#:~:text=GSAP%20Overview&text=The%20Core%20contains%20everything%20you,only%20when%20you%20need%20them.)

GSAP is basically an animation toolbox, unless u dig around in the toolbox its tempting to just use what you know. 

example:[mouse follower demo](https://codepen.io/GreenSock/pen/WNNNBpo)
Tweens do quite a lot behind the scenes, using gsap u can bypass this and improves performance. 

### GSAP utils

Animating is mashing lots of numbers in different variation. Utils can improve your code. for example utils.random to randomize numbers.

`gsap.utils.random(-100,100);`
`gsap.utils.random(0,5,500);`
basically just make an array of what you want to randomize.
U can do it in a string as well (cassie's fav way to randomize).

map range is a good way to get the range of the screen -> responsive

If u want to go crazy with calculations use utils.pipe 

## Let the ease do the work

eases are the most important bit of animation.  
[ease visualizer](https://codepen.io/GreenSock/pen/WNNNBpo)

## other usefull stuff

matchMedia(): gsaps version of mediaqueries in css

`let mm = gsap.matchmedia(),
breakpoint = x;
// set up any number of arbitrarily-named conditions
// the function below will be called when any of them match
mm.add(
{
isDesktop:('min-width: {$breakpoint}px')
isMobile:('min-width: {$breakpoint-1}px')
}`

## Control
eg: 
play() pause() resume() reverse() restart()


## Helper functions

[Helper functions](https://gsap.com/docs/v3/HelperFunctions/) A helpfull one is a carousel for example. 

container animation, basically a scroll trigger within a scrolltrigger. 
U can animate things on motions paths as well




