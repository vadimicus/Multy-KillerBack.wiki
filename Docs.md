Start guide:

### Server use Socket.io ###

## Socket Params ##

- url = http://hack.multy.io (or ws://hack.multy.io)
- path = /socket.io
- transport = WEBSOCKET

[Example](https://stackoverflow.com/questions/44015305/how-to-set-transports-for-socketio-in-android) of android socket.io setup params:

## Socket Events ##
```
"event:receiver:on"  //send client to become receiver
Expected JSON:
{"user_id":"some_string_user_id","currency_id":0,"amount":123456567,"user_code":"123456"}
!!!! USER_CODE is the STRING !!!!
```

```

"event:new:receiver"
	//EVENT_RECEIVER_ON_OK = "event:receiver:on:ok"
	EVENT_RECEIVER_OFF = "event:receiver:off"
	EVENT_SENDER_ON = "event:sender:on"
```

