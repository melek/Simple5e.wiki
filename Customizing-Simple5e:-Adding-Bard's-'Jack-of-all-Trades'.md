Simple5e doesn't handle every class feature natively, which is what makes it so approachable. Custom Counters add a lot of flexible tracking functionality to try and make up for this.

Unfortunately, some abilities just have to be considered in the code. Bards get 'Jack of All Trades' at level two, allowing them to add half their proficiency bonus to any skill they aren't proficient in.

## Auto-update the Bard's token with a macro
I wrote a macro to help players quickly update Bard tokens to use half their proficiency bonus for all untrained skills. If you would rather fix it yourself, skip to 'Update Skill Macro Commands'.

1. [Download the Jack of All Trades macro](https://github.com/melek/Simple5e/raw/master/Utility%20Macros/Jack%20of%20All%20Trades.mtmacro).
2. Right click on the Bard token's macro panel (either by selecting or impersonating the token), and click `Import...`.
3. Select the macro you downloaded in Step 1.
4. Click the large `Jack of All Trades` macro button. You should get a bit of a delay and then text will appear in chat.
5. Delete the Jack of All Trades macro from the token. You're done!

Note that now instead of 'Untrained', hovering over an untrained skill will say 'Jack of All Trades' and then the bonus.

## Manually updating Bard tokens for 'Jack of All Trades'

Using the 'Macro Search & Replace' utility in the GM panel (The Simple5e 2.0+ version), you can effectively fix all the skills for the character. Once that is complete, the Character Sheet can also be updated to produce the correct roll.

The principle for all these fixes is that you can use the `max()` function to add either the skill's proficiency bonus, _or_ half that bonus rounded down - whichever is higher!

_Note:_ If your Bard player doesn't mind removing the 'Skill' macros from their selected panel, you could skip repairing those macros and only correct the character sheet!

_**Always use Macro Search & Replace on a _copy_ of the token you wish to update, so if there is a mistake you can delete the copy and try again.**_

## Update Skill Macro Commands
Select the token. If the Skills are in '3 column' mode, switch it to '2 column' mode before beginning from the Campaign Panel so the names are correct.

1. Click 'Macro Search & Replace' in the GM macro panel, entering the following:
2. Set 'Macros to search' to 'Macros I list below'
3. In 'Comma-separated list...' enter:<br>
`Acrobatics,Animal Handling,Arcana,Athletics,Deception,History,Insight,Intimidation,Investigation,Medicine,Nature,Perception,Performance,Persuasion,Religion,Sleight of Hand,Stealth,Survival`
4. In 'Macro Property to search' select 'command'
5. In the 'Search String' enter:<br>
`Mod + (Proficiency`
6. In the 'Replace String' enter:<br>
`Mod + max(floor(Proficiency/2), Proficiency`

Voila! The command is corrected. Unfortunately, the tooltips will be wrong using this method unless you write a macro to update them, or manually update untrained skill macros on the token. 

Alternatively, use the 'Jack of All Trades' macro linked in the previous subheading to fix the character sheet and all the tooltips and commands at once.

## Update Character Sheet Skill Processing

For the steps below, you can hit `Ctrl/Cmd + Shift + H` to access the search/replace bar in the macro editor to make it easier. Because of limitations to the Simple5e 2.1 and earlier 'Macro Search & Replace' utility, asterisks will not work in that tool so you'll have to edit lines these manually.

1. Edit the Bard token's `Sheet` macro.
2. Locate lines 89-92, `[vRollBonus...`
3. **Replace** line 89-92 with:
> ```
> 	[vRollBonus = vAttMod + " + max(floor(Proficiency/2), Proficiency * " + vSkillProf + ")"]
>	[vTooltip = "1d20 + " + vRollBonus + " = " + 
>		vRoll + " + " + getProperty(vAttMod) + " + " + if(getProperty(vSkillProf) > 0, Proficiency + " * " + getProperty(vSkillProf), floor(Proficiency / 2))]
>	[vRollresult = vRoll + getProperty(vAttMod) + max(floor(Proficiency/2), Proficiency * getProperty(vSkillProf))]
> ```
4. Locate line 457, `[h: vSkillBonus = vSkill * Proficiency + vMod]`
5. **Replace** line 457 with `[h: vSkillBonus =  max(floor(Proficiency/2), vSkill * Proficiency) + vMod]`

That's it, you're done! All untrained bonuses on the Skill sheet will appear with half the proficiency bonus, and clicking on them will perform the correct roll.