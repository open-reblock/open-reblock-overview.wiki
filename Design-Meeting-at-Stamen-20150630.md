The whole team got together today at Stamen to discuss the project, and especially to scope out the remaining three weeks that Carlos, Elleana, and Peng have to work on the backend system and elements of the frontend that they can stub out.

The main theme of the session was about ensuring that the people who use the system feel a sense of ownership over the results of the algorithm, rather than seeing the reblockification as some sort of artificially imposed optimization from distant scientists.

Fundamentally, that means giving them control over various pieces of the system, while maintaining the core value of the algorithm.

Here's the whiteboard from the first hour or so of the meeting, when we hammered out concrete features to build:
![notes about key features](https://raw.githubusercontent.com/open-reblock/open-reblock-overview/master/images/openreblock-feature-brainstorm.jpg)

## The biggest payoff and hardest thing
The hardest thing, but also the biggest payoff, is to allow people to select, in the browser, which edges they want to declare **barriers**, which prevents them from being turned into paths. Key community centers, places of worship, or the homes of wealthy/powerful people are examples of items that might get such special treatment.

Making this work will involve a bit of work from all parties:
* Christa will modify her code to accept geojson in addition to shapefiles
* Carlos, Elleana, and Peng will modify their code to explode the original shapefile into edges (each as their own feature in the geojson file) so that users can select edges and thereby tag them as barriers. Then they'll run the code based on the modified geojson. Seth suggests http://GeoJSON.io for editing geojson in the browser.
* Stamen will plan on building a clear interface for selecting / deselecting edges and explaining what the impact of that might be.

## Other key backend tasks
* Calculate and return some "headline numbers" to give some sense of the value of the reblock. These include the **length of paths** (in meters) and the **total area** of all parcels (in square meters).
* Add a description field so that people can write more details about the area or the goal of running the reblock.
* Allow granular setting of privacy for individual reblocks: for the whole reblock record, the username, the location, and the description. Only public records, and public elements of those records, will be shown publicly in the frontend.
* Allow users to delete their data.

## Other key frontend tasks
* Allow users to manually select the **path width** to display on the map (changing the display of the lines)
* Calculate the **area of the paths** on the fly by multiplying the selected path width by the provided length. Then divide by total area to get a **minimum percentage of the area needed for infrastructure**.
* Make sure to display only public information
* Print css to allow for easy printing of reblocks for hanging up at meetings, saving as PDFs, etc.