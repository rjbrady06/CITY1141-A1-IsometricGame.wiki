# Flowcharts #

## Main Menu ## 
<img width="730" alt="Screenshot 2025-03-20 095733" src="https://github.com/user-attachments/assets/3956ff9e-197d-4bf6-a24a-5c0b889435f8" />

## Pause Menu ## 
<img width="632" alt="Screenshot 2025-03-20 105134" src="https://github.com/user-attachments/assets/3141d286-088e-4b6d-96d6-f1948a5d5834" />

## Movement ##
<img width="634" alt="Screenshot 2025-03-20 111556" src="https://github.com/user-attachments/assets/827a2d1c-f890-46de-90a5-691f8359c3c8" />

## Interaction ##
<img width="569" alt="Screenshot 2025-03-20 112423" src="https://github.com/user-attachments/assets/165d8c7a-dadd-4a05-80c8-960a5f48ef88" />

## Combat ##
![Flowchart (2)](https://github.com/user-attachments/assets/b947b3de-1953-4ddf-a6fc-d06be65599b9)



# Pseudocode #

## Main Menu ##

## Pause Menu ##

## Player ##

## Interaction ##

## Enemy ##
The enemy AI starts by getting references to the player, its navigation agent, and animator. It constantly checks if the player is within its sight range or attack range. Based on these checks, the enemy can patrol, chase, or attack.

If the player is not in sight or attack range, the enemy randomly picks a point to patrol within a set range. It moves toward this point until it reaches it, then picks a new one.

If the player is in sight range but not close enough to attack, the enemy stops patrolling and chases the player, trying to get closer.

If the player is close enough to attack, the enemy stops moving and faces the player. It triggers an attack animation and tries to attack if it's not on cooldown. The attack is simulated by creating a weapon object and applying forces to it.

The enemy has health points, and if it takes damage, its health decreases. If its health reaches zero, it triggers a destruction sequence and disappears from the game. When taking damage, it also plays a damage animation.

To help with debugging, the enemy's sight and attack ranges are drawn as spheres in the game editor.