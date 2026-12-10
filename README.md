# HauntedManor

Jacob meeting 12/10, additional things to do:
- Fix the Pistol animation sequences so the arms aren't in the middle of the screen covering it (Open the Anim Sequence, rotate the forearms or clavicles down, press S to create a keyframe)
- Cooldown for firing the gun
- Sound effects


list of polish left to do after meeting with jacob:
- fix gun to fit better in hands
- ensure gun is actually rotated to face direction it's shooting (center camera)
- launch character values in BP_WeaponHolder
- Delay while in air, disable movement afterwards
- Add simple gun effects so players can see where line ends
- Play Sound 2D node to hear when bullet is fired and when hits
- shooting cooldown. using a bool
- ensure scenes with the player have "BP_WeaponHolder" as default pawn class
- when interaction code is done, will no longer call "Initialize Wep" on BeginPlay, but when Interact is called from BP_WeaponBase 
