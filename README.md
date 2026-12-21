# Matthew · Independent developer and systems designer

I run DayZ servers for Xbox players. I built [DayZ Ops](projects/dayz-ops.md) so players can use a phone to manage their in-game homes and staff can edit the world they play in.

I’m also building [Humanity Expired](projects/humanity-expired.md), a survival game set in a fictional British landscape, and [Bramble](projects/bramble.md), a native Windows game engine.

**[Play Humanity Expired](https://humanityexpired.com/play)** · Open the game in a desktop browser. The game is under construction and progress may be lost.

[MOTHER · AI experiment](projects/mother.md)　 /　 [DayZ Ops · Community figures](projects/dayz-ops.md#community-scale)　 /　 [Free games](projects/pc-arcade.md)　 /　 [Music](projects/sonora-sessions.md)

[![A survivor looking across a woodland camp in Humanity Expired](images/lookout.webp)](projects/humanity-expired.md)

**[South Pier Ferris wheel · Before and after](projects/humanity-expired.md#south-pier-ferris-wheel)** · At the boarding gate, the steel floor looked blurred. From the promenade, the wheel lost its bracing. Four pairs of screenshots show what changed.

**[Driving from Alder Valley to Fell End](projects/humanity-expired.md#the-drive-to-fell-end)** · On a 5.23 km test drive in version 0.5.8, the car crossed into the next region without a loading screen. The longest pause came much later. The case study shows the route, frame times and where the game still stutters.

## AI and systems engineering

**[MOTHER · Can a local AI assistant correct its own diagnosis?](projects/mother.md)** The assistant blamed a growing response on its audit field. When I measured the fields separately, it spotted the real cause. Each response included earlier results. It still got the arithmetic wrong.

**[DayZ Ops · Community scale](projects/dayz-ops.md#community-scale)** Across three Xbox maps, the server logs contain **13,767 distinct player IDs**. Of those, **2,067** appeared between 20 November and the 20 December 2026 check. IDs are counted once across maps and can differ from the number of people playing.

| Project | What I built and tested |
| --- | --- |
| [MOTHER](projects/mother.md) | A regression test in an isolated Python, SQLite and llama.cpp build caught a missing record in the assistant’s proposed fix. [See the failure case](projects/mother.md#why-the-proposed-fix-stayed-in-the-lab). |
| [ChatVault Desktop](projects/chatvault-desktop.md) | A Chrome extension that saves a conversation as text and flags possible gaps. [Download for Chrome](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/downloads/ChatVault-Desktop.zip) |
| [DayZ Ops](projects/dayz-ops.md) | A property return that can resume after a lost connection without paying the player twice. |
| [Bramble Engine](projects/bramble.md) | A Windows engine that tests whether a second process can recover the same items, doors and vehicles. |
| [World Studio](projects/editors.md#world-studio) | A map editor that keeps changes on the selected server when staff switch worlds. |
| [Interior Designer](projects/editors.md#interior-designer) | A room editor where players can review a layout before publishing it. |
| [Land Designer](projects/editors.md#land-designer) | Plot checks that flag boundaries crossing an existing base. |
| [Business accounting and automation](projects/studio.md) | Tools to match marketplace payouts, review costs and plan packaging for custom orders. |

[![Approaching Fell End by car](images/fell-end.jpg)](projects/humanity-expired.md) | [![Blackpine Station in the native engine](images/blackpine-station.png)](projects/bramble.md)
:---: | :---:
[Humanity Expired · WebGL](projects/humanity-expired.md) | [Bramble · C++20 and OpenGL](projects/bramble.md)

## Play the games

| [Mallowville](https://mallowville.space/start) | [PC Arcade](projects/pc-arcade.md) |
| --- | --- |
| [![Mallowville’s living room in the public solo game](images/mallowville-solo.jpg)](https://mallowville.space/start) | [![Copter Force over the islands](images/arcade/Copter-Force.jpg)](projects/pc-arcade.md) |
| [Play free in your browser](https://mallowville.space/start) · Explore and decorate 14 rooms. [How the family version works](projects/mallowville.md) | [Download six free PC games](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/downloads/PC-Arcade.zip) · Extract the ZIP and open **PLAY.html**. |

**[Copter Force · 3D flight](projects/pc-arcade.md)** · Fly ten island missions. Press V to get close enough to see the palms bend under the rotors. [Download Copter Force](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/downloads/Copter-Force.zip) and open **Copter-Force.html** after extracting the ZIP.

**[Fruit Machine · CPC 464 Fan Edition](https://github.com/Mattyq1980/fruit-machine-pc)** · I built a 3D version of my DayZ Ops fruit machine. Drag the cabinet to turn it and hold down a button to see it sink into the deck. The [free standalone PC edition](https://github.com/Mattyq1980/fruit-machine-pc/releases/download/v2.0.0/Fruit-Machine-PC.zip) keeps the reels, holds, nudges and Winner Spinners. It works offline with play credits.

## Sonora Studio · First takes

I built [Sonora Studio](projects/sonora-sessions.md) with AI assistance, then asked the AI to make some music with it. These are the earliest versions I kept, before the later edits. They’re rough in places, but you can hear where the ideas could go.

[Midnight Bloom · 0:53](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/downloads/Midnight-Bloom.mp3)　 /　 [Slipstream · 2:47](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/downloads/Slipstream.mp3)　 /　 [Afterlight · 2:58](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/downloads/Afterlight.mp3)

[Download the three MP3s with an offline player](https://raw.githubusercontent.com/Mattyq1980/Mattyq1980/main/downloads/Sonora-First-Takes.zip)

## How I work

I set the requirements, run the servers, playtest builds and decide what ships. I use AI assistants to help write code, investigate faults, design tests and document the results. The case studies include screenshots, measurements and the problems still open.

The game builds and Chrome extension above are free to use. The larger games, services, editors and studio applications keep their source private.
