## Sim Variables
Simulation variables can be found in the documentation here:  
https://docs.flightsimulator.com/html/Programming_Tools/SimVars/Simulation_Variables.htm
\
Events can be found here:  
https://docs.flightsimulator.com/html/Programming_Tools/Event_IDs/Event_IDs.htm
\
\
Get a sim variable:
```js 
this.$api.variables.get(var_name, unit)
// Sim Variable: this.$api.toolbar.get('A:BRAKE PARKING POSITION', 'bool')
// L: Variable: this.$api.toolbar.get('L:P42_FF_SWITCH_TENT', 'number')
```
Set a sim variable:
```js 
this.$api.variables.set(var_name, unit, value)
// Sim Variable: this.$api.toolbar.set('A:LIGHT LANDING', 'bool', 1)
// L: Variable: this.$api.toolbar.set('L:P42_FF_SWITCH_TENT', 'number', 1)
// Event: this.$api.toolbar.set('K:PARKING_BRAKE_SET', 'bool', 1)
```

## Toolbar
Get the list of panels available in the sim's toolbar:
```js 
this.$api.toolbar.get_panels()
```
Get info on a specific in-game panel. The ID can be acquired using ``get_panels``:
```js 
this.$api.toolbar.get_panel(panel_id)
```
Open an in-game panel. The ID can be acquired using ``get_panels``:
```js 
this.$api.toolbar.open_panel(panel_id)
```
Close an in-game panel. The ID can be acquired using ``get_panels``:
```js 
this.$api.toolbar.close_panel(panel_id)
```

## DataStore
You can persist data (Object or Array structure) to be used in future sessions:
```js 
this.$api.datastore.export(data)
```
You can restore data that was persisted in previous sessions:
```js 
this.$api.datastore.import()
```

## Community
To get available multiplayer servers:
```js 
this.$api.community.get_servers()
```
To get the user's current multiplayer server:
```js 
this.$api.community.get_server()
```
To check if the user is currently connected to multiplayer or not:
```js 
this.$api.community.is_online()
```
To change the user's current multiplayer server:
```js 
this.$api.community.set_server(server_name)
```

## Airports
To get airport data for a specific ICAO or part of an ICAO:
```js 
this.$api.airports.find_airport_by_icao(icao, (airports) => {
	// airports code here
})
```
To get airports within a radius of a specified Lat/Lon:
```js 
this.$api.airports.find_airports_by_coords(uid, lon, lat, radius, limit,
	(callback_added) => {
	// added airports here
	}, (callback_removed) => {
	// removed airports here
	}, (callback_failed) => {
	// failed object here
	}, init)
```
``uid``: A reusable unique identifier (String)
``lon, lat``: Coordinates  
``radius``: Radius in meters for the search  
``limit``: Limits the amount of airports to return. Farthest airports are eliminated first.  
``callback_added(Array)``: When doing a second search for a different coordinate, new airports will be returned here.  
``callback_removed(Array)``: When doing a second search for a different coordinate, removed airports will be returned here.  
``callback_failed(Object)``: If the search failed, the error will return here.  
``init``: Return all airports in the *callback_added* callback (instead of only the changes).  

## Weather
To get all available weather presets:
```js 
this.$api.weather.get_presets()
```
To set a specific preset:
```js 
this.$api.weather.set_preset(preset_index)
```
To get the METAR of a specific station:
```js 
this.$api.weather.find_metar_by_icao(icao, (metar) => {
	// metar here
})
// data returns via the callback method
```
To get the METAR of the closest station:
```js 
this.$api.weather.find_metar_from_coords(lat, lon, (metar) => {
	// metar here
})
// data returns via the callback method
```

## Time
To set the time of day (seconds from midnight local):
```js 
this.$api.time.set_local_time(local_time_of_day)
```
To set the time of day (seconds from midnight zulu):
```js 
this.$api.time.set_zulu_time(zulu_time_of_day)
```
To set time from a string:
```js 
this.$api.time.set_time_by_moment(moment)
```
``live``: Set to realtime  
``solarNoon``: The sun-time for the solar noon (sun is in the highest position)  
``nadir``: The sun-time for nadir (darkest moment of the night, sun is in the lowest position)  
``goldenHourDawnStart``: The sun-time for morning golden hour (soft light, best time for photography)  
``goldenHourDawnEnd``: The sun-time for morning golden hour (soft light, best time for photography)  
``goldenHourDuskStart``: The sun-time for evening golden hour starts  
``goldenHourDuskEnd``: The sun-time for evening golden hour starts  
``sunriseStart``: The sun-time for sunrise starts (top edge of the sun appears on the horizon)  
``sunriseEnd``: The sun-time for sunrise ends (bottom edge of the sun touches the horizon)  
``sunsetStart``: The sun-time for sunset starts (bottom edge of the sun touches the horizon)  
``sunsetEnd``: The sun-time for sunset ends (sun disappears below the horizon, evening civil twilight starts)  
``blueHourDawnStart``: The sun-time for blue Hour start (time for special photography photos starts)  
``blueHourDawnEnd``: The sun-time for blue Hour end (time for special photography photos end)  
``blueHourDuskStart``: The sun-time for blue Hour start (time for special photography photos starts)  
``blueHourDuskEnd``: The sun-time for blue Hour end (time for special photography photos end)  
``civilDawn``: The sun-time for dawn (morning nautical twilight ends, morning civil twilight starts)  
``civilDusk``: The sun-time for dusk (evening nautical twilight starts)  
``nauticalDawn``: The sun-time for nautical dawn (morning nautical twilight starts)  
``nauticalDusk``: The sun-time for nautical dusk end (evening astronomical twilight starts)  
``amateurDawn``: The sun-time for amateur astronomical dawn (sun at 12° before sunrise)  
``amateurDusk``: The sun-time for amateur astronomical dusk (sun at 12° after sunrise)  
``astronomicalDawn``: The sun-time for night ends (morning astronomical twilight starts)  
``astronomicalDusk``: The sun-time for night starts (dark enough for astronomical observations)  

## Twitch
To get if the Twitch integration is connected or not:
```js 
this.$api.twitch.is_connected()
```
To send a message in Twitch chat:
```js 
this.$api.twitch.send_message(message, prefix)
```
``message``: String message to send  
``prefix``: (Optional) Will prefix the message with the given string data. To reply to a user for example, extract its ID from the tags structure and set this as your prefix: ``@reply-parent-msg-id=${message.tags['id']}`` 


<sup>//</sup>