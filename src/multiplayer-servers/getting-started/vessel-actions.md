# Vessel actions

The vessel actions menu in the GameFabric UI offers four actions: **Suspend**, **Restart**, **Terminate Game Server**, and **Delete**. Each action stops the game server, but they differ in how the game server is stopped and in what happens to the vessel afterward.

::: tip Related reference
For the states a vessel moves through, see [Vessel states](/multiplayer-servers/getting-started/vessel-states). For how shutdown hints work, see [Terminating game servers](/multiplayer-servers/getting-started/terminating-game-servers#vessels).
:::

## Action comparison

The following table summarizes what each action does to an allocated game server, which is a game server with connected players. Each action is described in detail in the sections that follow.

| Action                    | Allocated game server with players                      | What happens to the vessel                                       |
| ------------------------- | ------------------------------------------------------- | ---------------------------------------------------------------- |
| **Delete**                | Deleted immediately, without warning or waiting time.   | The vessel is removed and does not come back.                    |
| **Terminate Game Server** | Stopped immediately, without warning or waiting time.   | A new game server is created.                                    |
| **Restart**               | Receives a shutdown hint and time to exit gracefully.   | A new game server is created after the old one exits.            |
| **Suspend**               | Receives a shutdown hint and time to exit gracefully.   | No new game server is created. The vessel stays `Suspended`.     |

A game server that is not allocated stops right away, within the `Termination Grace Period` (default: 30 seconds) under `Settings` > `Advanced`, for every action except **Delete**, which does not wait at all. For details on shutdown hints, see [Terminating game servers](/multiplayer-servers/getting-started/terminating-game-servers#vessels).

## Delete

Use **Delete** to remove a vessel and its game server permanently. The vessel does not come back. To run the game server again, you must create a new vessel.

## Terminate Game Server

Use **Terminate Game Server** when a game server does not respond and a graceful shutdown is not an option. The shutdown ignores shutdown hints. The vessel itself is not affected.

## Restart

Use **Restart** to stop the game server once and start a new one, without changing the vessel.

Allocated game servers receive a shutdown hint with the reason `UserInitiated`. The time to exit is the **User Initiated** value under `Settings` > `Advanced` > `Shutdown Notification`. It defaults to 300 seconds.

## Suspend

Use **Suspend** to stop the game server of a vessel without starting a new one, for example while you investigate an issue or to save capacity.

The game server shuts down gracefully, the same way as for a restart. No new game server is created in its place until you start the vessel again.
