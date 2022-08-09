### GET: /Version

Returns the version of the Api plugin.

### GET: /Details

Returns the details of the connected user including frequencies, transmissions and aircraft spotted.
 
### GET: /Aircraft

Returns the details of all current aircraft.

### GET: /Aircraft/{callsign}

Returns the details of the aircraft with the {callsign} specified.

### POST: /Aircraft/{callsign}/Squawk

Sets the squawk code for the aircraft with the {callsign} specified to a randomly allocated code.

### POST: /Aircraft/{callsign}/Squawk/{code}

Sets the squawk code for the aircraft with the {callsign} specified to the {code}.

### POST: /Aircraft/{callsign}/CFL/{level}

Sets the cleared flight level for the aircraft with the {callsign} specified to the {level}.