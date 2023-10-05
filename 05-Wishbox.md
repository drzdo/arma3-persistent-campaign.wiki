Say, you play a custom Antistasi-like mission. It is a time to assault a heavily protected enemy outpost. As the result of this assault, you and your players likely want to get more advanced loot that they do not currently have. What are the options?

**Option A**: Zeus can just give a better loot when the next mission is started.

Viable, but immersion breaking. Players get more dopamine when they know that they will actually get the loot as the result of the operation.

**Option B**: Zeus can spawn a crate and put there whatever players say they want.
If you have more than two people playing - it becomes tedious, Zeus becomes a bottleneck.

**Option C**: Just loot whatever will be on the outpost.
Yeah, kind of Antistasi way. But if this is your third outpost - the loot will be pretty much the same as for the previous two ones since the opposing faction is the same.

**Option D**: The way I implemented this:

- Zeus spawns a crate (a wishbox)
- Players ACE-interact with that crate and temporarily get full ACE Arsenal
  
  ![image](https://github.com/drzdo/arma3-persistent-campaign/assets/146330747/e7742af6-7628-421b-ab90-04792729a363)

- They select the gear that they want to see in the outpost as a "trophy"
- Zeus may verbally impose some limitations
- When they are done with it and close ACE arsenal
  - they original loadout is restored
  - and whatever they have selected in ACE Arsenal gets added to the crate
  - Zeus potentially adds something cool to it as well or remove/replace something - though it’s better to talk with the players rather than just removing items unless it was agreed beforehand.
- then Zeus moves crate to the enemy base/outpost (or moves it by script that makes placing random - check out those as well)
- players go fight for the stuff they have personally picked

To make crate a "wishbox" run

```sqf
[cursorTarget] call zdo_arsenal_fnc_makeWishboxGlobal;
```

