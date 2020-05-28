Simple5e attempts to offer the core mechanics for Dungeons & Dragons 5th edition *without implementing class or race specific rules, and instead making individual tokens easy to modify with relatively simple on-token macros. This is done by making a few assumptions about how a DM will run their table, and this page helps clarify how to play with Simple5e, the assumptions it makes on behalf of the DM, and how to customize it to your preferences.

This guide will cover rules in the same format as the [DnD Basic Rules](https://www.dndbeyond.com/sources/basic-rules/).

<details><summary><strong>Click Here to read Notes on naming conventions in Simple5e</strong></summary>
<ul><li>Most of the normal Simple5e Token property names are fully written out and capitalized. The exceptions are:<ul> 
<li>`CharLevel` means 'Character Level'. This property is not named simply 'Level' to avoid possible confusion with spell levels, class levels, etc. in macros.</li>
<li>`HP` stands for Hit Points, `Temp` is short for `Temporary`, `Max` means 'Maximum', and `AC` stands for Armor Class.</li>
<li>`eHP` and `eMaxHP`, where the 'e' stands for 'Effective' - which is the effective total hit points (normal + temporary) in either case.</li>
<li>`Mod` stands for 'Modifier'.</li>
<li>`libVersion`, `libSettings`, and `libDefaults`, where the 'lib' stands for 'Library'. These properties are used by the Simple5eHelp library token.</li>
<li>`mName`, `mSpeed`, `mPerception`, `mCR`, where the 'm' stands for 'Monster' and 'CR' stands for 'Challenge Rating'. These properties are all included for compatibility with Bobifle's Drop-in 5e Monster tokens.</li></ul></li>
<li>Most variable names in macros begin with a lowercase 'v'. This is because token property names can be used as variables in macros, which is confusing - this convention makes the difference clear. A few very short macros don't do this, especially ones inherited/derived from older frameworks.</li>
<li>Class and skill property names follow the exact name in the basic rules (plus the Artificer class name from Eberron: Rising from the Last War). Since property names cannot contain spaces, spaces are removed with any succeeding words capitalized, so the Sleight of Hand skill becomes `SleightOfHand`.</li>
<li>Attribute properties use their full name (Strength, Dexterity), but are shortened to their three-letter form (Str, Dex) for modifiers and saving throw proficiencies.</li></ul>
</details>

## Character Creation
Simple5e does not do character creation. You can roll a character by hand or by using a tools like [DnD Beyond](https://www.dndbeyond.com/), then use the `Configure` Campaign Macro to attach each character's basic attributes and proficiencies to a token.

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
   - `StrBonusRacial: [r, if(listContains(AttBonusRaces, TrueRace)): json.get(AttBonusRacialJSON, TrueRace); 0] # From here down, all values are the default in Campaign Properties`
   - `eStrength: Strength + StrBonusRacial`
   - `StrMod:[r: floor(eStrength / 2 - 5)]`
   Once the defaults are configured in Campaign Properties, remember to update the `Configure Token` GM macro so you can add any attribute bonuses. You can see how a scheme like this can add a lot of power, but also a lot of complexity.!

### Saving Throws
TODO

#### Death Saving Throws
TODO