## 1.Go to func_trigger function.
As you can see, there's some arguments. We need to use all of them.

***

**func_trigger(minx,miny,maxx,maxy,trgtp)**
* **minx** is minimum x position
* **maxx** is maximum x position
* **miny** is minimum y position
* **maxy** is maximum y position
* **trgtp** is the type of trigger you need to use.

***
## 2.Define a new trgtp and setup the position of trigger.
<img width="368" alt="image" src="https://github.com/user-attachments/assets/2f858317-ade9-4a40-b8dc-e5aa12041516" />

***

As you can see, there's bunch of if there, we need to use a new elif to setup our new trigger.
Now I want if player goes in side the range of 0,0,100,100 it will draw a text on screen.
write:
<img width="288" alt="image" src="https://github.com/user-attachments/assets/8c539b83-bf8d-40df-883c-334e2bc0a505" />
### now go to mapstat() function
write in side the if and below map function. Write
*  func_trigger(0,0,100,100,4)
## Now,your trigger is fully setup,and ready to use.