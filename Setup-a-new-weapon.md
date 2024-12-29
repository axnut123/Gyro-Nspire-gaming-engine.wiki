# Weaponary system
## Ammo, weapon grant state system:
1. You can see, there is a variable called "weapon_pst". this is the grant state var
2. there also a var called ammo9, ammo9max here. thouse are ammo system.

***
## Weapon functions
1. 
<img width="420" alt="image" src="https://github.com/user-attachments/assets/922f061f-aa42-40e1-9990-0369189983cc" />

***
This is the function that defined the magazine system of weapon. for example, we gonna add a new pistol called **.45pst**.
* Go to variable define and add some var for weapon systems. write:
<img width="374" alt="image" src="https://github.com/user-attachments/assets/1574e0d6-fd7e-4733-a862-e8b0691aaa47" />

***
## Go to weaponclip() function
Now, we gonna add a detection for clip, in this code, if inclip==0 then triggers code below.
* Now write:
<img width="420" alt="image" src="https://github.com/user-attachments/assets/acdc310e-46b1-4157-b042-766ebf85ee69" />

***
**Don't forget to global thouse var.**
## How to get ammo?
* Go to event_ammopick:
<img width="589" alt="image" src="https://github.com/user-attachments/assets/ecb1c08f-8789-400c-beda-b06468475085" />

***
as you can see, there are 2 arguments "type" and "amount".
* **type** is for which weapon.
* **amount** is tells this function in this event how many ammo should pick.

***
we always need to global thouse var we need. write:
<img width="169" alt="image" src="https://github.com/user-attachments/assets/709b6239-14e5-4a9a-849a-d580b4064c2f" />

***
Now, combine the func_trigger() to recall this var.
# DONE!
### Your new weapon has been created.