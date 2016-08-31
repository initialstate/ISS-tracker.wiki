<img align="left" src="https://cloud.githubusercontent.com/assets/10930201/18146333/acb03e32-6f94-11e6-80e5-b5b4c465b452.png">
Another way to stream the International Space Station's location without any hardware is with [AWS Lambda](https://aws.amazon.com/lambda/) and JavaScript. Amazon's Lambda service provides a way to run code without servers or administration. It's a bit much for this application, but I wanted to show how to stream to Initial State inside of Lambda.

The basic process here is still the same: find the data -> scrape the data -> parse the data -> stream the data -> view the data.

Thanks to Nathan Bergey over at [Open Notify](http://open-notify.org/about.html) scraping and posting NASA's ISS information in a lovely JSON format, we can scrape that data ourselves for formatting and streaming to Initial State.

[<< Part 1: Running on a Personal Computer](Part-1.-Running-on-a-Personal-Computer) - [Part 2: Initial State >>](Part-2.-Initial-State)