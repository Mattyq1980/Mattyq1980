[← Matthew’s portfolio](../README.md)　 /　 Live operations

# DayZ Ops

**Independent community server tools · Python, FastAPI, SQLite and JavaScript**

I run DayZ servers and build tools for players and staff across Chernarus, Livonia and Nasdara. The work brings together player accounts, maps, property, rewards and support. A player can be using a phone while the game runs on an Xbox. The dashboard has to tell them which changes have actually reached the world.

## One home, one return

Consider a player who changes their mind about a home just before the seven-day deadline. They ask for a return, lose their connection and come back after the deadline. The system needs to remember when they asked, recognise the same home and prevent a second payment.

![A player confirms a return, the estate service checks eligibility and the player account receives the original price or a replacement choice. An interruption leaves the request pending.](../images/returns.png)

The return carries its original request time through an interruption. The dashboard can resume the pending operation. A paid home returns the verified original amount in game currency. An eligible free home restores one final choice. The player keeps their collected cards. The next scheduled restart applies the interior removal.

## What I checked before trusting it

| Failure case | Required behaviour |
| --- | --- |
| Two requests arrive together | The account receives one credit or one replacement choice. |
| The player opens the wrong map | The return stops before changing the property. |
| A new request arrives exactly 168 hours after the claim | The return window has closed. |
| An external update stops partway through | The request remains recoverable and unrelated interiors stay intact. |

The **18 December 2026** release record shows 316 regression checks and a further 27 focused tests passing in isolation. The deployment check reconciled **15 active player claims across three maps**, including two published properties. No player return or deposit was triggered for the test. A real player completing the full return still needed confirmation at that point.

DayZ Ops is an independent community project. DayZ is a Bohemia Interactive title.

[Next · Three editing tools for the same world →](editors.md)
