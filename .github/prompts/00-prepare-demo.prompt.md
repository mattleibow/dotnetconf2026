---
description: Launch the app on the booted iOS simulator and prepare MAUI DevFlow for a live demo
---

Prepare this workspace for a live **MAUI DevFlow** demo on the booted iOS simulator. Load the `maui-devflow-debug` skill.

1. Run the app for `net11.0-ios` on the booted simulator and wait for its DevFlow agent.
2. Show the simulator in the **Mobile Device** canvas. Get the broker port from `maui devflow broker status` and the agent ID from `maui devflow list`, then open `http://localhost:<broker-port>/inspector/<agent-id>/` in a **Browser** canvas and release the Inspector's writer lease.
3. Reset the app to a clean state: clear saved preferences, then return to **Agenda** with an empty search and **Showing: All Sessions**. Confirm no favourites are stored.
4. Leave the simulator, app, and launch process running for the presenter. Don't modify or commit files, and don't build other platforms.
