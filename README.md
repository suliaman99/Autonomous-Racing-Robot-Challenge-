# Autonomous-Racing-Robot-Challenge-
That is a home work that is given to me by Mr.Gaber in a Robotic class


# Autonomous Racing Robot Challenge

## Research questions

### 1. How can a robot distinguish between occupied and free space using LiDAR?

An occupied place reflects the light emitted by the LiDAR. The LiDAR measures the time it takes for the light to be emitted and received back, so the robot knows the distance between itself and the obstacle.

### 2. How can the robot determine which direction is safest to travel?

If the robot has to choose between two directions, it can use the information from the LiDAR to work out which one has the sharper turn. In many cases, however, it would not be able to do that, since it does not have a map.

### 3. Is driving toward the farthest detected point always a safe decision?

No, not at all, even though that would be the fastest way. Driving as fast as possible without being able to see what is coming next would be catastrophic. We do not have the map, and the information we are missing can cause problems in controlling the car.

### 4. How can the robot consider its own physical width when navigating?

I think this should be pre-programmed into the robot's parameters. I do not see the robot finding it out by itself.

### 5. How should the robot adjust its velocity when approaching a sharp turn?

It should decrease its velocity.

### 6. How can the robot navigate an unknown environment without building a map?

It can use a closed-loop system, with a PID controller or another kind of controller, to adjust its speed according to:

- the distance between the robot and the obstacle
- the angle of the robot
- how sharp the turn is

### 7. How does the robot continuously update its decisions while moving?

Through a control system.

## Algorithm

The algorithm I have in mind is a PID control loop.

**Constants**

- Mass of the vehicle
- Size of the vehicle

**Variables**

1. Velocity
2. Acceleration
3. What the LiDAR sees

The LiDAR gives a 2D scan, which can be broken down into:

- the angle of the obstacle relative to the car frame
- the distance between the car and the obstacle

**Stopping rule**

There must also be some kind of algorithm that tells the car to stop when it does not know what is coming. It is better to stop there, because we cannot see what is after the turn.

## Block diagram

![Block diagram of the racing robot](block_diagram.png)

The LiDAR and the IMU are the inputs. The computing unit holds the control algorithm and the PID controller. The outputs are the motor driver for the motor, and the steering system.

## Flowchart

![Flowchart of the decision-making process](flowchart.png)
