# Automatic setting of the TFAR SW frequency

When player respawns, likely the first thing will be interaction with closest `zdo_arsenal` and picking a kit.

And then player has to set frequency on a TFAR radio. It is cool to do first three times, but soon it becomes a chore.

The solution is: when arsenal is closed, the taken TFAR radio is reset to the frequency marked on the map. The map marker should start with `Freq SW ` and then goes the frequency:

```
Freq SW 53.4
```

![image](https://github.com/drzdo/arma3-persistent-campaign/assets/146330747/b04bf4c2-2dc9-42be-9a34-b6550c5838e7)

# Making slightly wounded on respawn

The idea is to make respawns slightly more harsh. When player gets respawned, random wounds are applied to some body parts.

![image](https://github.com/drzdo/arma3-persistent-campaign/assets/146330747/41ab0583-f751-4b57-b597-c3a005cab453)

Not a big gameplay change though, but may make some players who tend to respawn more often do it less frequently.
