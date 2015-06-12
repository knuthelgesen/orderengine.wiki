# Order engine
## Introduction
This project aims to build a platform for "board-like" games. Conceptually, the games will be modelled as consisting of an initial state (game type, players, etc), and orders, which is the input from players. The orders are applied to the game one at a time, and updates the game state.

This project is very much a work in progress. It's currently strictly a hobby project by a single developer, and the initial goal is to set up the platform so a *very* simple game can be played.

## The sub projects
### Persistence
Contiains very basic library for all DAO classes.
### User-management
Contains service for user management, and classes for persisting users.
### Game-management
Contains service for game management, and classes for persisting games and orders. Code that define the different games live here.
### Order-front
Contains the REST API for managing users and games, and the Websocket server that the game client will connect to.
### Order-static
The client code is found here. Uses AngularJS and Websocket.