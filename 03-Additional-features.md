# Custom ACE Fortify

There is a custom ACE Fortify configuration:
- No budget
- Big enough list of objects to place

Everything placed is persistent.

Example of a garrisoned house that is a good defence position:

<img src="https://github.com/drzdo/arma3-persistent-campaign/assets/146330747/a007ef18-9669-42af-bce9-2ae9854bf0b1" width=400>

All objects in the ACE Fortify list:

<img src="https://github.com/drzdo/arma3-persistent-campaign/assets/146330747/5dc5215a-e282-482a-808e-93ce2662bfa3" width=600>


# Flag on vehicles

`<missionfolder>\Functions\zdo\flag\flag.jpg` will be automatically assigned to ACE Rallypoint for independent faction.

While looking at a vehicle, a player can ACE Self-Interact to put this flag on a vehicle.

![image](https://github.com/drzdo/arma3-persistent-campaign/assets/146330747/c90ad26f-ee2d-4c9d-84ed-8d4c0e164b32)


# Portable flag pole

Players can place a portable flag pole using ACE Fortify.

![image](https://github.com/drzdo/arma3-persistent-campaign/assets/146330747/a39c190c-3e55-4675-b2f8-64849740573e)


Using ACE Self-Interaction (while looking on the flag pole) the flag can be set, raised or lowered.

Raise the flag to make the game more epic! Time to play music through the mic.

# Blood splatter

For each kill, a `simpleobject` is created with a blood splatter. Basically, when the next mission is started, every player is going to see where the most kills were on the map.

Example of a fight in Livonia (left) and how it looks like (right) when it was saved, loaded to 3den and then opened in a new mission based on that save:

![image](https://github.com/drzdo/arma3-persistent-campaign/assets/146330747/f76118c1-63d2-4156-bc0c-4bb822b26e75)


# Destroyed buildings

The fact that building is destroyed is also persistent:

![image](https://github.com/drzdo/arma3-persistent-campaign/assets/146330747/43d7ebf9-3136-41b0-8f30-ebf704de8879)


# Automatic setting of the TFAR SW frequency

When player respawns, likely the first thing will be interaction with closest `zdo_arsenal` and picking a kit.

And then player has to set frequency on a TFAR radio. It is cool to do first three times, but soon it becomes a chore.

The solution is: when arsenal is closed, the taken TFAR radio is reset to the frequency marked on the map. The map marker should start with `Freq SW ` and then goes the frequency:

```
Freq SW 53.4
```

<img width=300 src="https://github.com/drzdo/arma3-persistent-campaign/assets/146330747/b04bf4c2-2dc9-42be-9a34-b6550c5838e7">

# Making slightly wounded on respawn

The idea is to make respawns slightly more harsh. When player gets respawned, random wounds are applied to some body parts.

![image](https://github.com/drzdo/arma3-persistent-campaign/assets/146330747/41ab0583-f751-4b57-b597-c3a005cab453)

Not a big gameplay change though, but may make some players who tend to respawn more often do it less frequently.
