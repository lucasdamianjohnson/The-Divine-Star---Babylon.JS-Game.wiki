# PlayerObject

Handles the player object for the overworld of the game. 

Relies on: PlayerHUD | TeamData | SceneManager | Messages
Imports: PlayerSensor | PlayerActions

### Setters:
**setModel(mesh)**

Sets mesh for the player.

**setTeamData(teamdata)**

Sets the reference to the TeamData object.


**setSceneManager(sceneManager)**

Sets the reference to the sceneManager object.

**setPlayerHUD(playerhud)**

Sets the reference to the PlayerHUD object.

**setMessages(messages)**

Sets the reference to the Messages object.

**setScene(scene)**

Sets the reference to the Babylon.JS scene object.

**setCamera(camera)**

Sets the reference to the active camera.

**setMovementMode(mode)**

Sets the movement mode for the player. (Keyboard | Gamepad) -- Still working on this feature

### Getters
**getHitbox()**

Returns the player's parent mesh. 

**getActions()**

Returns the PlayerActions object.

**getPosition()**

Returns the position of the players hitbox.

**getAnim()**

Returns the position of the players hitbox.

### Functions
**isReady()**

**setCameraOnPlayer()**

**playerBeforeRender()**

**playerMove()**

**addControls()**

**_attatchRays()**





