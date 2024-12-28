# Make a map and recall in game.
### 1.Define a new map function:
* type:
* def mymap():
*   set_color(255,255,255)
*   draw_rect(0,0,500,300)
*    set_color(0,0,0)
*    draw_rect(80,50,30,30)
Here, your new map is defined.
### 2.Recall in game:
Now, goto mapstat() function, this function is used for detecting map selection, triggers and other stuff. Now we just focus on how to use your map.
* def mapstat():
*   global mapslt
*   if mapslt==0:
*     c1a0() change it to mymap()
*     func_trigger(0,0,20,50,2)
*     return 0
*   if mapslt==1:
*     c0a0()
*     func_trigger(125,75,100,100,3)
*     return 0
*   else:
*     print("[ERROR]mapstat function cannot find defined type.")
*     extchk()
*     return 1
Now, replace **c1a0()** function to mymap() function.
### 3.Run
Get to 1.3 page, and press [menu] and press [1] [3] and select '__main__' to run your game. after you get into game, you can see your map has been recalled.