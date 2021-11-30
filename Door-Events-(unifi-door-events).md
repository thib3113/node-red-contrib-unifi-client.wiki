This node will check for Door events on Unifi access . You can call it, and it will send a message .

To configure it, you just need to configure the current controller .

## Basic use

This node need a "clock", so you need to add an `inject` node before, sending msg periodically . 

To test and or debug, you can use the buton to check manually .

![basic flow example screenshot](https://github.com/thib3113/node-red-contrib-unifi-client/blob/main/documentation/unifi-door-events/door-events-default.png?raw=true)

## More Advanced use

Sometimes, you need to choose from when you want to check the events, or you want to use the same timer for all, so, you can send a msg containing `until` . `until` need to be a millisecond timestamp . 

Here is an example : 

![advanced use example screenshot](https://github.com/thib3113/node-red-contrib-unifi-client/blob/main/documentation/unifi-door-events/door-events-advanced.png?raw=true)

the function block contain this code : 
```
//create msg.until
msg.until = flow.until || Date.now()
//update current until value
flow.until = Date.now()

return msg;
```