##Status
>**20.08.2016** - Things are looking better. After a drive (where I was the passenger) I got to see the app in action, and it worked (more or less..). I figured out I needed to push the "keep the screen on"-todo a bit higher, even just to test the app, so that's implemented now. Also changed the way the app actually filters the results (although it kind of looks like the results from the API have improved!). Next up is creating a log-file (for when I do the in-field testing).

>**18.08.2016** - I have just pushed an update containing some cacheing, and can see from the output that this is a more stress-friendly approach to the REST Api. That said, I still think I need to re-think how I choose what object to use from the list i get using the road-reference...

>**16.08.2016** - Trying to add caching and only call the API when necessary, but it looks like the servers are down? (The remote server returned an error: (503) Service Unavailable.). Also cannot access https://www.vegvesen.no/nvdb/api. I'll wait till tomorrow before I do anything else.. Committing my code for the evening.

>**16.08.2016** - So... Testing the app made me realize that this ain't exactly going to work as well as I hoped.. I need to add some caching to begin with, testing to see each time the gps gets a new location if the location is still within the same object's geometry (linestring). Only when the gps location is outside the linestring the app should do a call to get a new object.

>**13.08.2016** - It looks like I'm getting the correct data based on setting the gps on my android emulator to different spots around where I live where I know what speedlimit it is. Need to take it out for a spin to see if it updates correctly.

>**12.08.2016** - Currently working on a poc to see if this is even possible. Having a question going on Stackoverflow: http://stackoverflow.com/questions/38906684/api-request-fails-in-application-but-works-in-browser

