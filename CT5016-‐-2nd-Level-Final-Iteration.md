<img width="1024" height="512" alt="image" src="https://github.com/user-attachments/assets/bd63af04-08f6-429e-9486-9590151f2b71" />

After getting feedback from the 2nd playtest, the average enjoyable is 6.86/10 which is a bit low. This is mainly because of the boss fight and finding the button.

# Changes to the 2nd Level (Final Iteration)

<img width="1024" height="512" alt="Final iteration" src="https://github.com/user-attachments/assets/f37b22c5-8ad1-4d09-b9cb-66813ae30c9a" />

## Boss Enemy Health Bar 
The first thing that was need to be fixed was the health bar again as it wasn't updating accurately, this was the annoying process where the obvious float was already built in to the boss enemy itself without having it to create another one so deleting extra float resolved the issue.

## Bow and Arrow Mechanic
The next part was to sort out the Bow and Arrow Mechanic as this was going to be one of the many weapons that the player will use in their arsenal. Setting the firing, reload, unequipping/equipping, holstering and pickup was quite easy as it is using same blueprint from the pistol and assault rife code but tweak it to the 
Bow and Arrow Version. The bug that occurred during the testing is the bow was overlapping another bow when equipping. After countless of hours of searching for this issue, all it took was to turn off the visibility in one of the blueprints.

## Custom Arrow Model for Pickups

<img width="412" height="899" alt="Arrow" src="https://github.com/user-attachments/assets/60476fc8-4210-4bf1-a47e-e74329c17386" />

<img width="416" height="737" alt="image" src="https://github.com/user-attachments/assets/3f0f5c67-8563-490b-9990-7f97236d6b03" />

The arrow was a custom model that was developed and textured within 3ds Max as this was going to be one of the pickups that will be implemented like the ammos. Again, this was easy to set up as it follows the same blueprinting code.

## Custom Sound Effects for Bow and Arrow Mechanic
The sound effects is copyrighted free from the website called Pixabay. Custom Bow Sounds that was implemented are Bow Release, Bow Impact and Bow Loading.
* The Bow Release will be used when the bow is fired
* The Bow Impact will be used whenever the arrow has impacted in the environment or the enemies
* The Bow Loading will be used for Reloading




