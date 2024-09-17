_**Traceroute Analysis<br><br>**_
_Use [traceroute](https://www.digitalocean.com/community/tutorials/how-to-use-traceroute-and-mtr-to-diagnose-network-issues) to explore the paths of your network transactions (here’s an [additional introduction](https://www.cloudns.net/blog/traceroute-command-tracert/) to traceroute).  Try to get a sense of where the routers and servers on which you rely are physically located, and what networks they traverse._

_Start by tracing a few of the sites that you visit regularly:  Facebook, gmail, bank, school, Zoom, etc. Trace your last few online purchases or meetings. Alternately, download your browsing history from Google (if you use Chrome) from [takeout.google.com](https://takeout.google.com/).  You’re not recording the activities, you’re collecting data about the paths over which those activities occurred, after the fact._

_Use the various command line tools we cover to extract the ten or twenty domains you visit the most. Then traceroute each one to see what common hosts and autonomous systems (AS) your traffic goes through. You can look up AS registrants on [ARIN.net](https://whois.arin.net/ui/) or any of the other [Regional Internet Registries](https://www.iana.org/numbers) (RIRs)._

_Trace the paths from all of the locations you regularly connect from: home, school, any public places from which you connect. You can even trace from and to your mobile phone, if you know its IP address.  Save the traces in files, and make maps of the routes. Summarize the most common network providers in your activities.  Identify who the major network providers are in your life. Figure out whose hands the data about your life goes through on a regular basis. Look for patterns from your network-browsing habits through analysis and graphing of your network traces._

_See if you can figure out where your most common sites are using IP geolocation.  Use a site like [ipinfo.io](https://ipinfo.io/) to make a list of where those IPs are located. [Make a map](https://stefansundin.github.io/traceroute-mapper/) of  your results. How accurate do you think this map is, geographically? You might try a few different geoIP solutions to find where each IP address is located, and see how the results differ:_

_[Maxmind](https://www.maxmind.com/en/geoip2-services-and-databases)_<br>
_[IP2Location](https://www.ip2location.com/)_<br>
_[IPdata.co](https://ipdata.co/)_<br>
_[WhatismyIP.com](https://www.whatismyip.com/)_<br>
_[IPstack.com](https://ipstack.com/)_<br>

_Feel free to obfuscate the endpoints if you don’t want us to know what sites you visit. Write a summary of your work and findings on your blog. We’ll compare notes on each others traces in class._


***

**Finding my browsing history**

~First issue is that I'm using this browser called ARC it's an amazing browser it does so much, BUT it doesn't have a function for me to download my browsing history. I'm just going to have to do this assignment another way then. I'll try my best to take note of the websites I visit over the weekend and then I will traceroute them.~

Jasmine uses the same browser and she found a way to find the history deep in the library files, the next thing is that it's in sqlite3 and I'm not familiar with that so I will be using some LLM assistance and googling to find the right commands to find the information needed. Not too surprised about my search history it's mainly email, chat messaging platforms and social media, spotify and github(for some reason).

Did a quick look through my history and it might've been because of the way the browser handles pinned tabs or something but the bulk of my top 20 domains were my pinned tabs or domains adjecent to that. It was my messaging sites (telegram and whatsapp, and the pages associated with those, various different chats), productivity sites (gmail and google calendar), and social/entertainment sites (spotify and instagram) and also github just cause I've been using it alot.


**Tracerouting the domains**

