Welcome to the hacking-the-browser wiki!

The class syllabus is [here](https://docs.google.com/document/d/15QEz6XuBHtovRFi72pOcDhFxww4eOPiJOZ7dDO9WXkE/edit).

# Table of Contents

  * [Week 1](#week-1)
  * [Week 2](#week-2)
  * [Week 3](#week-3)

## Week 1

  * [Slides](https://docs.google.com/presentation/d/17Uk6TpsvWQGWp7UlQnxSXmnQVbrPqRzOBmerwcHlBxw/edit#slide=id.p)

## Week 1 Homework

  1. Create a “responsive” web page or codepen that responds to some unexpected aspect of the browsing experience. You can build on one of the demos we worked on in class (battery, geolocation, motion/orientation), or come up with something else. Possible examples are a page whose display changes based on battery level, or distance moved since opening the page, or proximity to some physical location, or when tilted totally on its side. Be ready to share your work. Since not all sites will be viewable live in class (if they involve time or location change, e.g.), **include screenshots** of your site in different scenarios.
  2. Find an existing site to share. Something that pushes the boundaries of the web, in your opinion. We will look at a few of these in class.

Please add your name and a link to your homework below:

  * Cory: [link to my site](http://link-goes-here), [link to a site that pushes the boundaries of the web](http://link-goes-here) (<-- copy and paste this line and change the information to match your name/links)

  * Brett: [Font Vs Battery](http://www.brettstiller.com/itpblog/rrexa66zhctvz6f6nb2eo9u0wrogze), [Google 360 Performing Arts](https://performingarts.withgoogle.com/en_us)

  * Joakim: [My site: Distance based - Counting calories](http://codepen.io/JoakimQuach/debug/GoxPER), [My site: Hidden Image - Works on phone](http://codepen.io/JoakimQuach/debug/BjrpvB), [link to a site that pushes the boundaries of the web](http://kickassapp.com/) 
  * Yining: [My site: What to Eat Today? Shake your phone!](http://1023.io/blog/post_id-3), Websites that brings businesses and consumers together: Airbnb, Seamless, [Alibaba](http://www.alibaba.com/) 

  * Chino: [extreme zoom](http://itp.chino.kim/2016/02/01/extreme-zoom/), [shodan.io](https://www.shodan.io/)

  * Pierre [life-support](http://pierredepaz.net/life-support/index.html), [not technically a site, but definitely pushes the boundaries](https://gist.github.com/ladace/5df35b4a34ea233d26bf)
  * Chanwook [Look At Me](http://chanwookmin.com/blog/?page_id=755), [link to a site that pushes the boundaries of the web]

  * Songee: [So sad](http://link-goes-here), [Nightwalk in Marseille](https://nightwalk.withgoogle.com/en/home)
  
  * Thea: https://codepen.io/thearae/pen/wMxGJz?editors=0011, http://www.unnumberedsparks.com/

  * Melanie [SKY VIEW](http://artdelicorp.com/skyview/), [Blog Post](http://www.artdelicorp.com/2016/02/04/sky-view/), [Reskinning Reddit](https://pcottle.github.io/MSOutlookit/), [Directions to Last Visitor](http://directionstolastvisitor.com/)

* Marc [marcbot](https://twitter.com/marcabbeybot) - tweet location when phones battery is going to die

* Manxue: [Weather Radio](http://www.manxuew.com/blog/2016/1/31/week1-hacking-the-browser), [Deja Vu](https://kamra.invisi-dir.com/)

* Nikolaj [Finish up your tabs!](http://nikolajspetersen.github.io/finishyourarticles/) - Speedreads your opened articles in a pace that matches the battery's lifetime. An example of a browser behavior you would not expect  http://a-way-to-go.com/

## Week 2

  * [Slides](https://docs.google.com/presentation/d/1OUwx_a3qknRYj5tQo-1qSPHF6dmDQAWoeywttNR3bo4/edit)

## Week 2 Homework

  1. Make a bookmarklet that works against the user. It might make links harder to see/click (change color, move them around), remove form elements, put image/div on top of page, etc, make it less informative/useful. Interpret this how you like. It can be a bookmarklet that works generically on (most) sites, or one that is tailored for a specific site.
  2. Find an interesting bookmarklet in the wild. Reverse-engineer it (see earlier slide about this) and be ready to explain how it works (as well as you can).

Add a link to your homework below:

  * Cory: [link to my bookmarklet](http://link-goes-here) (include screenshots and/or notes about how it works), [link to an interesting bookmark in the wild](http://link-goes-here) (<-- copy and paste this line and change the information to match your name/links)

  * Chino: [D-pad](javascript:void function()%7Bfunction o()%7B%24("body").css("overflow","hidden")%7Dvar n%3Ddocument.createElement("script")%3Bn.onload%3Do,n.setAttribute("src","https://ajax.googleapis.com/ajax/libs/jquery/2.2.0/jquery.min.js"),document.body.appendChild(n),window.open("","myWindow","width%3D100, height%3D100").document.write("<div><button onclick%3D%27window.opener.scrollBy(0,-100)%27>up</button></div><div><button onclick%3D%27window.opener.scrollBy(-100,0)%27>left</button><button onclick%3D%27window.opener.scrollBy(100,0)%27>right</button></div><div><button onclick%3D%27window.opener.scrollBy(0,100)%27>down</button></div>")%7D()%3B
), [PrintWhatYouLike](http://www.printwhatyoulike.com/bookmarklet)

## Week 3