![pythonlogo](https://www.python.org/static/community_logos/python-logo-master-v3-TM.png)

The first way I'm going to discuss streaming the International Space Station's location is via Python. In my case, I set this code up to run on my [Raspberry Pi Zero](https://www.raspberrypi.org/products/pi-zero/) (the same Pi Zero that I have tracking [who's at the office](https://github.com/initialstate/pi-sensor-free-presence-detector/wiki).

No matter how you're streaming the data, the basic process is the same: find the data -> scrape the data -> parse the data -> stream the data -> view the data.

We found the data because Nathan Bergey over at [Open Notify](http://open-notify.org/about.html) scrapes NASA's ISS information and posts it in a lovely JSON format. We then scrape that data ourselves for formatting and streaming to Initial State.

[<< Introduction](Home) - [Part 1: Initial State >>](Part-1.-Initial-State)