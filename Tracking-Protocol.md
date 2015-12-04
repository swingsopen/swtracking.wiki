Overview
--------
The Silent Wings tracking protocol is a simple HTTP-based protocol where the client can request new tracking data from the server at fixed intervals. The client can also request information about the pilots and task for a competition.

 * [Event](#Event-command)


Commands
--------

### `event` command ###
This command is used to get information about a given tracking event

**Usage**
`host.url/event?eventid=<eventId>`

`eventId` is an unique integer ID. An event is defined as a single competition day.
The request should return a JSON document describing the event, structured
like in the example below.

This event description consists of a section with information about the event itself, as well as a list of track descriptions describing each track, typically one for each tracked pilot.

```javascript
{
    /** Name of the event/competition
      * @type String
      */
    "name": "Example Championships",

    /** A description of the event
      * @type String
      */
    "description": "Day 523",

    /** Optional: Url to a banner image that might be displayed in the viewer
      * @type String
      * Optimal resolutions tbd
      */
    "bannerUrl": "http://my.site/banner.png",

    /** Current version of the event description. Should be incremented
      * whenever the description is modified (adding/removing tracks, modifying task, etc).
      * @type Integer
      */
    "eventRevision": 0,

    /** Object describing the event task
      * @type Object
      */
    "task": {

        /** Task type
          * @type String
          * Currently only "SailplaneGrandPrix" is supported.
          * Planned types are
          * "SailplaneGrandPrix", "SailplaneRacing", "SailplaneAssignedArea", "CivlGap"
          */
        "taskType": "SailplaneGrandPrix",

        /** Task start time
          * @type Integer
          * Format is Unix Time (seconds).
          */
        "startOpenTs": 0,

        /** Array of task turnpoints
          * @type Array of objects
          */
        "turnpoints": [
            {
                /** Turnpoint name
                  * @type String
                  */

                "name": "002ZL030",

                /** Turnpoint type
                  * @type String
                  *
                  * Valid types are
                  * "Takeoff", "Start", "StartOfSpeedSection", "Turnpoint", "EndOfSpeedSection", "Finish", "Landing"
                  * For Sailplane racing, only Start, Turnpoint and Finish are relevant.
                  */
                "type": "Start",

                /** Latitude in degrees
                  * @type Double
                  */
                "latitude": 46.527216657002768,

                /** Longitude in degrees
                  * @type Double
                  */
                "longitude": 9.8783333460489917,

                /** Optional: maximum altitude in meters
                  * @type Double
                  */
                "maxAltitude": 100000,

                /** Optional: minimum altitude in meters
                  * @type Double
                  */
                "minAltitude": 0,

                /** Observation zone
                  * @type String
                  * Valid types are
                  * "Cylinder", "Sector", "Line", "Cone"
                  */
                "observationZone": "Line",

                /** Optional: Radius in meters.
                  * @type Double
                  * Ignored if observationZone is "Cone".
                  * Default values are 500.0 for Cylinder, 1000.0 for line.
                  * For Line, radius describes the half-length of the line (from center to either end)
                  */
                "radius": 1000,

                /** Optional: Trigger method
                  * @type String
                  * Valid types are
                  * "Enter", "Exit"
                  * Optional, mostly relevant for paragliding competitions.
                  * Default is "Enter" except for type "Start" where it is exit
                  * Ignored when observationZone = "Line"n the correct order.
          * @type Array
                  */
                "trigger": "Exit",

                /** Optional: Cone inclination
                  * @type Double
                  * Default value is 1.0/2.5² (0.16)
                  * Describes the cone inclination. Only for CIVL GAP scoring (paragliding) with observationZone = "Cone".
                  */
                "coneIncline": 0.16
            },
            {
                "latitude": 46.404116662343341,
                "longitude": 9.9602666854858395,
                "name": "054Pers Gletscher",
                "observationZone": "Cylinder",
                "radius": 500,
                "type": "Turnpoint"
            },
            {
                "latitude": 46.527216657002768,
                "longitude": 9.8783333460489917,
                "maxAltitude": 100000,
                "minAltitude": 1350,
                "name": "002ZL030",
                "observationZone": "Line",
                "radius": 1000,
                "trigger": "Enter",
                "type": "Finish"
            }
        ]
    },

    /** Array of track descriptions for the event
      * @type Array of objects
      *
      */

    "tracks": [
        {
            /** Track ID. Unique integer ID for this track (flight)
              * @type Integer
              * Note that the track ID must be unique for the whole server, not just the particular event.
              */
            "trackId": 146574,

            /** Pilot's name
              * @type String
              */
            "pilotName": "Example Guy",

            /** Either glider competition ID or a trigraph based on the Pilots name. Should not have more than 3 letters.
              * @type String
              * This is used in all labels and compact score boards.
              */
            "competitionId": "10",

            /** Pilot's nationality
              * @type String
              * ISO 3-letter country codes are preferred.
              */
            "country": "SWE",

            /** Glider type/model
              * @type String
              */
            "aircraft": "LS 10-s-15",

            /** Optional: URL to a portrait image file of the pilot
              * @type String
              */
            "portraitUrl": "https://example.site/mug.png",

            /** Optional: Aircraft registration
              * @type String
              */
            "registration": "OM-1010",

            /** Optional: 3D-model to display
              * @type String
              * Some valid models are
              * "ls8", "ventus2", "balloon", "nova_mentor", "twin2"
              */
            "3dModel": "ventus2",

            /** Optional: 3D-model variant
              * @type String
              * For particular versions of a 3d model (advertising textures etc)
              */
            "3dModelVariant": "",

            /** Optional: array of 3 colors to be used on the 3D ribbons in the viewer
              * @type Array of 3 String
              * Colors can be described in any of the following formats:
              * hex: #RGB, #RRGGBB, #AARRGGBB, #RRRGGGBBB, #RRRRGGGGBBBB
              * SVG color keyword names, such as "green" or "steelblue".
              */
            "ribbonColors": [
                "red",
                "#04f",
                "steelblue"
            ],
        },
        {
            "trackId": 25364,
            "3dModel": "ventus2",
            "aircraft": "Unknown",
            "competitionId": "",
            "country": "NOR",
            "pilotName": "Unknown",
            "portraitUrl": "https://...",
            "registration": "Unknown",
            "ribbonColors": [
                "red",
                "#04f",
                "steelblue"
            ]
        }
    ]
}
```


