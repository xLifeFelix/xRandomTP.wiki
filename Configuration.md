
Default config:
```yaml
# xRandomTP Config. Please post feedback and bug reports on the spigot resource page!
# "useBorderasRadiusAroundPlayer" disables the border and lets players teleport around them using the two radii of the border!
CfgVersion: 1
border:
  perWorldSetting: false
  maxRadius: 5000
  minRadius: 200
  offsetx: 0
  offsetz: 0
  useBorderAsRadiusAroundPlayer: false
teleport:
  maxTries: 10
  cooldown: 30
  cost: 250.0
  nether:
    minHeight: 20
    maxHeight: 115
worlds:
  world:
    enabled: true
    nether: false
    border:
      maxRadius: 5000
      minRadius: 200
      offsetx: 0
      offsetz: 0
      useBorderAsRadiusAroundPlayer: false
  world_nether:
    enabled: true
    nether: true
    border:
      maxRadius: 5000
      minRadius: 200
      offsetx: 0
      offsetz: 0
      useBorderAsRadiusAroundPlayer: false
  world_the_end:
    enabled: false
    nether: false
    border:
      maxRadius: 5000
      minRadius: 200
      offsetx: 0
      offsetz: 0
      useBorderAsRadiusAroundPlayer: false
```

### `CfgVersion: X`
This should not be edited
### `border`
In this section you can configure the teleportation-border.
### `useBorderAsRadiusAroundPlayer`
If this is set to true then the offset will be ignored and the teleportation-border will be centered on the each player.
### `cooldown`
Here you can set the cooldown, if you don't want to use the cooldown please use the `xrandomtp.cooldown.ignore` permission. Setting the cooldown to 0 will still process cooldowns and not disable them.
### `cost`
Here you can set the cost for each use of the `/rtp` command.
### `maxTries`
If the plugin has trouble finding safe locations increase this number, but be aware that increasing it will have an influence on performance.
### `minHeight` & `maxHeight`
If a world is configured to use the nether algorithm, these will be the vertical limits. Keep in mind the nether is only 128 blocks high in comparison to the 256 of the overworld.
### `perWorldSetting`
If this setting is enabled border setting of the top section will be ignored and the border settings of each specific world will be loaded instead.
### `enabled`
This setting disables the plugin in the specific worlds.
### `nether`
This setting will change the normal algorithm to an algorithm that works in the nether.