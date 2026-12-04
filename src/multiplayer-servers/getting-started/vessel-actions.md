# Vessel actions

The vessel actions menu in the GameFabric UI offers four actions: **Suspend**, **Restart**, **Terminate Game Server**, and **Delete**. Each action stops the game server, but they differ in how the game server is stopped and in what happens to the vessel afterward.

::: tip Related reference
For the states a vessel moves through, see [Vessel states](/multiplayer-servers/getting-started/vessel-states). For how shutdown hints work, see [Terminating game servers](/multiplayer-servers/getting-started/terminating-game-servers#vessels).
:::

## Action comparison

The following table summarizes the actions. Each action is described in detail in the sections that follow.

| Action                    | How the game server stops | What happens to the vessel                                  |
| ------------------------- | ------------------------- | ----------------------------------------------------------- |
| **Delete**                | Immediately               | The vessel is removed and does not come back.               |
| **Restart**               | Gracefully                | A new game server is created after shutdown.                |
| **Suspend**               | Gracefully                | The vessel stays `Suspended` until you lift the suspension. |
| **Terminate Game Server** | Immediately               | A new game server is created after shutdown.                |

A graceful shutdown follows the normal termination flow. If the game server is allocated, GameFabric sends a shutdown hint and waits for the game server to exit. A game server that is not allocated stops right away, within the `Termination Grace Period`. For details, see [Terminating game servers](/multiplayer-servers/getting-started/terminating-game-servers#vessels).

## Delete

Use **Delete** to remove a vessel permanently.

The game server is stopped immediately and the vessel is removed. The vessel does not come back. To run the game server again, you must create a new vessel.

## Restart

Use **Restart** to replace the game server of a vessel without changing the vessel.

The shutdown is graceful. The game server receives a shutdown hint with the reason `UserInitiated` and the time configured under `Settings` > `Advanced` > `Shutdown Notification`. After the game server exits, the vessel returns to `Pending` and GameFabric creates a new game server.

## Suspend

Use **Suspend** to stop a vessel and keep it stopped, for example while you investigate an issue or to save capacity.

The shutdown is graceful and follows the same path as a restart. After the game server exits, the vessel moves to `Suspended` and no game server runs. GameFabric does not create a new game server until you lift the suspension. The vessel then returns to `Pending` and starts normally.

## Terminate Game Server

Use **Terminate Game Server** when a game server does not respond and a graceful shutdown is not an option.

The game server is stopped immediately. The shutdown ignores the vessel's shutdown flow, including shutdown hints, so connected players are disconnected without warning. After the shutdown, GameFabric creates a new game server for the vessel.
