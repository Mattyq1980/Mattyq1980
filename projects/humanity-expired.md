[← Matthew’s portfolio](../README.md)　 /　 Game development

# Humanity Expired

**Browser survival game · In development · JavaScript, WebGL, Python and SQLite**

**[Play Humanity Expired · Drive Alder Valley](https://humanityexpired.com/play)**

The public build offers a temporary driving session in a desktop browser. Join beside a vehicle on Fell Road and press **F** to drive. The game is under construction and progress may be lost.

![The survivor on a street in Russetmill, with a church and a spire ahead](../images/bar.webp)

*An earlier build of Russetmill. The church spire is visible above the rooftops from the approach road.*

The scale of this game changes quickly. On foot, the player sees the kerb, the height of a step and how a pack sits on a character. From a car, the same scene has to appear quickly enough to drive through. I use both views to judge a build.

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
