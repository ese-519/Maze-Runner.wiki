Welcome to the MazeRunner wiki!

Project：

It is fun to control a ball by hand to escape from a maze. What’s more, you can control it by a Joystick. For something even better, the ball can get out of the maze by itself. The project is wireless, instant and controllable. The Joystick is one of the most direct ways to control the maze. Roll the Joystick to control the direction of the maze to let the ball out. When you want to get rid of using the hand, the camera will take instant photos and give feedback to the computer. The computer will control the maze board automatedly.

Baseline Goal：

Baseline1: Make the basic frame for the 10’*10’ maze 

Baseline2: Use the motor to control the maze move in four directions

Baseline3: Use Joystick to control the maze to let the ball out Reach Goals 

Reach1: Use Solid works to build a competitive frame 

Reach2: Identify the path of the maze through the camera 

Reach3: Program the best way then re-plan the path again if necessary 

Reach4: Optimize the algorithm

Code：

V1 is the basic function of calculating the path using BFS, and show it in arrow sequences.

example result: There are 60 steps to get out ↓ ↓ → → → → → → → → → → → → ↓ ↓ ↓ ← ← ← ← ← ← ← ← ↓ ↓ ↓ → → → → → → → → ↓ ↓ ↓ ← ← ← ← ← ← ← ← ↓ ↓ ↓ → → → → → → → → → →

Total time cost: 0.4018065929412842

V4 is the Joystick program to manually control.
![](https://camo.githubusercontent.com/ab54a5c2a472c100302c4b44649984f1bb7c45e2/68747470733a2f2f6368616c6c656e6765706f73742d73332d6368616c6c656e6765706f73742e6e6574646e612d73736c2e636f6d2f70686f746f732f70726f64756374696f6e2f736f6674776172655f70686f746f732f3030302f3733342f3033382f64617461732f67616c6c6572792e6a7067)



V606 is the auto control, with calibrating the ball position.

Basically, we need to analyze the maze path first. Take an overview picture of the maze (Fig 3.1), using raspberry pi camera module. The resolution, iso, framerate can be set by picamera. After that, we could use OpenCV to detach the path from the whole maze. Basically, read the image from memory, the picture is in the form of NumPy array. Transfer the array to the HSV space, and take the mask of determined color, in this case, blue. While in reality, due to the hood of the whole maze, the picture a in a very dark situation, so the blue is very close to black. Also, the ball color should take into consideration the path mask. Then we add all those color to make a mask of the maze. In the motor control, we need the position of the ball as a feedback, so also take a mask of the ball color only, then determine the coordinate. As we can see from the picture below, the is not a single ball, the axis of the motor is also the same color as the ball. So we judge the real position by how large the black area is. Now we know the maze matrix and the ball matrix. Usually, the size of the maze is by the resolution of the camera. While we can not analyze the maze by a large size, we figure out to resize the maze using inter cubic method. To have a better matrix, take the real size of the maze as the new size of the matrix.
![](https://camo.githubusercontent.com/405f221c72ebd3e6b8388f85f522dbe03b2d0c13/68747470733a2f2f6368616c6c656e6765706f73742d73332d6368616c6c656e6765706f73742e6e6574646e612d73736c2e636f6d2f70686f746f732f70726f64756374696f6e2f736f6674776172655f70686f746f732f3030302f3733342f3034362f64617461732f67616c6c6572792e6a7067)



After we got the maze matrix, use the method mentioned in V1, to calculate the shortest way out. Everytime the motor make a move, it needs to return to the horizontal plane. Also, take the current ball coordinate as a feedback input, recalculate the path using BFS.
![](https://camo.githubusercontent.com/49603acdce095c9190836d1b90541e89f6a1af6b/68747470733a2f2f6368616c6c656e6765706f73742d73332d6368616c6c656e6765706f73742e6e6574646e612d73736c2e636f6d2f70686f746f732f70726f64756374696f6e2f736f6674776172655f70686f746f732f3030302f3733342f3034382f64617461732f67616c6c6572792e6a7067)


V607 fixed some one-move problems, that is the program would not be stuck at some point due to the coordinate of the ball itself.