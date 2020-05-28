Simple5e attempts to offer the core mechanics for Dungeons & Dragons 5th edition *without* implementing many class, race, equipment, or spell specific rules, and instead making individual tokens easy to modify with relatively simple on-token macros. This is done by making a few assumptions about how a DM will run their table, and this page helps clarify how to play with Simple5e, explain the implementation assumptions it makes on behalf of the DM, and offers tips how to customize it to your preferences.

- [Simple5e Property Names](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#simple5e-property-names)
- [Gameplay Mechanics](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#gameplay-mechanics)
   - [Advantage/Disadvantage](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#advantagedisadvantage)
      - [Inpiration](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#inspiration)
   - [Health Bars](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#health-bars)
   - [Concentration](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#concentration)
   - [Initiative](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#initiative)
      - [Readied Actions](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#readied-actions)
      - [Ending Turns](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#ending-turns)
      - [Approaches to Initiative](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#approaches-to-initiative)
- [Basic Rules Topics](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#basic-rules-topics)
   - [Character Creation](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#character-creation)
   - [Attributes](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#attributes)
      - [Advanced Customization: Calculated Attributes](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#advanced-customization-tip---calculated-attributes)
   - [Race](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#race)
   - [Class](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#class)
   - [Saving Throw Proficiencies](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#saving-throw-proficiencies)
   - [Skill, Tool, and Vehicle Proficiencies](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#skill-tool-and-vehicle-proficiencies)
- [Thanks for Reading!](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#thanks-for-reading)

## Simple5e Property Names
Every MapTool framework has to make decisions about how to name properties. Simple5e tries to use a consistent, easy to read and understand nomenclature across all campaign properties to make the framework relatively obvious and easy to extend. Following are some specific notes about the naming and organization of Simple5e's campaign properties (all of these can be viewed through the `Edit Menu > Campaign Properties`).
- **Token Properties**: Most of the normal Simple5e Token property names are fully written out and capitalized. The exceptions are:
   - `CharLevel` means 'Character Level'. This property is not named simply 'Level' to avoid possible confusion with spell levels, class levels, etc. in macros.
   - `HP` stands for Hit Points, `Temp` is short for `Temporary`, `Max` means 'Maximum', and `AC` stands for Armor Class.
   - `eHP` and `eMaxHP`, where the 'e' stands for 'Effective' - which is the effective total hit points (normal + temporary) in either case.
   - `Mod` stands for 'Modifier'.
   - `libVersion`, `libSettings`, and `libDefaults`, where the 'lib' stands for 'Library'. These properties are used by the Simple5eHelp library token.
   - `mName`, `mSpeed`, `mPerception`, `mCR`, where the 'm' stands for 'Monster' and 'CR' stands for 'Challenge Rating'. These properties are all included for compatibility with Bobifle's Drop-in 5e Monster tokens.
- **Class and skill properties** use the exact name in the basic rules (plus the Artificer class name from Eberron: Rising from the Last War). Since property names cannot contain spaces, spaces are removed with any succeeding words capitalized, so the Sleight of Hand skill becomes `SleightOfHand`.
- **Attribute token properties** use their full name (Strength, Dexterity), but are shortened to their three-letter form (Str, Dex) for modifiers and saving throw proficiencies.
- **Conditions**: States are used for DnD's 15 basic conditions and are named exactly after their Basic Rules names except for Exhaustion. These basic conditions have no group name so they appear directly in the 'States' context menu when right-clicking a token. Additionally, `Dead`, `Stable`, `Dying` utility states are included in the ungrouped core states.
- **Exhaustion** is broken up into 5 states and placed in an 'Exhaustion' state group. Their names are `Exhaustion1` through `Exhaustion5`. Exhaustion level 6 is equivalent to death, so there is no additional state for that. 
- **Mechnical States**: Additional game mechanic states have been added to a special 'Mechanics' states group to ease gameplay and bookkeeping. These states are `Concentrating`, `Inspiration`, `Dodging`, `Turned`, and `Squeezing`.
- **Other States**: `AFK` and several other utility states for spells/effects are included in a "More" states group. Some of these are very flexible for use in your macros as generic buff/debuff/effect states. 'Shifted' for instance can represent Wild Shape, Rage, or a shifter's 'Shift' race feature. `Guidance` and `HitGuidingBolt` can be used for any generic buff/debuff. I hope you experiment with these and make your own.
- **Variable Names**: Most variable names in macros begin with a lowercase 'v'. This is because token property names can be used as variables in macros, which is confusing - this convention makes the difference clear. A few very short macros don't do this, especially ones inherited/derived from older frameworks.

## Gameplay Mechanics
### Advantage/Disadvantage
Advantage and disadvantage are generally achieved in Simple5e by simply clicking a macro button twice and choosing the high/low roll. This is *much* easier than building in advantage/disadvantage options into every single roll.
- **Customization Tip - Permanent Advantage on Initiative (or other actions)**: Some characters need to roll with advantage on every initiative roll. This is a very easy customization; simply edit that token's `Roll Initiative` macro and replace the `1d20` with `2d20k1` (this is a [dice expression](http://lmwcs.com/rptools/wiki/Dice_Expressions) that means 'roll two d20s and keep the highest'). If you want to be able to see what both dice rolls were, you can instead replace it with `max(1d20, 1d20)`, which is show both rolls in the tooltip. Note that once you make this customization, you should always use that token's `Roll Initiative` macro instead of selecting the token and clicking the *Campaign* initiative macro. This tip of course can be generalized to any Save, Skill, or Attack roll macro that should always be rolled with advantage.
- **Customization Tip - Conditional Advantage on Skills or Saving Throws**: Skills and Saving throws sometimes are granted advantage in certain circumstances, like Con Saves vs. Poison for Dwarves or Stealth rolls on Hide when wearing a Cloak of Elvenkind. Simply writing these conditions into the appropriate macros as a reminder can be helpful, like follows: `/me rolls a Constitution saving throw: [t: 1d20 + ConMod + (Proficiency * ConSave)] (Adv. vs Poison)`. Then when this macro is rolled, the player will be reminded to roll twice if appropriate. 
- **Customization Tip - Advantage on Concentration**: See [Concentration](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#concentration) for this tip.

#### Inspiration
Inspiration is a valuable source of advantage for players. To help players remember they have an inspiration available, there is an `Inspiration` campaign macro which toggles a bright green dot on the top left of the token. When they use or gain inspiration, simply toggle the dot by clicking the macro.

### Health Bars
Simple5e ships with 2 health bars. They look identical, but function slightly differently. In all places where one is set, the other is also unset, so they are never visible at the same time. They can be viewed and configured in `Edit > Campaign Properties > Bars`.
-`Health` is a continuous, normal health bar. The bar is only shown if a player's hit points are below their effective maximum. Note that the bar will be displayed if the character is missing any hit points regardless of temporary HP, so sometimes it can appear totally full - this is a signal that the character is in fact damaged, despite temporary HP.
   - **Related Macros**: The `Heal Damage`, `Take Damage`, and `Death Save` token macros can all trigger and update this bar. The `Heal NPC`, `Damage NPC`, and `Tweak` campaign macros also update this bar. 
   - **Note* The Heal/Damage NPC macros only update this bar if it is already visible on a token to prevent accidentally sharing precise NPC HP with the players.
-`Health (Approximate)` is a special bar to display imprecise NPC health as an indication of their general condition. 
   - **Related Macros**: The `Heal NPC` and `Damage NPC` macros both will set and update this bar if a token is below full health, *unless* the regular `Health` bar is already displayed on the token. In that case, the regular `Health` bar will continue to be updated. 
   - **Customization Tip**: To only show the bar at 'full' or 'half' like 4e's 'Bloodied' mechanic, change the bar's increments to '3'. This makes the bar only change at full, half, or empty.
   - **Advanced Customization Tip - Smarter Application of Approximate Health Bars**: The default logic is deliberately simple. However, players can actually use the Heal/Damage NPC macros on their own tokens, which helps with hirelings, pets, and familiars - and the approximate bars may cause them confusion. You can update the approximate bar logic to check the owners of the current token and display the accurate bar if the token is owned by 'All' or any connected players (make sure to exclude GMs!). This tip can be used with [Merudo's Spell Library](https://github.com/Merudo/spell-library) to make healing and damage always use the best available bar for each token (see the last lines of the `healDamage` and `takeDamage` macros on `Lib:SpellLibrary`).

### Concentration
Concentration is shown by a bright cyan dot on the top right of a token image. Concentration checks are *not* automatically rolled on tokens with Concentration set. This is a deliberate choice so if an incorrect amount of damage is assigned, the player doesn't have to reset concentration or re-roll concentration manually. Rather, players should click the `Concentration` button and enter the damage they took to roll their saving throw with the correctly calculated DC.
- **Related Campaign Properties**: The `Concentrating` state shows whether or not a token is concentrating, and the `Concentration` token property is intended to be text naming the spell or effect the character is concentrating on.
- **Related Macros**: The `Concentration` token macro can set the Concentration state and property, roll a saving throw, and clear concentration without a roll. The `Concentrat.` campaign macro can set and clear the Concentration state and property. The `Remove All` campaign macro clears both the Concentration state and property.
- **Customization - Advantage on Concentration**: Some characters get advantage on maintaining concentration on a spell, but this macro cannot easily be rolled twice since it clears the state if the player fails the roll. Adding permanent advantage to the `Concentration` macro on a token can be done by replacing the `1d20` on line 30 of the macro to `2d20k1`. You could instead add checkboxes or radio buttons for both advantage and disadvantage, and consider going further correctly display each of two rolls in the tooltip for the player.

### Initiative
For combat or other calls for initiative, Players can roll their `Roll Initiative` token macro add themselves to initiative. DMs can select a representative NPC (or all NPCs) and click the `Roll Initiative` campaign macro to add them as well. For advantage on initiative, see the tip under [Advantage/Disadvantage](https://github.com/melek/Simple5e/wiki/Rules-and-Gameplay-Implementation#advantagedisadvantage).

Also, **initiative is not just for combat**! If my players are having trouble coming up with what they want to do next, I sometimes have them 'roll initiative' and go through them one by one, asking what they want to do to help push the story forward.

#### Readied Actions
DnD 5e allows players to ready an action on their turn. This is simulated in Simple5e using the 'Hold' toggle in the initiative window, which displays 'held' tokens on the right-hand side. 
- **Related Token Property**: The `ReadyAction` token property that is meant for text describing the trigger and action held. It is only set
- **Related Macros**: The `Ready Action` token token macro allows players to set a trigger and action if it is their turn in the Initiative. If it is not their turn, it will either 'trigger' their readied action by outputting it to chat and removing their initiative hold. If there is no initiative set, the button will clear our any readied action text that might be lingering on the token. The `Remove All` Campaign macro clears the `ReadyAction` token property (though it doesn't clear any current initiative hold).
- **Gameplay Tip**: Non-cantrip spells which are held are technically spent, even if the readied action is not used; if you are using the Custom Counters system to track spells, either you or the player must decrement the correct counter when readying an action.

#### Ending Turns
Each player can end their turn with the `End Turn` macro to signal that they are done, but DMs may also advance the initiative with the 'Next' button in the initiative window - there is no disadvantage to doing so, since Simple5e doesn't do anything special regarding tracking spell or effect durations, and that is left up to each DM to decide how they want to do that.
- **Related Macros**: The `End Turn` token macro advances the initiative, but only works if it is the token's current turn in the initiative window. 

#### Approaches to Initiative
- The `Ready Action` and `End Turn` macros only work if you are keeping current initiative updated in the Initiative window. If you don't plan to use MapTool's built-in initiative window to track initiative, you can likely ignore (or even consider removing) these macros.
- The 'Ready Action' and 'End Turn' macros allow players to help the DM significantly during combat to know when they are done with their turn and what they plan to do, but it takes some coaching and patience for a group to use them effectively. Let your players know you'd like them to use them, and patiently remind them to use the buttons during play. Some DMs prefer to advance initiative themselves and click players' `Ready Action` buttons themselves (or simply 'hold' the token without setting `ReadyAction`). All these are fine ways to play!

## Basic Rules Topics
The rest of this article roughly follows the [DnD Basic Rules](https://www.dndbeyond.com/sources/basic-rules/) and discusses Simple5e implementation along the way.

### Character Creation
Simple5e does not do character creation. You can roll a character by hand or by using a tools like [DnD Beyond](https://www.dndbeyond.com/), then use the `Configure` Campaign Macro to attach each character's basic attributes and proficiencies to a token.

### Attributes
Attributes are assumed to be fully modified with all bonuses applied. There are 12 token properties that deal purely with attributes, 6 for the attributes themselves and 6 for their modifiers:
- Attribute scores are stored as token properties of the full attribute name - `Strength`, `Dexterity`, etc.
   - **Related Macro**: Attribute scores are set manually when using the `Configure` Campaign macro.
- Attribute modifiers are stored as token properties with the three-letter attribute and 'Mod' - `StrMod`, `DexMod`, `ConMod`, `IntMod`, `WisMod`, and `ChaMod`. By default these are calculated automatically according to standard rules and should note be changed on individual tokens.

#### Advanced Customization Tip - Calculated Attributes
If you want to start storing equipment or racial bonuses for attributes in token properties, you could use the built-in attribute token properties as the base score and then add 2 additional sets: 
   - `AttBonus` properties, which could further calculate bonuses based on equipment, spells, and/or racial bonuses. These could be separate, such as `AttBonusRacial`, `AttBonusEquipment`, and `AttBonusTemp`. 
   - `eAttribute` properties which combine the base scores and all bonuses
   Once these additional properties are added, you should update the Attribute Modifier property default values to use the new `eAttribute` to calculate their value. For instance, you might have the following properties for a token's modified Strength score. This example uses a string-list property called 'AttBonusRaces' and a JSON object property named `AttBonusesRacialJSON` to define racial attribute bonuses:
      - `Strength: 10 # Set during token configuration`
      - `StrBonusRacial: [r, if(listContains(AttBonusRaces, TrueRace)): json.get(AttBonusRacialJSON, TrueRace); 0]`
      - `eStrength: Strength + StrBonusRacial`
      - `StrMod:[r: floor(eStrength / 2 - 5)]`

### Race
Race in Simple5e does *absolutely nothing* out of the box mechanically. All racial attribute and skill bonuses are expected to be baked into the character when the token is configured using the `Configure` Campaign macro. There are 2 token properties which deal with race:
- `Race` is a token's apparent race, and is displayed on the hover statsheet. It is set to `{TrueRace}` by default. 
   - **Usage Tip**: You can set this value to a different race in case the token's race is disguised.
   - **Usage Tip**: Add a two- or three-word description instead of a race name for exotic creatures that the players may not recognize. 
   - **Usage Tip**: Clear this value if you want to obscure a token's race from the players entirely.
- `TrueRace` stores text matching the token's species/race. I recommend always entering the full race name with capitalization as it appears in the source book. 
   - **Related Macro**: This property is set is when using the 'Configure' Campaign macro. 
   - **Macro-writing Tip**: If you create any macro logic depending on race, use this property - and ensure you are consistently using the correct, capitalized name for each token's race.

### Class
Class in Simple5e only serves to determine Hit Die and Character Level. Similar to Race, there are two properties which deal with class:
- `Class` is a token's apparent class, and is displayed on the hover statsheet. It is set to `{TrueClass}` by default.   
   - **Usage Tip**: You can set this value to a different class in case the token's class or job is disguised and should appear differently to players.
   - **Usage Tip**: Clear this value if you want to obscure a token's class from the players entirely.
- `TrueClass` stores text matching the token's class. When entering this property manually, I recommend always entering the full class name with capitalization as it appears in the source book.
   - **Related Macro**: This property is either automatically generated or manually set when using the `Configure` Campaign macro.
   - **Usage Tip**: Multi-class characters have their class levels automatically added to their `TrueClass` (e.g. Fighter 5/Rogue 1). When creating NPCs with normal classes, you may want to manually set this value without the class levels (e.g. Fighter/Rogue) when using the `Configure` campaign macro.
   - **Usage Tip**: If it is obvious to players, you can put an NPC's job such as 'Baker' or 'Guard' in this field to provide players with a bit of flavor text when they mouse-over a token.
   - **Macro-writing Tip**: Use the 'Classname' Token properties in macros written that check for class. For instance, a Fighter's *Second Wind* ability heals 1d10 plus Fighter level - in a macro that roll can be written simply as `[1d10 + Fighter]`.

Once the new token properties are configured in Campaign Properties, update the `Configure Token` GM macro so you can add any arbitrary attribute bonuses when configuring a token. Be careful - a scheme like this can add a lot of power, but also a lot of complexity!

### Saving Throw Proficiencies
Saving throw proficiencies are in six token properties named with the three-letter attribute name plus 'Save' (e.g. `StrSave`, `DexSave`). The values are either 0 (Untrained/not proficient), or 1 (proficient). These values are then multiplied by the calculated `Proficiency` score for the token to determine bonuses.
- **Related Macros**: The 'Saving Throws' token macro group has the six standard saving throws labelled with the three letter attribute in all caps (`STR`, `DEX`, `CON`, `INT`, `WIS`, `CHA`), an additional `Concentration` saving throw button which is based on Constitution, and a `Death Save` macro which roll and track death saving throws according to SRD rules.
- **Gameplay Tip**: These buttons are color-coded by attribute, as are skills which depend on that attribute.
- **Gameplay Tip**: These buttons each have a dynamic tooltip to let you see their calculated bonus.
- **Customization Tips - Advantage/Disadvantage**: See the 'Advantage/Disadvantage' section for tips on setting advantage and disadvantage on saving throws.

### Skill, Tool, and Vehicle Proficiencies
The basic 15 skill proficiencies each have a token property named after them, with spaces removed and all words capitalized (e.g. `AnimalHandling`, `SleightOfHand`). The values are either 0 (Untrained/not proficient), 1 (proficient), or 2 (expert/double proficiency). These values are then multiplied by the calculated `Proficiency` score for the token to determine bonuses.
- **Related Macros**: The 'Skill Checks' token macro group has the 15 standard skills, named precisely as they are in the basic rules.
- **Gameplay Tip**: These buttons are color-coded by attribute, as are skills which depend on that attribute.
- **Gameplay Tip**: These buttons each have a dynamic tooltip to let you see their calculated bonus.
- **Gameplay Tip**: To roll a skill with a nonstandard attribute (like Strength with Intimidation), You can use the Character Sheet to view your raw bonus to a skill without the attribute added in. Then roll a 1d20 and add the corrected bonus. If you frequently roll certain skill checks with non-default attributes, consider customizing those skill macros to let you select an attribute when you click it, or creating a second version of the skill button using the alternative attribute.
- **Customization Tip - Adding Tool and Vehicle Proficiencies**: Tool and vehicle proficiencies are very easy to add by duplicating and customizing a skill button. I recommend duplicating a skill macro that uses that same attribute you will generally use so your attribute color scheme matches, and setting the 'Sort' value on the macro to 'Tools' or 'Vehicles' so they sort after the basic skills. Be sure to update tooltips as well as the macro commands when copying macros.
- **Customization Tips - Advantage/Disadvantage**: See the 'Advantage/Disadvantage' section for tips on setting advantage and disadvantage on skill checks.
- **Customization Tip - Jack of All Trades**: Bards have a feature which adds half their proficiency bonus to all untrained skill checks. To implement this customization, check out the [Adding Bard's Jack of All Trads](https://github.com/melek/Simple5e/wiki/Customizing-Simple5e:-Adding-Bard's-'Jack-of-all-Trades') article.

## Thanks for reading!
My aim with Simple5e is to help people play the world's greatest roleplaying game with MapTool with less friction and more fun, while learning about MapTool and how to make it your own for DnD and many other games. Hopefully this page helps explain my design decisions a little bit, and gives you ideas on how to extend and customize your Simple5e game!