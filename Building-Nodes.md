
### Adobe: 
Sand and Clay mixture with Straw to build houses or walls.
Used from historical times, one of the first bricks 
invented. I have to improve this texture, it is ugly :P

     CRAFT -> 4
     [Sand] [Sand]
     [Clay Lump] [Straw]


### Basalt:
A darken version of the default Stone
  
     COOKING
     [Basalt Rubble]


### Basalt Rubble:
A darken version of the default Cobble.
  
     CRAFT -> 4
     [Cobble] [Cobble]
     [Coal Lump] [Coal Lump]


### Chalk:
A soft, white and porous sedimentary rock. It becomes
Chalk Powder when dug. Can't be craft, only found as stratum.


### Chalk Powder:
Pile of chalk from digging Chalk stones. Can
be used to prepare plaster. See Cobblestone with Plaster.


### Cobblestone with Plaster:
Cobbles where has been applied a
layer of white plaster.
When dug it lost the plaster layer!

     CRAFT -> 2
     [Cobblestone] [Chalk Powder]
     [Cobblestone] [Chalk Powder]


### Dark Dirt: 
A darken version of the Dirt where the grass doesn't
grown, perfect for create a path in a forest. I was using
Gravel, but the noise walking was annoying to me (like
walking over iron coal with the nude feet :P), for this I
created this node.

     CRAFT -> 4
     [Dirt] [Dirt]
     [Gravel] [Gravel]


### Desert Iron Ore:
I know that others MODs add ores to the 
Desert Stones, mine also does it, but just Iron, I supposed
the red color is because of the iron, so it goes with more
high probability than regular Stones and it doesn't add
Coal to them. It will not be a lot so you can keep it with
another MOD that does the same or just comment the lines that
does it.


### Dry Leaves:
Just a cube of Leaves toasted :P Well I found the
Leaves are not useful so I thought to turn them into Straw, ok
it is not the same, but well, why not? Just dry them in a
Furnace and then put together to create the Straw

     COOKING
     [Leaves]


### Gneiss:
High grade metamorphic rock formed from Schist, very
common, and used in construction. It sometimes brakes in
Gneiss Rubble when being dug.

     COOKING
     [Schist]


### Gneiss Rubble:
Cobble version of the gneiss.
  
     From dig gneiss


### Mud:
Mixture of water and some combination of soil, silt, and
clay. Used for build houses, specially in desert regions.
It brakes in 4 Mud Lumps when dug.

     CRAFT -> 3
     [Dirt] [Dirt]
     [Clay Lump] [Silt Lump]

     CRAFT -> 1
     [Mud Lump] [Mud Lump]
     [Mud Lump] [Mud Lump]


### Old Red Sandstone:
A light red sandstone, in fact it's
sandstone with iron that gives it this color.

     CRAFT -> 4
     [Sandstone] [Sandstone]
     [Iron Lump] [Sandstone]

     COOKING
     [Old Red Sandstone Rubble]


### Old Red Sandstone Rubble:
Cobbles of Old Red Sandstone.
  
     CRAFT -> 4
     [Sandstone] [Sandstone]
     [Iron Lump] [Sandstone]


### Reinforced Cobble:
Brick with crossed wooden.
  
     CRAFT -> 1
     [Stick] [] [Stick]
     [] [Cobble] []
     [Stick] [] [Stick]


### Schist:
Medium grade metamorphic rock from Slate.
  
     COOKING
     [Slate]


### Silt:
Granular material of a size somewhere between sand and clay.
It brakes in 4 Silt Lumps.
	 
     CRAFT -> 1
     [Silt Lump] [Silt Lump]
     [Silt Lump] [Silt Lump]


### Slate:
Fine-grained, foliated, homogeneous metamorphic rock
derived from an original shale-type sedimentary rock through
low-grade regional metamorphism. It is used to build roof.
	 
     COOKING
     [Shale]

     COOKING
     [Slate Cobble]

 
### Slate Rubble:
Cobble obtained from Slate

     From dig Slate


### Slate Tile:
Nice blue slate tiles for roofs. They has been used
as building traditional building material in zones where
slate is easy to find.
Note: It has stairs and slabs.
	 
     CRAFT -> 2
     [Slate Rubble] [Slate Rubble]
     [Slate Rubble] [Slate Rubble]


### Straw Bale:
 A decoration item, looks great for a farm or a 
 country side house.
	 
     CRAFT -> 1
     [Straw] [Straw]
     [Straw] [Straw]
 

### Desert Stone:
 Just the default block, it can be obtained now
 from Desert Sand. The idea is that Desert Sand is stonier
 than regular Sand, so it takes less to create a Desert
 Stone than a Sandstone.
	 
     CRAFT -> 2
     [Sandstone] [Sandstone]
     [Sandstone] [Sandstone]


##FURNITURE NODES
Just started so they are few ones

### Box:
A more smaller container than the Chest, but it requires
less wood. As cheep as 4 woods and have 16 slots. The craft
is a little weird but I think it makes sense and avoids
collision with the recipe of Hardwood of the MOD 
building_blocks.
     
     CRAFT -> 2
     [Wood] [] [Wood]
     [] [] []
     [Wood] [] [Wood]

### Chain:
Climbable chain.
  
     CRAFT -> 2
     [Steel Ingot]
     [Steel Ingot]
     [Steel Ingot]


### Iron Bars:
 Alternative window for the Glass.
  
     CRAFT -> 3
     [Iron Stick] [] [Iron Stick]
     [Iron Stick] [] [Iron Stick]
     [Iron Stick] [] [Iron Stick]


###Iron Grille:
 Alternative window for the Glass.
  
     CRAFT -> 3
     []          [Iron Bars]      []
     [Iron Bars]     []       [Iron Bars]
     []          [Iron Bars]      []


###Wood Bars:
Alternative window for the Glass.
  
     CRAFT -> 3
     [Stick] [] [Stick]
     [Stick] [] [Stick]
     [Stick] [] [Stick]


###Wood Frame:
Alternative window for the Glass.
  
     CRAFT -> 1
     [Stick] [Stick]  [Stick]
     [Stick] [Glass]  [Stick]
     [Stick] [Stick]  [Stick]


### Medieval Glass:
A good looking glass, with small tiles
  
     CRAFT -> 8
     [Glass]       [steel_ingot]       [Glass]
     [steel_ingot] [Glass]       [steel_ingot]
     [Glass]       [steel_ingot]       [Glass]

     or:
     CRAFT -> 1
     [Medieval Glow Glass]


### Medieval Glow Glass:
A good looking glass, with small tiles which are glowing by itself
  
     CRAFT -> 8
     [Medieval Glass]
     [torch] 