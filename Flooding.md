## IRSSI
###### Global
```
/set cmd_queue_speed 0msec (global)
/set cmds_max_at_once 0 (global)
```
###### Network Specific
```
/network add -cmdmax 0 -cmdspeed 0msec <network_name>
```

Note: Change 0 to 10 for safe flood rates on networks like EFNet.

## HexChat/xChat
```
/set net_throttle 0
```

## WeeChat
###### Global
```
/set irc.server_default.anti_flood_prio_high 0
/set irc.server_default.anti_flood_prio_low 0
```

###### Network Specific
```
/set irc.server.<network_name>.anti_flood_prio_high 0
/set irc.server.<network_name>.anti_flood_prio_low 0
```

**Note:** Change 0 to 2 for safe flood rates on networks like EFNet.

## ZNC
```
/msg *controlpanel setnetwork floodburst $me $network 0
/msg *controlpanel setnetwork floodrate $me $network 0
```