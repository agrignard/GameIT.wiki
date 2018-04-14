#Run

0. Install all the library needed and have 3 projectors (you need to have projector 1 set to screen 1, projector to sceeen 2 and projector 3 to screen 3 (should works both for windows and mac)
1. Open (```PhysicalTable.pde```) 
2. press k to load the keystone mode
3. once the keystone is done press S to save it (L to load)
# Installation

## Libraries
```import deadpixel.keystone.*;``` (from Processing Import Library - > add library ... -> type "keystone" and install

```import ai.pathfinder.*;``` download ai_path.zip from  [pathfinder](http://www.robotacid.com/PBeta/AILibrary/Pathfinder/index.html) 

To add the library to your project, put the unzipped folder ai_path into the folder processing-###/libraries/
Next time you start Processing you should have a menu option of Sketch > Import Library > ai.pathfinder
Click on that option to add the code: import ai.pathfinder.*;

# Classes
* Physical Table: Main
* Drawer: Handle the keystoning and the multi projection (```nbProjector=3```)
* RoadNetwork: Read a geojson file and create a road network 
