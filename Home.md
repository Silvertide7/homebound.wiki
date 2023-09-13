# Homebound Wiki


## Instructions
Each homebound item has a combination of cooldown, warp distance restrictions, dimensional travel restrictions, and/or use times. Upgraded items will remove these restrictions or reduce cooldowns and use times. I tried to balance each one to have trade-offs, but some are strictly better than others to create more valuable end game items. I also tried to make these items built from things that are under utilized to make exploring and finding these things more fun, like amethyst, echo shards, and prismarine shards.

 

When you have a Homebound item in your hand you can set your home by crouching and using the item. Be careful not to overwrite your home in a tough spot! Using the item normally will begin the teleport process. Most items take around 10 seconds to use by default. Hovering over the item and pressing `Shift` will give you more information about it, like any restrictions, use time, and cooldown.

 

When a player teleports home their body needs to recover before they can teleport again. The more crude the item the longer the wait between uses. This cooldown is shared across all items. This cooldown is generally 1 hour across most of the items. This can be reduced with enchantments or upgrading to higher tier stones. I wanted to keep these cooldowns long enough that it doesn't completely negate the need to be creative and build other means of transport, but it cuts out some of the more boring parts when needed.

 

If you take damage while channeling the warp it cancels it and adds a 5 second cooldown so you can no longer cheat death so easily with a quick `/home` like days of old.

 


<img width="681" alt="homeward_creative_tab" src="https://github.com/Silvertide7/homebound/assets/45479211/6630624a-b367-4d70-8560-b764c80f5fa6">

 

## Items

![homeward_stone](https://github.com/Silvertide7/homebound/assets/45479211/7a98e1f4-faf1-4215-b5e3-95065bce0cc2)
**Homeward Stone** - The basic home warping item. It will take some exploration to find the materials to make but it will be worth it. It has a 1 hour cooldown.

 
![haven_stone](https://github.com/Silvertide7/homebound/assets/45479211/9808e48e-1e5d-4ca1-bac9-3b2e02b4279e)
**Haven Stone**  An upgrade to the homeward stone that removes the dimensional teleport restriction. It requires 4 netherite and 4 nether brick though, requiring you to adventure through the nether a bit before you can make it.

 
![homeward_bone](https://github.com/Silvertide7/homebound/assets/45479211/ee9e61c7-12a8-4a8f-a489-8feac29b4f4a)
**Homeward Bone**  This item teleports you home from anywhere but it is consumed on use and has a hefty 2 hour cooldown. It is fairly easy to make however, only requiring 4 bone and 1 ender pearl, so if you're out adventuring and don't have your homeward stone handy you can craft this to get out of a bad situation.

 
![hearthwood](https://github.com/Silvertide7/homebound/assets/45479211/70c1bc74-5133-4492-bbcf-2ae25048fc12)
**Hearthwood**  This fairly easy to make item can only be used within 160 blocks (10 chunks) of your home and is not enchantable, but also only has a 10 minute cooldown and a 2 second use time. It's meant to make moving around your base a little easier.

 
![dusk_stone](https://github.com/Silvertide7/homebound/assets/45479211/e30524e7-56a6-4cd4-afc2-ad789d52c2a2)
**Dusk Stone**  This is one of 2 upgrade paths from the Haven Stone. The cooldown of the item is scaled based on the distance away from home you are, with a minimum cooldown of 15 minutes no matter what. For every 50 blocks away from home it increases the cooldown by 1 minute, up to 1 hour max. Teleporting across dimension doubles the cooldown penalty, effectively making it 1 minute per 25 blocks. If you tend to stay around your base a lot then you may get more mileage out of this one. It's direct upgrade, the twilight stone, is only very slightly better stat wise, but also doesn't drop on death.

**Twilight Stone**  
 

## Enchantments
**Haste**  Decreases the use time of the item by 10% per level. 3 Levels.
**Cooldown**  Decreases the warp cooldown of the item by 5% per level. 4 Levels.
 

 

## Commands
As an admin you can clear a players cooldown or home by using:

`/homebound admin <target> clear cooldown`
`/homebound admin <target> clear home`

As a normal player you can view your home information, like dimension and x, y, and z coordinates, as well as cooldown remaining if there is one with:

`/homebound info`
 

 
This mod was designed to have minimal impact on performance and should be compatible with all other mods. If you have any issues please let me know in the comments or add an issue to the issue tracker.