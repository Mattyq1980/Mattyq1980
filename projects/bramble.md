[← Matthew’s portfolio](../README.md)　 /　 Engine development

# Bramble Engine

**Native game engine · C++20, OpenGL 3.3, Win32 and CMake**

![Blackpine Station with a cabin, trees and a parked car in Driftwood](../images/blackpine-station.png)

*Driftwood running on the native Windows engine at Blackpine Station.*

A save that opens can still be wrong. If a bottle is in the player’s pack and a tin is in a crate, loading both items at the right coordinates is only half the job. Their owners have to survive the restart too.

## Testing the world without a window

Bramble separates a fixed-step simulation from the renderer. The simulation handles motion, interactions, vehicles, inventory and persistence. The renderer consumes snapshots of that world. This also lets a test run the simulation in a process with no graphics window.

![The simulation changes a world, writes a versioned save, and a fresh process checks the recovered state.](../images/engine.png)

The acceptance test uses two real processes. The first opens a door, collects an item, drinks, drives and saves. The second starts from the save and checks what changed and what should have stayed put.

![The supply case inside the cabin at Blackpine Station](../images/supply-case.png)

| Check | Expected after loading |
| --- | --- |
| Inventory | The carried bottle belongs to the player. A second bottle remains in the world. |
| Container | The tin of beans is still in the crate. |
| Environment | The opened door stays open. |
| Vehicle | Position, fuel consumption and condition persist. |

## Evidence from the first engine baseline

The December 2026 verification recorded **24 of 24 suites passing** in both Debug and Release, covering 192 registered cases. A separate spatial check compared queries against a full search of a 500-item scene. These results describe the early engine baseline. The browser driving measurements belong to [Humanity Expired](humanity-expired.md).

[Next · DayZ Ops and interrupted returns →](dayz-ops.md)
