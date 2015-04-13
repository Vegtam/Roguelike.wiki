All stats will start at 5.  The player will have a small pool of points that can be allocated to increasing stats or skills.  Increased stats past 6 will increase related skills by +1 per stat increase and increase the chance of improving skills through usage.  Skills will decrease by -4 for every decrease below 3 and dramatically decrease the chance of increasing related skills through usage.  There will be no max, but as character goes up in stats, the character has to do more to continue increasing.  The same applies for skills depending on intelligence level.

# Player Maintenance Stats
- Pain (0-100) - an overall representation of how much pain your character is in
  - Initial Value: 0
  - Effects
    - above 25, mood 
    - above 50, all physical stats 
    - above 75, perception, learning new skills will be difficult
    - at 100, if your character is not dead through injury, then it will die from shock.
- Mood (0-100) - how your character feels about life. Is contagious.
  - Initial Value: 50
  - Effects
    - above 80, positive modifiers to all skill gain, hunger and thirst will deteriorate slower, and NPC reactions will be better
    - below 40, negative modifiers to all skill gain, hunger and thirst deteriorate faster, and NPC reactions are worse
    - mood 25 or below, you will no longer be able to take actions that do not increase mood
    - 0, your character will commit suicide.  
- Hunger (0-100) - how hungry your character is. This increases over time, and physical actions increase it further.
  - Initial value: 50
  - Effects
    - low levels below 20 will increase your mood, help with skill gains, and reduce pain
      - if your character tries to eat something that will take his hunger below 0, he will vomit and hunger will be increased significantly
    - 60 and above,  hunger skill gain will slow down
    - 80 and above,  affects all physical stats and stamina
    - 100 means your character has starved to death 
- Thirst (0-100) - how thirsty your character is. This increases over time, hot and dry climates and physical actions increase it faster.
  - Initial value: 20
  - Effects
    - low levels don't do much
    - above 60, constitution will be reduced as well as skills that rely on constitution
    - above 80, Charisma, beauty and social skills will be affected due to inability to speak
    - 100 your character will die of dehydration.  
- Overall Encumbrance (0 - STR modifier) - how much your character can carry, highly dependent on strength
  - High levels will cause your character to move slower, decrease dexterity and cause thirst, hunger, and mood, to worsen faster
- Heat (0-100)- your internal temperature. Clothing, climate, physical actions all affect this stat.
  - Initial Value: 50
  - Effects
    - at 100 your character is cooked
    - above 90 your character may get heat stroke
    - above 80 will cause heat exhaustion lowering stamina and heat cramps increasing encumbrance and lowering physical stats
    - Above 70 will cause increased thirst
    - 70-20 - no adverse effects
    - 20 you will get frostbite
    - 10 will cause Hypothermia
    - 0 will freeze you to death.  
- Odor (-100 - 100) - how you smell to others.  The better your personal Hygiene the closer to 0 you will stay.  Heat and physical actions will increase your odor, wearing clothes from dead zombies, walking over corpses, applying zombie parts, and infections will decrease this below 0.
  - Initial Value: 0
  - Effects
    - Above 0: hunting animals and zombies can track you better and NPCs reactions will lower
    - NPCs give best reaction at 0.
    - Below 0: makes you smell like death, zombies and hunting animals will leave you alone, but NPC reactions will be significantly lowered.
    - -80 or below, NPCs may mistake you for a zombie and become hostile.

- Speed - determined by Dexterity for physical actions or Intelligence for mental actions, level of skill being used, hunger, terrain, heat and encumbrance.  Determines turn speed.

# Resistances
- Stat based
  - Pain, disease, injury, poison, food, drug
- clothing based 
  - Slashing, Piercing, and Blunt, electrical, chemical, and heat

# Player Attributes 
## Physical Stats
### Strength		
- Skills that cause increase = Running, Jumping, Swimming, Climbing, Hand to Hand, Bows, Throwing, 1H Bladed, 1H Blunt, 2H Bladed, 2H Blunt, 2H Pierce, Shields
- Affects Pain, Maximum Carry Weight, Disease Resistance, Injury Resistance, damage inflicted on Str relying fighting skills, Running Speed, Climbing speed, Maximum Weight of pushed or pulled objects
			 
### Dexterity 
- Skills that cause increase = Jumping, Sneaking, Pickpocketing, Dodging, Hand to Hand, Firearms, Throwing, 1H Bladed, 1H Piercing, 2H Piercing, Shields Crafting is mostly governed by this skill and Intelligence.  Crafting will have a very small chance of increasing this skill if item is not trivial.
- Affects player speed, Injury Resistance, Running speed, distance at which you are noticed by other creatures that don't rely on smell, sneak chances, stealing chances

### Constitution
- Skills that cause increase = Running, Swimming, Climbing, 1H Blunt, 2H Bladed, 2H Blunt
- Affects pain, Max Carry Weight, Disease Resistance, Injury Resistance, Poison Resistance, Stamina, tolerance to spoiled food
					
### Beauty
- Nice clothing, good personal hygiene, and surgical modifications will increase this.  Can be decreased by scars, tattered clothing, and bad personal hygiene.
- Affects initial NPC reactions (may cause otherwise hostile NPCs to start neutral or neutral to be friendly, and vice versa), has effect on outcomes of ordered tasks and missions, prices of goods.
						
## Mental Stats
### Intelligence
- Skills that cause increase = Appraisal, Teaching, Tracking, Plant Identification, Anatomy, First Aid, Crafting. Crafting is mostly governed by this skill and Dexterity and will cause a small increase per use depending if item being crafted is not trivial.
- Affects all skill gain, skill rust, success of ordered tasks and missions, success of obtaining new crafting recipes from books.
						
### Willpower
- This will increase over time, usage of all skills will cause a very small increase per skill.  The fact that you're surviving in a world populated by zombies is a strong testament to your willpower.
- Willpower will govern mood and will increase or decrease negative modifiers from the environment

### Perception
- Skills that cause increase = Sneaking, Dodging, Pickpocketing, Firearms, Bows, 1H Piercing, Tracking, Invention, Plant Identification, First Aid, Anatomy (causes small increases with every successful attack, and butchering of corpses)
- Affects your characters view radius and the distance at which objects can be identified, has an affect on the chances of being hit by an attack, prices of goods

### Charisma		
- Speaking to other NPCs will cause this to increase slowly, using Intimidation, Bluffing, Flattery, Lying, and Teaching will cause normal increases.  Leading a group, community, or world reclaiming effort will cause respectively larger increases to this stat with each order issued that results in a successful outcome, the reverse is true with negative outcomes.
- Affects all social situations, long term relationships, chances of being chosen as a leader, success chances of ordered tasks and missions, prices of goods


# Skills and Stat Reliance
- Skills increased through usage and not stat increase will increase stats.  Every 20 points in skills with shared stat reliance will increase that stat by 1, Skills have no maximum, but the higher the skill, the more usage it requires to increase it

### Physical
- Running (str, con)
- Jumping (str, dex)
- Swimming (str, con)
- Climbing (str, con)
- Sneaking (dex, per)
- Pickpocketing (dex, per)

### Fighting
- Dodging (dex, per)
- Hand to Hand (str, dex)
- Firearms (dex,per)
- Bows (str, per)
- Throwing (str, dex)
- 1-Handed Bladed Melee (str, dex)
- 1-Handed Blunt Melee (str, con)
- 1-Handed Piercing (dex, per)
- 2-Handed Bladed Melee (str, con)
- 2-Handed Blunt Melee (str, con)
- 2-Handed Piercing (str, dex)
- Shields (str, dex)

### Mental
- Sight (per, int)
- Smell (per, int)
- Hearing (per, int)
- Taste (per, int)
- Invention (per, int)
- Tracking (per, int)
- Plant Identification (per, int)
- Anatomy (per, int)
- First Aid (per, int)
- Crafting (dex, int) - (will have more detail on sub groups in another page on wiki)

### Social
- Intimidation (cha, str)
- Bluffing (cha, str)
- Appraisal (int, per)
- Flattery (cha, bea)
- Leadership (cha, bea)
- Lying (cha, per)
- Teaching (cha, int)