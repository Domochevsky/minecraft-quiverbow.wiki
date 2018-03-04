So. I have been thinking. The loss of research assistants is unacceptable.
I need to send them out to acquire more materials, but at the same time I can’t just callously throw their lives away.
I do feel that they start to resent me, in a way.

So as a result I’ve been spend more time in the lab, figuring out ways to decrease the danger for them.
Here’s one such way: 

![](https://raw.githubusercontent.com/Domochevsky/minecraft-quiverbow/wiki-images/ArmsAssistant_Recipe.png)

This is the **Arms Assistant**.
Originally it was supposed to accompany my living assistants on their travels, but research on mobility is still incomplete.
For now they just stand around. They make for excellent **stationary encampments**, though.
They are outfitted with a single weapon rail, to hold and operate pretty much any existing firearm.
A **wither skeleton skull** lies at the center of this contraption. Its aggressiveness is… useful, to say the least.
The ender eyes enhance the targeting mechanism. They always seem to be searching for… something.
I can’t quite tell. They can be focused, however.

![](https://github.com/Domochevsky/minecraft-quiverbow/blob/wiki-images/misc%20images/Steve.png)

In order to keep their aggression in check I have implemented a **limiter** into the wither skeleton skull. It can be given a **writable book**.
Anyone written into that book will **not be targeted**.
Given complaints from the local testificates about their lifestock “disappearing” shortly after testing these guys I also added some more generic limiters.
Things like writing “sheep”, “villager” or “cow” into the book. You get the idea.

In total the Arms Assistant has **4 slots** to store **ammunition** (one less if it is given a book), giving it some longevity.
In the field it can be **repaired** quickly by using **iron blocks**.

Do note, however, that it will **only** allow **the owner** (the one who deployed it) to mess with it.
I’m not entirely sure yet if this is a property of the wither skull or some design mistake I made.
Either way, it does enhance the security of these devices. I just need to make sure I assign an assistant handler of sorts to each of them.

All in all this should take the heat off of my living assistants significantly.
Who knows, maybe once I figure out how to get these guys to run around on command I can even send them into the Nether on their own.

I think the mood in the lab has increased significantly since their introduction.

Update: Rapid progress on the Arms Assistant’s design has been made.

![](https://github.com/Domochevsky/minecraft-quiverbow/blob/wiki-images/AA_ArmorU.png)

First up: The armor upgrade has been enhanced and is now applied to the packed up AA, instead of in the field.
This was more of a preparation design than a real necessity, admittedly.

![](https://github.com/Domochevsky/minecraft-quiverbow/blob/wiki-images/AA_MobilityU.png)

Next: The leg design has been completed. The existing AA can be upgraded to make use of it and become mobile.
It seems to be a bit “twitchy”, but is reasonably reliable for now.
The handler can write “FOLLOW” or “STAY” into a written book and hand that to them for them to do exactly that.
Especially the latter should be good for compensating recoil.
Without any specific instructions it just seems to wander around at random without any particular goal.

![](https://github.com/Domochevsky/minecraft-quiverbow/blob/wiki-images/AA_StorageU.png)

Thirdly, I added a storage upgrade to their design, letting them carry **twice** the amount of items.
The high ammunition consumption of the next upgrade has kinda made this necessary.

![](https://github.com/Domochevsky/minecraft-quiverbow/blob/wiki-images/AA_WeaponU.png)

The fourth upgrade: In trying to figure how to enhance this thing I had the idea of adding a **second weapon rail** to it.
The results are… impressive. Twice as impressive, in fact. And twice as hungry.

Additionally they can also now be instructed to “TARGET FRIENDLY” and “INJURED ONLY”, both written into the book that was handed to them.
Use at your own risk.

Can’t sleep. Must improve.

Must…

Improve.

Update: _Will_ improve.

![](https://github.com/Domochevsky/minecraft-quiverbow/blob/wiki-images/recipes/AA_RidingU.png)

The fifth upgrade: The testificates have asked for a way to more… directly control the Arms Assistant. Something that doesn’t put them directly in front of their rails.
Fine, I suppose. It goes against the AA’s purpose to be steered, but fair enough.
Subsequently I added a saddle upgrade and modified the construct to disconnect the wither skull from the movement controls when someone is sitting in the seat.
That should keep it dormant until needed. It can still sense things around it however. Aggression seems to lie in its… well, not blood. Soul? No, something else.
Something equally inherent to its very being. Point being: It will **aim where the rider is aiming** and **fire when they fire** a weapon in their **first hotbar slot**.

Maybe that will satisfy these people.

Oh yes, one more thing: It can now be instructed to “STAGGER FIRE”, causing it to wait until the first rail is down to half its cooldown before firing the second rail. That should help with the fire rate of the heavier gear.

UPDATE: Progress is coming along nicely. Here are the most recent developments made:

![](https://github.com/Domochevsky/minecraft-quiverbow/blob/wiki-images/recipes/AA_Plating_Recipe.png)

_Shapeless_

This is the armor plating upgrade. I pretty much nailed all the armor plating and alloying I could onto the Arms Assistant.
This does make it a lot slower to move around, but **increases its Knockback resistance to 50%** and gives it **3 points worth of Damage Reduction**.

I think this also marks the end of just how much armor I can put on this thing. There is absolutely no space left for more.
I may have to think about making a bigger model…

Before that, though, I added something smaller but probably even more necessary:

![](https://github.com/Domochevsky/minecraft-quiverbow/blob/wiki-images/recipes/AA_Com_Recipe.png)

_Shapeless_

The communications upgrade. By making use of the tech inside of a jukebox this lets the AA communicate some basic information, which has been sorely missing so far.
With the command “TELL AMMO” (applied in the usual way) it will inform the handler when it has **run out of ammunition**.
“TELL HEALTH” will cause it to inform the owner when it **has taken 70% damage or more**.
“TELL DEATH” gives a final emergency signal when it is **destroyed**.

There is also another appliance to this upgrade:

![](https://github.com/Domochevsky/minecraft-quiverbow/blob/wiki-images/recipes/AA_Targeter_Recipe.png)

This is the Targeting Helper.
When wielding this, all Arms Assistants with the communications upgrade that are instructed to  follow “REMOTE FIRE” will aim where you aim and fire when you do.
This should make it easier to coordinate them.
To help with that they can also be instructed to “HOLD FIRE”, to not attack anything outside of firing with the Targeting Helper.

Lastly, to help with safety I have added the “SAFETY RANGE” command, to ensure that they don’t blow themselves up in their eagerness.
Maybe it’ll help.


*     “**STAY**” – Try to stay at your current position. (Also compensates for kickback.) Requires the Mobility Upgrade.
*     “**FOLLOW**” – Follows the owner around. Requires the Mobility Upgrade.
*     “**STAGGER FIRE**” – Causes it to wait with firing its second rail until the first rail is halfway done with its cooldown. Does nothing without the Second Rail Upgrade.
*     “**TARGET FRIENDLY**” – Aims and fires only at targets marked in the command book and their internal “friendly” list. (The owner and other AAs.)
*     “**BLACKLIST**” – Aim and fire only at targets **NOT** explicitly mentioned in the command book.
*     “**INJURED ONLY**” – Aims and fires only at injured targets.
*     “**SAFETY RANGE**” – Do not fire the ERA or fireworks rocket launchers inside of their explosion ranges.
*     “**HOLD FIRE**” – Do not fire at anything, outside of manual control.
*     “**REMOTE FIRE**” – Aim and fire when the Targeting Helper is used by the owner. Also used when riding an AA to fire its rails. Requires the Communications Upgrade.
*     “**TELL AMMO**” – Informs the owner when ammunition has been used up for any given weapon rail. Requires the Communications Upgrade.
*     “**TELL HEALTH**” – Informs the owner when the AA’s health goes below 30%. Requires the Communications Upgrade.
*     “**TELL DEATH**” – Informs the owner when the AA gets destroyed. Requires the Communications Upgrade.
*     “**TARGET FLYING**” – Fires only at targets whose feet aren’t firmly planted on the ground. Careful around ladders.
