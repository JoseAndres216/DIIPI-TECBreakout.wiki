# Pruebas de codigo

![](https://media.discordapp.net/attachments/761075449547063297/893361136114733136/Captura_de_pantalla_de_2021-09-30_22-57-55.png?width=1173&height=660)

***

# How to play?

Breakout is a simple game that counts with a server-client socket connection to work:

![](https://media.discordapp.net/attachments/761075449547063297/893361137389797386/Captura_de_pantalla_de_2021-09-30_22-57-24.png?width=1173&height=660)

The logic is not complicated, you have different kind of blocks, a bar and a ball to destroy those blocks:

![](https://media.discordapp.net/attachments/761075449547063297/893361138086076478/Captura_de_pantalla_de_2021-09-30_22-57-40.png?width=1173&height=660)

Once in the game, you'll be able to see the blocks in the upper part of the window, the ball and the bar that will moves according to the mouse movement:

![GIF1](https://user-images.githubusercontent.com/49073376/135568263-7b3db647-9b71-408b-9134-d84c0e76d4aa.gif)

***

# Game Elements

## Blocks

### Single Blocks:

The single blocks require one hit to be destroyed and they give the player 10 points.

![GIF2](https://user-images.githubusercontent.com/49073376/135569183-30b0e5d9-29a1-4cb1-9216-e7452f71a12c.gif)

### Double Blocks:

The double blocks require two hits to be destroyed and they give the player 15 points (5 points in the first hit and 10 points in the second hit).

![GIF3](https://user-images.githubusercontent.com/49073376/135570099-8caea248-60e0-4853-8285-cf2a59f7c02c.gif)

### Triple Blocks:

The triple blocks require three hits to be destroyed and they give the player 20 points (5 points in the fisrt hit, 5 points in the second hit and 10 points in the third hit).

![GIF4](https://user-images.githubusercontent.com/49073376/135571152-1bcad395-0084-46c2-aae8-a575981565e9.gif)

### Depth Blocks and Intern Blocks:

The depth blocks are special blocks, they don't give the player any point or get destroyed neither, but they will increase the ball depth in one depth point per hit.

The intern blocks are special blocks and the points they give depend on the ball depth, if they are hit by a ball using depth they will give the player 30 points, otherwise they will give the player only 10 points.

![GIF5](https://user-images.githubusercontent.com/49073376/135572756-a004a109-3dbd-4ac5-8cbc-0a3e99b53c67.gif)

### Surprise Blocks:

The surprise blocks are very special blocks, they don't give the player any point by themselves, but they can play a random surprise event, they will be fully explained in the next part.

***

## Surprises

### Increase Ball Speed

![GIF15](https://user-images.githubusercontent.com/49073376/135601376-dac21164-e99d-42f8-bfc6-48926d2cda73.gif)

### Decrease Ball Speed

![GIF7](https://user-images.githubusercontent.com/49073376/135583550-79a1452b-4ce9-474e-a01d-22e217cc9a8e.gif)

### Increase Bar Size

![GIF10](https://user-images.githubusercontent.com/49073376/135586260-1b961f35-e658-4be3-ad6b-fa9a01d35e4e.gif)

### Decrease Bar Size

![GIF9](https://user-images.githubusercontent.com/49073376/135584960-786df988-3763-405d-9090-cf58141f1b17.gif)

### Increase Player Lives

![GIF11](https://user-images.githubusercontent.com/49073376/135587078-ade093ac-49fc-48b2-ba94-d3e271bedf6d.gif)

### Decrease Player Lives

![GIF12](https://user-images.githubusercontent.com/49073376/135588531-545865dd-864b-4d15-9801-5107eb7d2241.gif)

### Increase Player Points

![GIF6](https://user-images.githubusercontent.com/49073376/135574713-0865fefa-2d93-466e-9563-5fa17de3fe39.gif)

### Decrease Player Points

![GIF8](https://user-images.githubusercontent.com/49073376/135584111-15f5cae4-4897-4019-8bb5-b13cec7c4e77.gif)

***

## Bar

The player will count with a bar that moves according to the mouse movements and it can increase or decrease it's size with different events according to surprises, points, etc.

![GIF13](https://user-images.githubusercontent.com/49073376/135589281-86ff5552-7fa5-4343-8b2e-66fcf020d37d.gif)

Besides, the player will be able to rotate the bar, in order to "shot" the ball in a determinated direction, increasing the ball speed.

![GIF20](https://user-images.githubusercontent.com/49073376/135693139-a52beb5f-ab58-4b47-821d-af155e5f4acf.gif)

Finally, in case the bar decreases it's size at the point of dissapear, the game will be over.

![GIF16](https://user-images.githubusercontent.com/49073376/135602595-4c990ae0-5189-4ce8-8335-137c357e9b43.gif)

***

## Ball

The player will also have a ball that can hit and break the blocks, this ball can increase it's speed according to how many times it hits the bar.

![GIF14](https://user-images.githubusercontent.com/49073376/135603111-73514a36-4ac0-4eb0-9663-1e8f2de69b43.gif)

If the player lose a ball it will decrease the player's lives and the size of the bar, making the game more difficult.

![GIF18](https://user-images.githubusercontent.com/49073376/135604060-7b25dffd-d400-49d8-b708-95ead4ee0ce0.gif)

***

# When does the game end?

If the player breaks all the blocks in the upper part of the window (except depth blocks), the player will win the game.

![GIF17](https://user-images.githubusercontent.com/49073376/135603418-1ec40c14-1556-44b5-acff-1c264f08ea27.gif)

Otherwise, if the player loses all the lives or makes the bar dissapear, the game will be over.

![GIF19](https://user-images.githubusercontent.com/49073376/135604624-8bf07f11-05c5-4cac-b94b-95110c30ad3a.gif)

***

# Link for the complete test videos

Click [here](https://youtu.be/3KyiME5lGMs) to see a the test video I.

Click [here](https://youtu.be/RXWrRR1_gDI) to see a the test video II.

Click [here](https://youtu.be/wA7RAkvwvyA) to see a the test video III.

Click [here](https://youtu.be/4XmHu4YNkRI) to see a the test video IV.

Click [here](https://youtu.be/DpG5hT7wzno) to see a the test video V.

Click [here](https://youtu.be/H-8Pkp1vpm8) to see a the test video VI.