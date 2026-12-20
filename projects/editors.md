[← Matthew’s portfolio](../README.md)　 /　 DayZ Ops

# Three ways to edit a world

**World Studio · Interior Designer · Land Designer**

The same action, moving an object, means something different to a server operator, a player furnishing a room and a planner checking a plot. I wanted each person to see what they could change and when that change would take effect.

## World Studio

**Operator workspace · Python, FastAPI and JavaScript**

An operator may switch between several maps during a session. The editor needs to follow that choice without carrying a placement into the wrong world.

The dashboard opens the workspace in the selected server and map context. It checks access before forwarding requests and streams large assets through to the editor. The test suite includes map switching, unassigned accounts, large asset transfers and the behaviour of the page when the editor is unavailable.

The important design decision was to keep the existing account and server selection as the authority for the editing session.

## Interior Designer

**Player tool · JavaScript, Three.js, glTF and Python**

A whole-building view helps a player find their house. A cutaway makes it possible to choose a room. Inside, the player can place an item on a surface, focus on it and check its position against walls and built-in fittings.

Saving a design keeps it private. Publishing is a separate decision. Before accepting a saved version for the next restart, the service rechecks the property, map, item ownership and placement bounds. That separation lets someone try a different layout without disturbing the current interior.

The December 2026 release checks covered concurrent saves, ownership and version checks, and recovery after an interrupted update.

## Land Designer

**Administrative trial · Python, spatial geometry, JavaScript and Three.js**

The land planning tool, labelled *Land Developer* in the trial, combines an area map with a 3D plot view. A planner can rotate and lift pieces, undo a change and save a draft on the device. A footprint check considers the whole object. Checking only the centre would let a large building hang over the boundary.

A December 2026 review compared **178 existing bases** with proposed plots.

| Survey result | Bases |
| --- | ---: |
| Crossed a proposed boundary | 121 |
| Had no proposed plot | 38 |
| Fitted inside one plot | 19 |

Only 19 fitted. That finding changed how I treated the map. Proposed lines need human review against existing builds, paths and neighbours before anyone relies on them. The trial leaves ownership decisions with staff. Ground contact, obstacles and console behaviour still need separate checks.

[Next · Testing an AI assistant’s explanation →](mother.md)
