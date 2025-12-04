This provides an overview of our design process. 

## Brainstorming
We wanted to create a game that used multiple pi's as sensors and have each one serve a slightly different function. We started with brainstorming what sensors we had available that we could use to represent/detect cooking utensils or actions. Some ideas included:
- Cutting Board (Chopping): Distance sensor or Capacitative Sensor 
- Stove (Turning fire up/down): Rotary Encoder
- Mixing Bowl (Mixing): Capacitative Sensor or Joystick
- Measuring Cup (Pouring): Distance Sensor 

Since we had four pi's available, we decided to use one as the main game controller that received all the messages and ran the game, and the other three for a different "cooking utensil" each. 