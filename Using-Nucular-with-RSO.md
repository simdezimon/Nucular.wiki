
Since Nucular shares uranium ore with Mopower, RSO will create uranium deposits on the map.
If you want a more balanced distribution (and some ore in the starting area), you can use this config:

Edit the file [rso-mod]/resourceconfigs/mopower.lua and change it the code below. 

You might have to unpack the mod file to do that.

    function fillMopowerConfig()
    
      config["uranium-ore"] = {
        type="resource-ore",
    
        allotment=30,
        spawns_per_region={min=1, max=1},
        richness=1000,
        size={min=10, max=12},
        min_amount = 125,
        starting={richness=400, size=8, probability=1},
    
        multi_resource_chance=0.30,
        multi_resource={
          ["copper-ore"] = 3,
          ["iron-ore"] = 3,
          ["coal"] = 6,
          ["stone"] = 6,
          ["uranium-ore"] = 3,
        }
      }
    
      config["iron-ore"].multi_resource["uranium-ore"] = 2
      config["copper-ore"].multi_resource["uranium-ore"] = 2
      config["coal"].multi_resource["uranium-ore"] = 2
      config["stone"].multi_resource["uranium-ore"] = 2
    end
