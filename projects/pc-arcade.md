[← Matthew’s portfolio](../README.md)

# PC Arcade

**[Download Copter Force on its own](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/downloads/Copter-Force.zip)** · Extract the ZIP and open **Copter-Force.html**. Press Enter twice to fly, then **V** for the close view. Requires WebGL 2.

**[Download all six games for free](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/downloads/PC-Arcade.zip)**

For the full collection on Windows, right-click the ZIP, choose **Extract All** and open **PLAY.html**. Pick a game. It opens in a new browser tab, so you can close it to return to the menu. No installer, account or connection required after download.

| Amsoft Fruit Machine | Copter Force |
| --- | --- |
| ![Amsoft Fruit Machine](../images/fruit-machine.jpg) | ![Copter Force](../images/arcade/Copter-Force.jpg) |
| Turn the 3D cabinet or switch to player view with V. Try holds, nudges and Winner Spinners. | Fly an Apache-style helicopter over ten island missions, from radar strikes to rescues. |
| Space to spin · Use − and + for stake | Enter twice · WASD to fly · Click to fire |

| Portal Snake | Zombie Platformer |
| --- | --- |
| ![Portal Snake](../images/arcade/Portal-Snake.jpg) | ![Zombie Platformer](../images/arcade/Zombie-Platformer.jpg) |
| Solve twelve portal stages or play endless mode. Hold Shift to slow time. | Dash through eight stages. Bounce off the gold springboards from level four. |
| Space to start · Arrows or WASD to steer | Arrows to move · Space to jump · E to fire |

| Glam Studio | Bear’s Carrot Digger |
| --- | --- |
| ![Glam Studio](../images/arcade/Glam-Studio.jpg) | ![Bear’s Carrot Digger](../images/arcade/Bears-Carrot-Digger.jpg) |
| Choose a photo set, style a portrait and save the finished picture. | Use the row and column clues to find hidden carrots in six garden patches. |
| Click a tool · Drag to paint · Save as PNG | Click to dig · Retry for a fresh patch |

## Playing on PC

- **Copter Force** uses 1, 2 and 3 for weapons. Press Space to land or take off. F deploys flares, Q changes zoom and Esc returns to the title. Select a mission with the arrow keys before taking off.
- **Zombie Platformer** lets you jump again in mid-air. Use Shift to dash and E to toggle automatic fire.
- **Portal Snake**, **Copter Force** and **Zombie Platformer** pause and resume with P.
- **[Amsoft Fruit Machine](https://github.com/Mattyq1980/fruit-machine-pc)** also has a [single-game download](https://github.com/Mattyq1980/fruit-machine-pc/releases/download/v2.0.0/Fruit-Machine-PC.zip). Play credits are free and only last for the session.

Keep the folders together. You can also open any file in the games folder directly in a recent desktop browser. These games are free to download and play for personal use.

## Inside the arcade

I kept the original flight controls for Copter Force and built the new flight view in 3D. Try **Eye in the Sky** to practise hovering over a scan site. **Lifeline** combines reconnaissance, combat and a rescue. Land on the H to repair, refuel and rearm.

Press **V** for a close view in flight. I modelled a stepped two-seat cockpit, engine pods and wheeled landing gear. The trees move in the wind and bend away from the aircraft as you approach. The flight controls and missions are still arcade-style.

![Low flight over the palms in Copter Force](../images/arcade/Copter-Flight.jpg)

[Download the earlier 3D edition](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/d444028a74aa1638b586daff2732cb32e5b33879/downloads/PC-Arcade.zip) to compare the two builds.

Portal Snake started as a score chase. The twelve boards give each run two goals, collecting cores and using the portals. Each pair has a number as well as a colour. A jump replenishes the slow-motion meter. Endless mode keeps the original score challenge.

The 3D games require WebGL 2. **PLAY.html** has a link to the original 2D version of Copter Force for older PCs. Three.js is bundled locally with its licence.

I tested the extracted games offline in Chromium. Automated checks cover all twelve Snake boards and the mission objectives in Copter Force. These checks don't measure combat difficulty or performance across different PCs.
