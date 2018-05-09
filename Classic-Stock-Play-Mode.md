Classic Stock is a Play Mode inspired by the [resource system proposed by NovaSilisko and HarvestR](http://i.imgur.com/08hdJyj.png) for KSP 0.19, and which uses a new and minimal set of mine-able resources:
* [Original Classic Stock resource flowchart](https://github.com/Angel-125/Pathfinder/wiki/ClassicStockResourceFlow.png)  
As a niche mod, it enables many things that the Community Resource Pack does but with a working asteroid scanning function and without needing to provide a very lengthy resource library that usually goes over 50% unused at a given time by most players.
* **New Classic Stock resource flowchart**
![Flowchart update for Pathfinder v1.25 and later](https://i.imgur.com/lSSljoy.png)
Each template switches over to use the resources in their converters. Below is the complete list with the exception of converters created to support 3rd party mods.
![](https://github.com/Angel-125/Pathfinder/wiki/BrewWorksFlow.png)
![](https://github.com/Angel-125/Pathfinder/wiki/ClaimjumperFlow.png)
![](https://github.com/Angel-125/Pathfinder/wiki/GasDynamicsLabFlow.png)
![](https://github.com/Angel-125/Pathfinder/wiki/GeoLabFlow.png)
![](https://github.com/Angel-125/Pathfinder/wiki/HotSpringsFlow.png)
![](https://github.com/Angel-125/Pathfinder/wiki/HotMetalFlow.png)
![](https://github.com/Angel-125/Pathfinder/wiki/NukeWorksFlow.png)
![](https://github.com/Angel-125/Pathfinder/wiki/OPALFlow.png)
![](https://github.com/Angel-125/Pathfinder/wiki/SolarFlareFlow.png)
![](https://github.com/Angel-125/Pathfinder/wiki/SunburnFlow.png)
![](https://github.com/Angel-125/Pathfinder/wiki/WatneyFlow.png)
# Designer's Notes  
Creating this resource system was an interesting challenge. If you look at the image by NovaSilisko and HarvestR, you can pull Propellium and Oxium straight from the ground, and from Eve's oceans, and they're made by splitting water. I couldn't wrap my brain around that; we know that hydrogen and oxygen form water, so how do you pull hydrogen and oxygen directly from the ground?  

Sure, some compounds have hydrogen and oxygen from them, but the diagram is essentially treating Propellium as an analog to hydrogen, and Oxium as an analog for oxygen. Plus, the diagram shows how Propellium and Oxium feed directly into LiquidFuel and Oxidizer. But the other problem is that even when liquified, the density of LH2 and LOX don't match stock density for LiquidFuel and Oxidizer- both are much heavier than their real-world counterparts. 

That's when it hit me: don't pull Propellium and Oxium from the ground, and to account for the mass differences, add something to the conversion process between Propellium/Oxium and LiquidFuel/Oxidizer. Hence, Minerite and Nitronite are added to the fuel mix to make up the mass difference, and you get Propellium/Oxium from GrayWater.  

Eve's oceans was another tricky one, but I solved it by creating Explodium, a solution of Water and Blutonium- not unlike the solution you need for a nuclear salt water rocket! I figure Eve's oceans also have some carbon boride mixed into the ocean to inhibit neutrons, less the entire planet explode in a thermonuclear explosion. And with Explodium separating into Water/Blutonium, I can keep to the spirit of NovaSilisko's and HarvestR's vision. Plus, now I have a new fuel source for a new nuclear engine! :)