## 2020-10-04] the first step toward the Dusk

First, I thought about how level could be an interesting death-match battlefield before I started producing this level. I think what would be interesting whether to include a complex but strategic location or a structure that simple but generate endless engagement. In the process, I recalled the goals of my level, which is two to four players' death-matches. I conclude that, if the level were too wide or complex, it would be significantly loose or boring to play death-match with that level. 

I made a list of several factors for that:

* The big frame of the map is a circular structure.
* Players will be respawned from eight random spawns.
* Each spawn will have routes to two different floors.
* There will be pick-up items in the middle of each floor.

## 2020-10-07] first design plan for the Dusk

The brief plan of the Dusk has been updated, check it here ➡️ [2D top-down](https://github.com/qnf613/Dusk-MyQuakeMap/wiki/2D-top-down-map)

(blew image is the thumbnail of the updated(10/12/2020) top-down image) 

![thumnail](https://user-images.githubusercontent.com/57201883/95920646-631b4b80-0d75-11eb-8025-0e1d2c810ef7.PNG)


## 2020-10-09] The base frame of the Dusk has been made

![progress1](https://user-images.githubusercontent.com/57201883/95663315-dddd3000-0b03-11eb-9e7f-1ed0dee0f409.PNG)

The first and most basic framework of Dusk was implemented in the form of a gray box. For now, there are simple versions of spawns, each floor that will be a battlefield, and stairs that connect them. The map is not that big because I want players to fight endlessly rather than wasting time searching for each other (to specific, there are only up to 4 players). But the map is so simple that I'm worried it might hurt the players' interest, so I think I'll change it later.

## 2020-10-10] The formation of walls to give the impression of a room

![progress2](https://user-images.githubusercontent.com/57201883/95920584-4717aa00-0d75-11eb-99ec-11d92bfef3ab.PNG)

I tried to add walls to the frame made earlier to give the impression that each spawn and central area are connected but different spaces.

![progress2-2](https://user-images.githubusercontent.com/57201883/95921301-a88c4880-0d76-11eb-9ffc-196a7dc17f1c.PNG)

As I mentioned at the end of the journal yesterday, the level was too simple, so I revised the plan a little bit on the first floor. The first floor now has lava, the pick-up gun on the second-floor has been set up as a rocket launcher to push enemies into the lava, and the pick-up on the first-floor has been changed to an additional rocket to encourage such knock-back plays. I haven't tried the playtest yet, but if the rocket's power is too strong, I'll change it again.

## 2020-10-12] The last step in the gray box before the playtest

To be honest, the structure of the map was so simple that it was not difficult to implement it. It just took a lot of time to fill in the gaps between the walls and the stairs... Anyway, the structure of the level, the location of pick-up items, and the location of the 'death-match spawn' for players, etc., I think all I can do at the gray box stage is complete. All I have left is playtests with other people.
* Portals are not implemented yet because I need to learn more about it. It will be added as sooner as possible.

## 2020-10-14] Walkthrough video uploaded

* Click the image to go to the walkthrough video of the Dusk

[![thum](https://user-images.githubusercontent.com/57201883/96067515-83bfd000-0e5f-11eb-9be6-f57f1c038251.PNG)](https://youtu.be/iKJjDsYGjno)

## 2020-10-16] Playtest feedbacks

After the end of the gray box phase, I tested my level with three playtesters, and then I asked them to answer a form that could evaluate the level. 

Start with the overall enjoyment of the level, which evaluated like this.

![feed3](https://user-images.githubusercontent.com/57201883/96398546-bf290a00-1191-11eb-9db1-9f2b8cc2b5a8.PNG)

I think my level got a good overall score with two high scores and one average score. Let's get in deep.
# 
First of all, I'd like to talk about things that went well as I intended. Looking at these images, I think the easy, fast, and endless battles that I wanted to provide to the players were clearly conveyed.

![feed4](https://user-images.githubusercontent.com/57201883/96398548-c05a3700-1191-11eb-9732-d936682c3bc1.PNG)
![feed5](https://user-images.githubusercontent.com/57201883/96398549-c18b6400-1191-11eb-99cf-ca638739ee55.PNG)
![feed7](https://user-images.githubusercontent.com/57201883/96398558-c51eeb00-1191-11eb-8638-71d0350662f6.PNG)

The level itself is small and simple, so players were not felt difficult to learn about the level.
# 
Next, this time, let's look at the unexpected responses one by one.

![feed6](https://user-images.githubusercontent.com/57201883/96398557-c51eeb00-1191-11eb-938b-454b70a47c90.PNG)

Is it because the level is too small? The two playtesters answered that they had too much experience of dying right after they spawn. It's true that I wanted the players to come back quickly, but I think it was way too fast.
# 
![feed8](https://user-images.githubusercontent.com/57201883/96398559-c5b78180-1191-11eb-9111-a9cc2f4b6dab.PNG)

There were many problems with pick-up items. Playtesters understand why each pickup exists in the center of each floor, but two of them do not seem to understand the strategic meaning of each pickup. I can understand why the rocket launcher was more powerful than I thought it. Because of that, most battles occurred only on the second floor, and additional ammunition or recovery items did not have much meaning as the level of tempo was too fast.
# 
(Complains about roket launcher)
![roket1](https://user-images.githubusercontent.com/57201883/96500503-9bf36e80-1214-11eb-9600-244623a6616f.PNG)

![roket2](https://user-images.githubusercontent.com/57201883/96500504-9c8c0500-1214-11eb-8260-63b21d164f2b.PNG)
# 
The feedback-based modification plan is as follows:
* ~~Create a cover at the spawns - to prevent death as soon as the player re-spawned, although it will not be helpful if players are re-spawned at the same place.~~ Update 10-18-20) Adding a cover can guarantee a safer re-spawn, but paradoxically, it can't make a big difference because players can't see another player hiding behind the cover, so the plan has been scrapped.
* Pickup changes - ~~the most problematic rocket launcher changes (other general guns? or weapons that can push the enemy away?), reinforce healing item, and ammo item to another healing item (because players never used all of the ammo before they died).~~ Update 10-18-20) Decide to place the armor item on each spawn to keep the fun of rocket launcher and prevent it as possible as the player from dying immediately after re-spawn. Also, due to the armor item added, the ammo items are added more.

## 2020-10-19] Change according to plan
**Before**
* Spawn

![before1](https://user-images.githubusercontent.com/57201883/96515585-33fc5280-122b-11eb-9699-c7e3c3863ad8.PNG)

* 1F
![before3](https://user-images.githubusercontent.com/57201883/96515591-3494e900-122b-11eb-956d-da0ab59bc20a.PNG)

* 2F
![before4](https://user-images.githubusercontent.com/57201883/96515569-32328f00-122b-11eb-9fce-bb78b541f2a6.PNG)

* 3F
![before2](https://user-images.githubusercontent.com/57201883/96515590-3494e900-122b-11eb-8e69-a8fe20f6ed1e.PNG)

**After**
* Spawn
![after1](https://user-images.githubusercontent.com/57201883/96515575-32328f00-122b-11eb-9792-d83e39b01f65.PNG)

* 1F
![after3](https://user-images.githubusercontent.com/57201883/96515580-3363bc00-122b-11eb-9963-c5c9e97aac6e.PNG)

* 2F
![after4](https://user-images.githubusercontent.com/57201883/96515583-3363bc00-122b-11eb-9745-2249b7cd9898.PNG)

* 3F
![after2](https://user-images.githubusercontent.com/57201883/96515579-32cb2580-122b-11eb-9e8b-4f9961aa9950.PNG)

## 2020-10-19] Portal added to provide a more colorful battlefield
Two pairs of portals (total 4) that connect the first and third floors were added. Now players can skip the second floor, the most chaotic battlefield, and move faster between the first and third floors.

![portal](https://user-images.githubusercontent.com/57201883/96811990-aca50f80-13e1-11eb-9049-2901896f14bc.PNG)

## 2020-10-21] Add some architectural / sculptural details
This time we added elements that do not directly affect gameplay but add elements that add visual interest: architectural/sculptural details. 

* The portal has changed from a simple square to an arched structure.
![partalAfter](https://user-images.githubusercontent.com/57201883/96811982-ac0c7900-13e1-11eb-895a-20a1c23a5567.PNG)

* I added a window with bars to each spawn so that the player can see the skybox through it and make them feel they are in a colosseum (the battlefield of gladiators).

**Before**

![spawnBefore](https://user-images.githubusercontent.com/57201883/96812010-ae6ed300-13e1-11eb-9ab5-9fa5619c8306.PNG)

**After**

![spawnAfter](https://user-images.githubusercontent.com/57201883/96811997-ad3da600-13e1-11eb-9bef-93a68522113f.PNG)

There are only these two details at the moment but I plan to add more details when I working on the texture later.

## 2020-10-23] The second playtest
After the addition of architectural/scriptural details and the modification that I learned from the first playtest, I proceeded with another playtest.

Again, let's start with the overall level of enjoyment.

![3feed](https://user-images.githubusercontent.com/57201883/97129524-18061e80-170d-11eb-9cf3-33115f8bc702.PNG)

The evaluation of overall enjoyment is the same as the last playtest. To be honest, I don't know whether to take this positively or not.
# 
My intent doesn't get ruined even I changed some part of the level.
![4feed](https://user-images.githubusercontent.com/57201883/97129525-18061e80-170d-11eb-8ca4-c7355ee361c8.PNG)
![5feed](https://user-images.githubusercontent.com/57201883/97129527-189eb500-170d-11eb-816a-abeb1392d65e.PNG)
![7feed](https://user-images.githubusercontent.com/57201883/97129529-189eb500-170d-11eb-9341-def2ec222b37.PNG)

The difficulty of the level seems to have increased a little, with the addition of a teleporter and pickup changes.
# 
The next thing is the one I most cared about the level. It's about spawn.
![6feed](https://user-images.githubusercontent.com/57201883/97129528-189eb500-170d-11eb-9802-c7b72256a301.PNG)

The average score of 5!!! I think it's the best balance for the purpose of the level which is the deathmatch.
# 
Let's talk about the pickup items this time.

![8feed](https://user-images.githubusercontent.com/57201883/97129530-189eb500-170d-11eb-8f76-640d535519a4.PNG)

Previously, two out of 3 testers questioned the meaning of the pick-up item, but this time they answered that they could understand the purpose and meaning of my pick-up items, more clearly.
# 
Alright, last, let's check up the comments for the second playtest.

![1feed](https://user-images.githubusercontent.com/57201883/97129519-176d8800-170d-11eb-89ba-a2190e2a1c4f.PNG)

![2feed](https://user-images.githubusercontent.com/57201883/97129523-18061e80-170d-11eb-90ec-e5b6a8ae861d.PNG)

![9feed](https://user-images.githubusercontent.com/57201883/97129531-19374b80-170d-11eb-9813-340187d23ea2.PNG)
# 
The feedback-based modification plan is as follows:
* Make map a bit larger.
* Upgrade armor item to yellow armor = to provide little more chance to survive from the explosion.
* Change rocket launcher to grenade launcher = Since about 90% of the kills were caused by rockets, I learn that the rocket launcher's power is still strong even I add the armor. It is to increase the difficulty of hitting explosive and increase the use of regular shotguns a little more.
* Consider adding open spaces (such as lava areas on the first floor) on the second and third floors. (I don't think I will do it)

## 2020-10-25] Applying texture and light
Modifications have also been applied, and now it is the application of textures and light, the final phase of level design.

Overall, the level was decorated using brick-ish textures.

![tadah](https://user-images.githubusercontent.com/57201883/97233846-acc05900-17ad-11eb-8d06-01d3890a449b.PNG)

I just ruled out the torch. Because on some walls, no matter how high the grid setting is, I was able to place the torch on the air only, not on the wall.

![sky](https://user-images.githubusercontent.com/57201883/97233942-d8dbda00-17ad-11eb-9746-9907119f4b64.PNG)

(Look at this bloody sky!)

More details can be found in the upcoming Walkthrough video.

## 2020-10-28] Walkthrough video for the final version & my thoughts
* Click the image to go to the walkthrough video of the Dusk

[![캡처](https://user-images.githubusercontent.com/57201883/97494636-8d076d00-1934-11eb-947d-ffb50726a30c.PNG)](https://youtu.be/cTA1GSGjweo)

Finally, the Quake Level Design Project has been completed. To be honest, I feel a lot lacking. However, the testers who playtested my level said my level was chaotic and crazy, but it was really fun, so I was able to keep going. Of course, if the average response to this final version is not positive, I will make more corrections. I just hope that through my level, players will enjoy this bloody battlefield. I'll see you later. Thank you for reading it.
