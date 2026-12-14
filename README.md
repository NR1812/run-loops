# Run loops

A small web app that suggests running routes near you.

- Pick a distance (3, 5, 8 or 10 km) and get 3 route options.
- Choose loops that come back to where you started, or out-and-back routes.
- See the estimated time at your pace, and save any route as a GPX file for your watch.
- Uses your location, or search a place or tap the map to start somewhere else.
- Prefer parks & paths, streets, or any way (the most direct walking route). With parks & paths, a loop runs to a nearby park and laps it (parks found with the Overpass API). If no park is close enough, it follows streets with sidewalks instead.
- Pick routes by distance (3, 5, 8 or 10 km) or by time (20, 30, 45 or 60 minutes at your pace).
- Start run: live tracking on the chosen route with distance, time, pace, a warning when you leave the route, a voice update each km, and a GPX of your run. Keep the page open and the screen on while you run.
- Each route is checked for stairs, busy roads with no sidewalk and hard stretches; spots that remain are marked on the map with a Street View link.

Open it at https://nr1812.github.io/run-loops/ (GitHub Pages). On iPhone, use Share > Add to Home Screen.

Map data © OpenStreetMap contributors. Walking routes from the FOSSGIS OSRM server (routing.openstreetmap.de), which asks for at most one request a second; the app keeps to that.
