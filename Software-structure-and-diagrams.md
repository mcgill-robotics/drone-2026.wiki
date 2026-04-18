### State Diagrams ###
Considering AEAC 2026 rules, the following state diagrams represent the two tasks that will be accomplished by the drone.

![DroneUMLStateMachine (2)](https://github.com/user-attachments/assets/c530475d-6401-4c67-923d-04682878864f)

Notes:
- Object detection and reconfiguring pathfinding/geofencing should happen concurrently with the flight window.
- Looping happens before any object detection happens, so we must go to the site after looping only.
- 


![Mission 2 State Diagram (1)](https://github.com/user-attachments/assets/23f2e14d-50df-4acb-adcc-b6383b484b9f)

This is the class diagram (tentative):

<img width="684" height="385" alt="Screenshot 2025-11-29 at 12 49 54 PM" src="https://github.com/user-attachments/assets/103ce08c-fa8c-46fe-8fc7-3d35dd585c95" />

### mission controller list of functions ###
Due to the size of the controller functionality code, below is the list of functions present for use, as well as a small description of each function.