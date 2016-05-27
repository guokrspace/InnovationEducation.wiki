## [Raspberry Pi](www.raspberrypi.org)
Raspberry PI is a credit card size computer with USB, WIFI and ETHERNET running a customised Linux operating system. What impressed the makers are not only the incredibly small size, but also the GPIOs(General Purpose Input and Output) pins. These pins can be configured as input and output to connect the hardware devices. 
In the class, we use Raspberry PI to operate as the brain of the Robot.
* Get Started with the device
What does it look like, how to install the software and get it up running? Please read [this article](https://www.raspberrypi.org/forums/viewtopic.php?t=4751
).
![RaspberryPI Model B](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/Raspberry_Pi_2_Model_B_v1.1_top_new_(bg_cut_out).jpg)

* GPIO
To learn about GPIO, please take a look at this [article](https://www.raspberrypi.org/documentation/usage/gpio/).
## [Python](www.python.org)
The best way to learn Python is to have Python work with Minecraft PI for different kinds of fun program.
* Set it up
![TV](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/Setup%20Own%20Computer.jpg)
* How simple the code is -
```Python
##AIR                 
##STONE               
##GRASS               
##DIRT                
##COBBLESTONE         
##WOOD_PLANKS         
##SAPLING             
##BEDROCK             
##WATER_FLOWING       
##WATER               
##WATER_STATIONARY    
##LAVA_FLOWING        
##LAVA                
##LAVA_STATIONARY     
##SAND                
##GRAVEL              
##GOLD_ORE            
##IRON_ORE            
##COAL_ORE            
##WOOD                
##LEAVES              
##GLASS               
##LAPIS_LAZULI_ORE    
##LAPIS_LAZULI_BLOCK  
##SANDSTONE           
##BED                 
##COBWEB              
##GRASS_TALL          
##WOOL                
##FLOWER_YELLOW       
##FLOWER_CYAN         
##MUSHROOM_BROWN      
##MUSHROOM_RED        
##GOLD_BLOCK          
##IRON_BLOCK          
##STONE_SLAB_DOUBLE   
##STONE_SLAB          
##BRICK_BLOCK         
##TNT                 
##BOOKSHELF           
##MOSS_STONE          
##OBSIDIAN            
##TORCH               
##FIRE                
##STAIRS_WOOD         
##CHEST               
##DIAMOND_ORE         
##DIAMOND_BLOCK       
##CRAFTING_TABLE      
##FARMLAND            
##FURNACE_INACTIVE    
##FURNACE_ACTIVE      
##DOOR_WOOD           
##LADDER              
##STAIRS_COBBLESTONE  
##DOOR_IRON           
##REDSTONE_ORE        
##SNOW                
##ICE                 
##SNOW_BLOCK          
##CACTUS              
##CLAY                
##SUGAR_CANE          
##FENCE               
##GLOWSTONE_BLOCK     
##BEDROCK_INVISIBLE   
##STONE_BRICK         
##GLASS_PANE          
##MELON               
##FENCE_GATE          
##GLOWING_OBSIDIAN    
##NETHER_REACTOR_CORE

# Import Minecraft libraries
import mcpi.minecraft as minecraft
import mcpi.block as block
import RPi.GPIO as GPIO
import time
 
mc = minecraft.Minecraft.create()
 
# Get player position
x,y,z = mc.player.getTilePos()
 
mc.postToChat("API Test!")
 
# Change block
print "Create stone 3x3 cube"
mc.setBlocks(x-1,y,z-1,x+1,y+2,z+1,block.GLOWSTONE_BLOCK)
 
print "Position player on top"
mc.player.setPos(x,y+3,z)
 
mc.postToChat("Move and have another go.")
```
* Run the program
![Screen Shot](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/minecraft-01.jpg)


## L298N Chip for Motors Python driver. 
* Raspberry PI communicate with L298N which is the driver of the Motor.
![Connections](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/L298N-01.jpg)
* [Code](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/CreeperRobot/CreeperLegs.py)
The core part of the code is
```Python
                        if mode == "reverse":
                                io.output(self.leftmotor_in1_pin, io.HIGH)
                                io.output(self.leftmotor_in2_pin, io.LOW)
                        elif  mode == "forward":
                                io.output(self.leftmotor_in1_pin, io.LOW)
                                io.output(self.leftmotor_in2_pin, io.HIGH)
                        else:
                                io.output(self.leftmotor_in1_pin, io.LOW)
                                io.output(self.leftmotor_in2_pin, io.LOW)
```