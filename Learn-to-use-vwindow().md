## Before you start...
in Gyro, there is a Vgui. This is not Valve Gui, it is Visual Graphical User Interface.
so,the vwindow is visual window.

***
## Define a new window type:
<img width="401" alt="image" src="https://github.com/user-attachments/assets/16f7a31c-9b6a-468c-b676-91f133863b7f" />

***

* This is the code of defination of vwindow.
as you can see, there is 2 arguments in this function.
* **x** is x position of window.
* **y** is y position of window.
* **wintp** is type of window, it tells which window game should use.
### Now, get inside the code and write below the if, write:
<img width="274" alt="image" src="https://github.com/user-attachments/assets/e7164e8b-8a89-49a4-bf3c-a9b1af1f7cda" />

***
now, your interface part has been defined.
## Recall in game.
According the tutorials, you can recall your window inside func_trigger().
just like:

***

<img width="297" alt="image" src="https://github.com/user-attachments/assets/b642ed9b-8956-4d02-8e6c-0b1728dddc5c" />

***
the 4th elif is the recall part of your window.
### Done.
now, try to recall the trigger in game, and you will see the window you made.