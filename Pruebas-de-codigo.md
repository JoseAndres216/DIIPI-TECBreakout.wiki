# Pruebas de codigo

![](https://media.discordapp.net/attachments/761075449547063297/893361136114733136/Captura_de_pantalla_de_2021-09-30_22-57-55.png?width=1173&height=660)

***

## How to play?

Breakout is a simple game that counts with a server-client socket connection to work:

![](https://media.discordapp.net/attachments/761075449547063297/893361137389797386/Captura_de_pantalla_de_2021-09-30_22-57-24.png?width=1173&height=660)

The logic is not complicated, you have different kind of blocks, a bar and a ball to destroy those blocks:

![](https://media.discordapp.net/attachments/761075449547063297/893361138086076478/Captura_de_pantalla_de_2021-09-30_22-57-40.png?width=1173&height=660)

Once in the game, you'll be able to see the blocks in the upper part of the window, the ball and the bar that will moves according to your mouse movement:

![GIF1](https://user-images.githubusercontent.com/49073376/135568263-7b3db647-9b71-408b-9134-d84c0e76d4aa.gif)

***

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

### Increase Bar Size



### Decrease Bar Size



### Increase Ball Speed



### Decrease Ball Speed



### Increase Player Lives



### Decrease Player Lives



### Increase Player Points



### Decrease Player Points



***

## Link for the complete test videos

Click [here](https://youtu.be/qTcNH3Y_Ilc) to see a test video.