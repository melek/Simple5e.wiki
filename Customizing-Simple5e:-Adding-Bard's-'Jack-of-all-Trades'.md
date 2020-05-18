Simple5e doesn't handle every class feature natively, which is what makes it so approachable. Custom Counters add a lot of flexible tracking functionality to try and make up for this.

Unfortunately, some abilities just have to be considered in the code. Bards get 'Jack of All Trades' at level two, allowing them to add half their proficiency bonus to any skill they aren't proficient in.

Using the 'Macro Search & Replace' utility in the GM panel (The Simple5e 2.0+ version), you can effectively fix all the skills and tooltips for the character. Once that is complete, the Character Sheet can also be updated to produce the correct roll.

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

Voila! The command is corrected. Next, we need to correct the Tooltips.

## Update Skill Macro Tooltips
Unfortunately, the tooltips are a harder problem. To correct the tooltips, you must create a macro on the token and run it.

I will create a macro for this, coming soon!

## Update Character Sheet Skill Processing
This is the easiest of the three, but involves customizing the character's Sheet macro which can feel a bit daunting.

I will create instructions for this, coming soon!