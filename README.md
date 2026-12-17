# Weather Window: concept demo

An ambient Earth globe for the living room TV, anchored to one home. From orbit it shows
live cloud and daylight. Zoomed in, it answers one question: is rain crossing the home, and when?

**Open:** https://williamedwardhahn.github.io/weather-window-live/ (short link is.gd/wxwin)

- `?replay=1`: the recorded rainy evening in South Florida, 18 Nov 2026 (works anywhere)
- `?replay=1&zoom=local`: the same, zoomed in on the radar timeline
- `?home=26.37,-80.13,Boca%20Raton&zoom=local`: live radar and forecast for a home (US lower 48)
- `/test/`: checks what a TV browser can do (WebGL, speed, data sources, remote keys)

Remote or keyboard: Left and Right turn or step in time, Up zooms in, Down or Back zooms out, OK opens the menu.

## Progress (17 Dec 2026)

Done:
- Live cloud globe (NASA GIBS) with day and night, stars and city names
- Live radar (NEXRAD) for the last 2 hours, then the HRRR rain forecast up to 4 hours ahead,
  on one timeline, with a plain sentence about rain at the home
- Replay of a recorded evening, with "what radar saw next"
- Ten-foot TV layout, a phone layout, remote control keys, a lighter mode for slow TVs
- Every number is labelled Observed, Forecast or Model, with its age

Needs the home server, so it is not in this demo: NWS forecast maps, the wind and heat views
after the radar, and the GFS wind from orbit. Those menu items say they did not load.

Next: trying it on the real TV, the Ecowitt home station, and lighter wind colours.

Not for safety decisions. Follow official alerts.
