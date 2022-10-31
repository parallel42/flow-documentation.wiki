# Default functions
Since this is javascript, anything outside of the following default functions will execute as soon as it is loaded. In flow, this occurs 20 seconds after the UI is loaded or when the user triggers execution of the script.

## ``run()``
*"run"* will execute when the user clicks the tile or uses the Concierge via Flow.
 - Returning a duration (in ms) will delay the closure of the flow wheel by the specified duration. 
 - Returning ``true`` leaves flow open.
 - Returning ``false`` closes flow immediately.
 - Omitting the return will default the close duration to 500ms.
```js
run(() => {
  return 1500; 
}
```

## ``exit()``
*"exit"* will execute before the script is reloaded or deleted. For the good of everyone, please be diligent and clear your loops, intervals and timeouts here.

```js
exit(() => {
  // your exit code here
}
```

## ``state()``
*"state"* will automatically execute every 500ms and updates the content of the script's tile. MDI icons are supported here (e.g. mdi:airplane). A full list of icons is available here: https://pictogrammers.github.io/@mdi/font/6.9.96/
```js
state(() => {
  return 'mdi:lightbulb-on:Overlayed Text';
}
```

## ``info()``
*"info"* will automatically execute every 500ms and updates the content shown in the center circle when the tile is hovered. MDI icons are not supported here.
```js
state(() => {
  return 'Engine on';
}
```

## ``twitch_message(message)``
If the Twitch integration is enabled by the user in the Flow settings, chat messages will come through *"twitch_message"*. If the user specified a command via the script settings, this will only execute if the command is found within the message. Otherwise, every message will come through.
```js
twitch_message((message) => {
  const example_message = {
    "tags": {
      "badge-info": {
        "founder": "51"
      },
      "badges": {
        "moderator": "1",
        "founder": "0",
        "bits": "1000"
      },
      "color": "#65C47F",
      "display-name": "runshotgun",
      "emotes": null,
      "first-msg": "0",
      "id": "9dcf58b7-e6a8-484d-9c16-280f2d384c4f",
      "mod": "1",
      "returning-chatter": "0",
      "room-id": "91420958",
      "subscriber": "1",
      "tmi-sent-ts": "1666907326935",
      "turbo": "0",
      "user-id": "84610723",
      "user-type": "mod"
    },
    "source": {
      "nick": "runshotgun",
      "host": "runshotgun@runshotgun.tmi.twitch.tv"
    },
    "command": {
      "command": "PRIVMSG",
      "channel": "#theskyloungetv"
    },
    "parameters": "Looking good!"
  }
}
```
Note that the tags structure is where the magic happens. Tags are defined or not depending on the type of message that went through. Here are a few examples:
```js
// Bits
"bits": "10"

// Resub
"msg-id": "resub",
"msg-param-cumulative-months": "8",
"msg-param-months": "0",
"msg-param-multimonth-duration": "0",
"msg-param-multimonth-tenure": "0",
"msg-param-should-share-streak": "0",
"msg-param-sub-plan-name": "Channel\\sSubscription\\s(oohcando)",
"msg-param-sub-plan": "Prime",
"msg-param-was-gifted": "false",
"subscriber": "1",
"system-msg": "runshotgun\\ssubscribed\\swith\\sPrime.\\sThey've\\ssubscribed\\sfor\\s8\\smonths!"

// Highlighted message
"msg-id": "highlighted-message"
```
Fore more info on the Twitch integration, please refer to the official api documentation here: https://dev.twitch.tv/docs/irc/example-bot


<sup>//</sup># 