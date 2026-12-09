# DTV
EQ2 Descent to Val'Zyroth (DTV) cast stacks - live, Lv 135

From DTV on the stacks are for the **new OgreBot** (native Ogre). A pack downloaded from
[isxjhub.com](https://isxjhub.com) holds:
- `New OgreBot/EQ2Save_Hub_DTV_<Class>.json`, the stack
- `Namehere_DTV_<Class>.aa`, the class's AA build when it has one
- `How to install.txt`, the same as this page

(The packs in this repo also carry `EQ2Save_Hub_DTV_<Class>.xml`: isxjhub.com's cast-order view and stack
editor read it. Downloads from isxjhub.com leave it out.)

**New OgreBot:** copy the `.json` into `C:\Program Files (x86)\InnerSpace\Scripts\OgreSave\EQ2\OgreBot\Profiles\Import`,
then OgreBot's **Admin** tab: **Refresh List**, click it under **Profiles you can import**, **Import Profile**.

**With ISXJQB:** type `jb csimport DTV` in game; it takes your class's stack from isxjhub.com and imports it for you.

**AA build:** put the `.aa` in your EverQuest II folder named `<your character>_<build name>.aa`
(the AA window lists the files that start with your character's name), then **Load** it in the game's AA window.

**Group play:** every DTV stack shares one group burn window, the allow tag `SquadAllow` (group members, 20 s).
Each DPS class's burst opener raises it, and the support abilities that belong in a burn listen to it: the
enchanter's Temporal Mimicry on your DPS, the bards' and dirges' raid buffs, the berserker / guardian / inquisitor /
bruiser / mystic temps. Whoever is in the group, the bursts line up. The enchanter's mimic also answers the
`FFUMimic` call (`oc !ci -AbilityTag all FFUMimic 10 Allow -g ${Me.Name}`).

Also in every stack: the DTV pre-order pet (Pilbippi Mudpuppy), the DTV mount / mercenary / familiar infusions
(Kartis Literati, Spirit of Arcanna'se, Cult of Vul), Summon: Beloved of Bristlebane as the deity pet, and the
buffs at the bottom of the stack.

InnerSpace installed somewhere else? Use your own InnerSpace folder in the paths above.
More on [isxjhub.com](https://isxjhub.com).
