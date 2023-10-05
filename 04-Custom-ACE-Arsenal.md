When `#admin` is looking at a crate, in ACE Self-Interaction menu there will be an option to make this crate an arsenal:

<img src="https://github.com/drzdo/arma3-persistent-campaign/assets/146330747/f2e79f1a-8cb5-4dbe-9665-c2ae316b10ff" width=500>


or you can run

```sqf
[cursorTarget] call zdo_arsenal_fnc_makeArsenalGlobal;
```

while looking on a crate.

After you do that:
- this crate gets an ACE Interact option to open an ACE Arsenal
- ACE Arsenal is bound to the crate's content. If there is at least one item of any type - this item becomes a virtual item in the Arsenal.

Basically, the crate becomes a container where each item is actually _stored only once_.

Also, when the player is looking at this crate, there is an option to load items from the nearest vehicles to the arsenal.

Why did I decide to implement the arsenal this way?

- using **just inventory** is not so visually stimulating for players, arsenal is better in this regard
- using **unlimited arsenal** provides too many options (especially, if you are using something like 3CB Factions)
- using **limited arsenal** (like the one in Antistasi) implies grind which can eventually make the game boring. Sort of, hey, you got 10 AKs, but you've died 10 times while assaulting the outpost, now go get 10 more AKs. Nah, boring.

I think this is a pretty good middle ground especially for a custom made campaign: player have to get the item only once. But again mission maker can adjust this.

Game master needs to make the inventory “an arsenal” only once - the fact that this crate is an arsenal is also persistent.

Also, vehicles can become an arsenal as well:

![image](https://github.com/drzdo/arma3-persistent-campaign/assets/146330747/082bbeac-3fcf-4735-8170-6bc6e9af6937)
