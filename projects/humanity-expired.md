[← Matthew’s portfolio](../README.md)　 /　 Game development

# Humanity Expired

**Browser survival game · In development · JavaScript, WebGL, Python and SQLite**

**[Play Humanity Expired](https://humanityexpired.com/play)**

Play in a desktop browser. The game is under construction and progress may be lost. These screenshots show development builds and may differ from the public version.

[South Pier comparisons](#south-pier-ferris-wheel)　 /　 [Driving test](#the-drive-to-fell-end)　 /　 [Vehicle detail](#vehicle-detail)

## South Pier Ferris wheel

[![The observation wheel at the end of South Pier, with the flying chairs on the right](../images/south-pier/midway.jpg)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/midway.jpg)

*West Sound · Development captures from Humanity Expired. Select any image to open the original frame.*

From the promenade, the Ferris wheel lost some of its steel bracing. At the boarding gate, the floor looked like a sheet of blue-grey blotches. I used the same camera positions before and after each change to see what a player would notice.

### The floor between the benches

| Before · Blurred surface | After · Steel chequer plate |
| --- | --- |
| [![A mottled blue-grey floor between the wooden benches](../images/south-pier/floor-before.png)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/floor-before.png) | [![Diagonal pairs of raised treads and fasteners around the edge of the steel plate](../images/south-pier/floor-after.png)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/floor-after.png) |

The blur first showed up at 1152 × 648. It persisted at full resolution, which narrowed the problem down to the material itself. **Both frames above were rendered at 1440 × 810** with the gondola stopped.

The new shader draws pairs of raised diamonds at 46 mm intervals across the floor. They catch the light, wear down along the walking line and fade as they get smaller on screen. The twelve fasteners around the edge are part of the 3D model.

### Boarding the gondola

| Before · At the sill | After · At the sill |
| --- | --- |
| [![Coarse marks on the cabin floor and bands across the curved rear panel](../images/south-pier/sill-before.jpg)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/sill-before.jpg) | [![Steel tread at the doorway and a softer shadow across the rear panel](../images/south-pier/sill-after.jpg)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/sill-after.jpg) |

| Before · At the gate | After · At the gate |
| --- | --- |
| [![Open boarding gate facing the red gondola before the material changes](../images/south-pier/gate-before.jpg)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/gate-before.jpg) | [![Same open gate after the changes to paint, floor and shadows](../images/south-pier/gate-after.jpg)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/gate-after.jpg) |

Look at the cream panel behind the benches. The paint now follows the curve of the cabin. Smoother shadow edges make the worn finish easier to see.

### The view from 82 metres

| Before · 82 m | After · 82 m |
| --- | --- |
| [![Looking down the pier at the wheel with thin gaps between the main spokes](../images/south-pier/wheel-before.png)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/wheel-before.png) | [![The same view with the crossing wires visible between the spokes](../images/south-pier/wheel-after.png)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/wheel-after.png) |

At 78 metres the game switches to a simpler model. It used to drop the tension wires and cross-ties together. The revised model keeps those lines and leaves out smaller fittings. Open the two frames at full size and look between the spokes in the upper half of the wheel. The finest lines can still break up against the sky.

### Around West Sound

| Marine Parade | From the gondola |
| --- | --- |
| [![A survivor beside a saloon on the seafront](../images/south-pier/promenade.jpg)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/promenade.jpg) | [![Looking past the gondola railing towards the flying chairs and the tower](../images/south-pier/on-board.jpg)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/on-board.jpg) |

| Wheel platform | Flying chairs |
| --- | --- |
| [![The gondolas, steel frame and gates from the platform](../images/south-pier/gondolas.jpg)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/gondolas.jpg) | [![The flying chairs with the wheel behind them](../images/south-pier/flying-chairs.jpg)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/flying-chairs.jpg) |

| Blackpool Tower from the bay | Inside the glass gallery |
| --- | --- |
| [![The red iron tower above the beach in West Sound](../images/south-pier/tower.jpg)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/tower.jpg) | [![Sunlight falling across the glazed gallery high above the sea](../images/south-pier/glass-gallery.jpg)](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/images/south-pier/glass-gallery.jpg) |

## The drive to Fell End

![A car following the wooded stretch of Fell Road](../images/fell-road.jpg)

Fell Road used to end at the edge of the Vale. Extending it north gave me a practical test for streaming terrain. Could a player keep driving across the old boundary without waiting for the next section of ground?

The browser starts with a broad terrain overview and loads detailed sections near the car. It keeps up to 40 of those sections in memory. Nearby ground takes priority, while grass and upcoming buildings can be prepared over several frames. The server maintains the shared world and the browser draws the scene.

### What the test found in version 0.5.8

A simulated driver followed the road under normal vehicle physics for **5.23 km in 292.33 seconds**. This was a single headless Chrome run at 1440 × 810, automatic graphics settings, on version 0.5.8. Timing began inside the Vale and excluded the initial join and the map interaction on arrival.

![Frame intervals across Fell Road. The median was 33.3 ms, the 95th percentile was 50.1 ms and the longest interval was 166.7 ms.](../images/fell-road-timing.png)

Each bar shows the slowest interval in roughly 35 metres. The four orange stretches contain seven intervals over 100 ms.

| Part of the drive | Intervals | Median | 95th percentile | Longest |
| --- | ---: | ---: | ---: | ---: |
| Vale approach | 634 | 33.3 ms | 49.9 ms | 50.1 ms |
| Within 130 m of the boundary | 410 | 33.3 ms | 33.4 ms | 50.1 ms |
| Beyond the crossing | 7,711 | 33.3 ms | 50.1 ms | 166.7 ms |

The browser loaded 61 detailed sections and evicted 21. It recorded **zero loading frames, missing nearby terrain samples or failed terrain requests**. The worst pause came about 4.85 km into the drive, well past the crossing. Other devices and cold starts need separate tests.

![Looking back along the road from the inn at Fell End](../images/fell-end.jpg)

*The car at Fell End, looking back down the road.*

## Repeating the route in version 0.5.9

The next build added limestone slopes, dry valleys and woodland. Two runs over the same 5.23 km route each loaded 61 terrain sections with no loading frames or failed terrain requests. The first run had three frame intervals longer than 100 ms. The repeat in a fresh browser had none.

The last 305 metres still ran more slowly. On both drives, the 95th percentile there was 66.7 ms, up from 50.1 ms in the earlier build. That gives the next performance check a specific stretch of road to focus on.

## Russetmill on foot

![The survivor on a street in Russetmill, with a church and a spire ahead](../images/bar.webp)

*An earlier build of Russetmill. The church spire is visible above the rooftops from the approach road.*

The scale of this game changes quickly. On foot, the player sees the kerb, the height of a step and how a pack sits on a character. From a car, the same scene has to appear quickly enough to drive through. I use both views to judge a build.

## Vehicle detail

| Exterior | Driver’s view |
| --- | --- |
| ![Kestrel GT outside an Ashvale building](../images/kestrel.webp) | ![Hands on the steering wheel and dashboard on the road near Blackpine](../images/cabin.webp) |

These earlier Ashvale captures show two checks on the vehicle model. From outside, the tyres should meet the road convincingly. From the seat, the hands, steering wheel and gauges should read as parts of the same vehicle.

## Selected milestones

| December 2026 | Build |
| --- | --- |
| 17 Dec · 0.3.0 | The game moved to its own service with continuity for returning survivors. |
| 18 Dec · 0.4.0 | Russetmill brought mapped roads and a shared town entry. |
| 19 Dec · 0.5.4 | Driving gained gear changes, tyre scrub and rain on the roof. |
| 20 Dec · 0.5.8 | The northern drive opened for feedback. Terrain streaming and frame pacing were measured separately. |
| 20 Dec · 0.5.9 | The limestone fells opened for driving. The same route was measured twice. |

### Credits

Russetmill road geometry © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), via [Geofabrik](https://download.geofabrik.de/europe/united-kingdom/england.html). The adapted road data uses [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The project also uses character assets from [MakeHuman](https://static.makehumancommunity.org/about/license.html) and materials from [Poly Haven](https://polyhaven.com/license).

[Next · How Bramble checks a saved world →](bramble.md)
