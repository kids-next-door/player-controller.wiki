Welcome to the player-controller wiki!

[Project Board](https://github.com/orgs/kids-next-door/projects/4)

# Tools

* Flutter
* Firebase

## Flutter

Flutter will be used to create a native mobile application for the player controller.

## Firebase

The application will communicate with Firebase to get game updates in real time.

# Design

The Player Controller will consist of 2 screens:

1. Lobby Screen
1. Controller Screen

## Lobby Screen

Here, players can join a hosted game by entering the room code. Once a room code is entered, a websocket connection will be created and players will be moved to the game screen

## Controller Screen

The first option on the controller screen will be a button to signal the player is ready to begin. Since the game visuals are hosted on a separate device, the controller screen will have large directional buttons to input movement directions, along with an option to resign from the game.