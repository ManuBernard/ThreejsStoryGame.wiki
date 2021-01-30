# Key concepts

## Stages

The game is split into stages. The player will navigate in those stage and will discover the story. 
Each stage contains a field, a camera (that follows the player) and can have one or many doors.

## Doors
A door is a way to travel from a stage to another. When the player hits a door, it calls a place loader with 2 parameters : 

- from (the name of the current stage)
- to (the destination stage)

## Spawns
A spawn is a place in the stage (often near a door), where the player can appear when the stage is loaded. 
A stage can has many spawns, and to know what spawn to use, the stage looks where the player is coming (the from parameter provided by the door).

## Place loaders

## Puppets

## Dialogs

## Triggers

## Items
