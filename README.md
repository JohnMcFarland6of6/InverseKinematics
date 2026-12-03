# InverseKinematics
This repository has the genomes/connectomes that I would present during our meetings. Below are the dates of our meetings followed by the weekly goat set that meeting. Unfortunately, due to some saving issues, the genome presented for week 3's task was not saved. The work for it can be seen in later genomes however the original file is gone. The videos, summaries, and final write up are also included.  
Meeting 1 9/11/26 
Use your webcams feed to move the simulated arm to touch a sphere in your simulation.

Meeting 2 9/18/26 
Implement the color filter circuit. This circuit takes in a visual area, splits it into its R,G,B values, and only returns neurons that fire in R and G, but not B.

Meeting 3: 9/25/26 
Create a circuit or custom connectivity rules that sweep a 6-motor output through a set of coarse positions in a repeating, orderly sequence. This circuit trains the robot by mapping rough motor movements to the location of the end effector. 

Meeting 4 10/2/26: 
This week's goal is to compress the outputs from the three XYZ cameras' yellow filters into a single XYZ composite area. Make a memory area and connect the XYZ composite area to it with an episodic rule. Also, create an episodic memory from the motor output area. Connect these two memory areas with an associative rule, ensuring the connection direction is correct. 

Meeting 5 10/9/26: 
Please augment Error Correction into your project and create the state validation areas. Error correction makes fine movements to the robot while 

Meeting 6 10/16/26: 
Propose changes to Error Correction and Color Filter and make them.
My error correction circuit change were to make its speed change depending on how far from the ball it is. 
The Y error correction was changed to have a lower goal and needed MP accumulation to move onto closeness gauge. 
The closeness gauge was changed to accept a wider range of inputs to begin picking up the ball to accommodate for the MP accumulation leading to same variance.  
My Color filter circuit change was to make the circuit more like an object, with one input and one output. 

Meeting 7 10/26/26: 
Begin work on final project 

Meeting 8 10/30/26: 
Post circuits and circuit summaries on the brain hub. 

Meeting 9 11/6/25: 
Create video summaries and beign final write up.

Meeting 10 11/13/26: 
Finish Final write up.

Meeting 11 11/20/26: 
Post genome on Brain Hub with videos and write up. PR genome to repository. 
 
