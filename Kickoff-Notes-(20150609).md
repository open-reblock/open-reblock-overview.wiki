# Initial Questions
* test Shapefiles, with both variable numbers of features and forms that aren’t network-able
* look under the hood
* what we understand
* uncontinuous internet
* look to how FieldPapers works with url queuing (same result URL, different display depending on processing status)

# Assumptions
* Input Shapefile is in a projection where units are meters (???)
* Input Shapefile contains polygons.
* Output GeoJSON will be in the same coordinate system as the input (without projection information, this could be an unknown coordinate system).

# Use Cases
* Communities and community groups
* Visual to the point that community can talk around it
* The users who provide the shapefiles to process will have enough tech skills to use shapefiles out the other side.
* But many people who could look at the results of the process will have internet access, and probably a Facebook account, but little else. So providing easy to use visuals (as tiled map or static map TBD) is important. tiled maps will allow more interactivity (obviously) but are less tolerant of intermittent internet connections.

# Visualizations / Ideas for Processing Time:
Thinking Machine by Marius Watz
algorithmic decision-making process
look at Christa’s code for that -- she has a "show intermediate" option that will render 100 intermediate maps

# Initial system design
![System diagram, front and back end](https://raw.githubusercontent.com/open-reblock/open-reblock-overview/bbae8bfd04bdad74b57f2eab2de53abf5f32e70f/images/OpenReblockSystemDesign.png)

Find the editable [gDocs Drawing here](https://docs.google.com/drawings/d/1-bPMpjEpl79b-TSEg-5nwv9F_-5VciqAoB1j2tLBftQ/edit).