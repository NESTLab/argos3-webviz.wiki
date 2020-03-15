The ARGoS3-Webviz contains a http server and a websockets server.

Http server is used to control the simulation. (It will in future be used to integrate Lua script editor).
Websockets server is used to broadcast the experiment state.

The implemented Websockets protocol is very basic, and hence may not be used with something complex like `sockets.io`. You can develop a client application in any technology given it can communicate to Argos3-webviz over websockets.

## Connecting to server
A websocket client can connect to the server with its IP and port (Note: the port is what is defined in the experiement.argos file. Default: 3000). ex: `ws://localhost:3000`

By default, when no get parameters are defined, the client is `subscribed` to all the topics listed below,
 - broadcasts
 - events
 - logs

The client can selectively `subscribe` to all or any topics while connecting like,
- `ws://localhost:3000?broadcast`
- `ws://localhost:3000?events,broadcast,logs`


Every message on any topic will be of type "JSON" (with MIME-TYPE `application/json`) like,
```json
{
    "type": "broadcast",
    "...": []
}
```
where type can be anyone of `broadcast`,`event`,`log`

**NOTE:** topic names are plural (broadcasts, events, logs) and each message-type is singular (broadcast, event, log)

### Topic: broadcast
Messages on the topic `broadcast` contains the full experiment state, which is emitted at the rate defined in experiment file by parameter `broadcast_frequency` (default: 10 Hz).

Format:
```json
{
   "type": "broadcast",
   "arena":{
      "center":{
         "x":0.0,
         "y":0.0,
         "z":0.0
      },
      "size":{
         "x":5.0,
         "y":5.0,
         "z":1.0
      }
   },
   "entities":[
      {
         "id":"wall_north",
         "is_movable":false,
         "orientation":{
            "w":1.0,
            "x":0.0,
            "y":0.0,
            "z":0.0
         },
         "position":{
            "x":0.0,
            "y":2.0,
            "z":0.0
         },
         "scale":{
            "x":4.0,
            "y":0.1,
            "z":0.5
         },
         "type":"box"
      },
      {
         "id":"fb0",
         "leds":[
            "0x000000",
            "0x000000",
            "0x000000",
            "0x000000",
            "0x000000",
            "0x000000",
            "0x000000",
            "0x000000",
            "0x000000",
            "0x000000",
            "0x000000",
            "0x000000"
         ],
         "orientation":{
            "w":0.17354664003293813,
            "x":-0.0,
            "y":-0.0,
            "z":-0.9848256514395215
         },
         "points":[

         ],
         "position":{
            "x":1.0,
            "y":0.0,
            "z":0.0
         },
         "rays":[
            "false:0.0843093,0.0110995,0.06:0.183454,0.0241521,0.06",
            "false:0.0843093,-0.0110995,0.06:0.183454,-0.0241521,0.06"
         ],
         "type":"foot-bot"
      },
   ],
   "state":"EXPERIMENT_PLAYING",
   "steps":24692,
   "timestamp":1584200000000

}
```
`Entities` is list of all the entities in the experiment, the JSON format of which is not standard, and may be different to make the size of final JSON payload small. Though, all of the default entities defined in project follow the same format.
