# Basics
There is quite a lot involved with creating a Skill Template. The template is what loads the skill into the game but the brains behind the skill itself will be stored in a script. This script can be located in your _./database/server/scripts_ directory or in _Hades.Server.Base.Storage.locales_.

Populate your template accordingly and drop it into the _./database/server/templates/skills_ folder and you're good to go.

# Template Attributes
| Attribute | Example | Info |
| :--- | :--- | :--- |
|"$type"| "Darkages.Types.SkillTemplate"| Type of Template |
|"Buff" | See Buff section below for examples | |
|"Cooldown" | 1 | Number of seconds the cooldown is for Skill |
|"Debuff" | See Debuff section below for examples | |
|"FailMessage" | "You can't do that." | Specify fail message |
|"Icon" | 49 | The ID of the icon that you wish to represent the Skill|
|"LearningRequirements"|See LearningRequirements section below for examples | |
|"LevelRate"|0.02|The rate at which the skill levels|
|"MaxLevel"|100|The max level the skill can reach|
|"MissAnimation"|0|Animation to show when Skill misses|
|"NpcKey"|"Martial Arts Trainer"||
|"Pane"| 1 | 0 = Inventory, 1 = Spells, 2 = Skills, 3 = Tools|
|"PostQualifers"|0|0 = Break Invisibility, 1 = Ignore Defense, 3 = None|
|"Prerequisites"|See Prerequisites section below for examples||
|"ScriptName"|"Charge"|Name of the script|
|"Sound"|45|Sound to play when using skill|
|"TargetAnimation"|274|Animation to show on target when skill is used on a target|
|"TierLevel"|0||
|"Type"|1|0 = Assail, 1 = Ability|

## Buffs
| Attribute | Example | Info |
| :--- | :--- | :--- |
|"Name"|"Claw Fist"|Name of buff|
|"Length"| 9 | Length the buff last in seconds|
|"Icon"|13|Buff Icon for right side buff bar|
|"value"|0|unsure of use|
|"Cancelled"|false|unsure of use|

## Debuffs
| Attribute | Example | Info |
| :--- | :--- | :--- |
|"Name"|"SkillName"|Name of buff|
|"Length"| 9 | Length the buff last in seconds|
|"Icon"|13|Buff Icon for right side buff bar|
|"Animation"|33|Id of Animation to show when applying Debuff|
|"value"|0|unsure of use|
|"Cancelled"|false|unsure of use|

## Prerequisites
| Attribute | Example | Info |
| :--- | :--- | :--- |
|"Class_Required"|"Peasant"|Class required to learn|
|"Con_Required"|5|Amount of con required to learn|
|"Dex_Required"|5|Amount of dex required to learn|
|"Int_Required"|5|Amount of int required to learn|
|"Str_Required"|5|Amount of str required to learn|
|"Wis_Required"|5|Amount of wis required to learn|
|"ExpLevel_Required"|10|Level required to learn|
|"Gold_Required"|1000|Amount of gold needed to learn skill|
|"Skill_Required"|"Assail"|Skill required to learn current skill|
|"Skill_Level_Required"|10|Skill(Assail) required level to learn current skill|
|"Skill_Tier_Required"|0|unsure of use|
|"Spell_Required"|"beag cradh"|Spell required to learn current skill
|"Spell_Level_Required"|10|Spell(beag cradh) required level to learn current skill|
|"Spell_Tier_Required"|0|unsure of use|
|"Stage_Required"|0|Class = 0, Master = 1, Pure = 2, Sub = 3, Forsaken? = 4|
|"Areas_Visited_Required"|[500, 250, 100]|Not currently implemented yet|
|"Quests_Completed_Required"|[QuestName1, QuestName2, QuestName3]|Quest by name that must be completed to learn skill|
|"Items_Required"|||

### Items_Required
| Attribute | Example | Info |
| :--- | :--- | :--- |
|"Item"| "Gargoyle Fiend's Skull"|Item required|
|"AmountRequired"|1|Amount required|

#Basics
As you can see, there is quite a lot involved with creating a Skill Template. The template is what loads the skill into the game but the brains behind the skill itself will be stored in a script. This script can be located in your database/server directory or in Hades.Server.Base.Storage.locales.

Populate your template accordingly and drop it into the ./database/server/templates/skills folder and you're good to go.