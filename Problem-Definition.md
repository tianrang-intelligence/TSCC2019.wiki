## Problem Introduction
Traffic congestion is one of the most severe urban issues nowadays, which has resulted in tremendous economic cost and waste of people's time. Congestion is caused by many factors, such as overloaded number of vehicles and bad design of road structures. Some factors may require more sophisticated policy or long-term planning. But one direct factor that could be potentially improved by today's big data and advanced learning technology is traffic signal control. Therefore, this competition is hosted to encourage people to design novel and effective algorithms to allocate time resource for traffic lights reasonably and to mitigate traffic congestion.

## Problem Definition

This competition provides the traffic flow data, traffic scenario data (single intersection), the simulator and a basic signal plan to the participants. During the first stage of the competition, the participants are required to provide the traffic signal plan for that traffic scenario. During the second stage, the participants are required to submit the model that generates the signal plan. The final result is the travel time of vehicles based on the traffic signal plans.

As shown in figure below, this competition will take a traffic scenario as input for a traffic simulator. The participants are required to provide the traffic signal plan for that traffic scenario. The final result is the travel time of vehicles based on the traffic signal plans. 

<div align="center"><img width="200" height="200" src="https://uploader.shimo.im/f/ILv7ciL1jaQX33B8.png!thumbnail"/></div>

### Input to traffic signal controller 

Traffic signal control takes traffic situation as input. This input comes from the simulator, which requires road network and traffic flow as its input.

Road network describes the geometrical structure of the road network (roads, lanes, intersections). The candidate phases for each intersection are also included in road network file. 

Traffic flow data describes the planned route of a vehicle. For each vehicle, we have a starting time ts, and a traveling route consisting of each road segment that this vehicle will pass through. 

### Output

Traffic signal controller generates traffic signal plan and the simulator takes that as input to run the traffic for the next second. For one intersection, the output of the signal plan is a number per second. This number indicates which phase this intersection will use for this second. In particular, a mandatory 5-second yellow phase (represented as 0) is applied if and only if when the phase is going to change, e.g., from 1 to 2. 

## Evaluation

### Evalutation metric: average travel time. 

For those vehicles which complete the trip from the starting road to the ending road, we define the timestamp it reaches the destination (enter the last road segment) as t_e. Then the travel time is defined as the time difference between its starting time t_s and ending time t_e and it is calculated by:

<div align="center"><img width="150" height="30" src="https://uploader.shimo.im/f/WvuJ2Yv3s7QoKWhZ.png!thumbnail"/></div>

As for the rest of the vehicles which have not reached the destination when the system time is over at timestamp T_max, their travel time is calculated as:

<div align="center"><img width="150" height="30" src="https://uploader.shimo.im/f/sWsGoqQCPoQVvanH.png!thumbnail"/></div>

Then for one test scenario, the metric **Travel Time** is calculated as the average travel time of all vehicles:

<div align="center"><img width="160" height="50" src="https://uploader.shimo.im/f/C6ACttroHmMaYLgb.png!thumbnail"/></div>

where n is the number of vehicles.

Obviously, the objective of this problem is to seek a better signal timing plan to minimize the average travel time T.

### Overall Score

For each test scenario i, we have a baseline travel time b_i, then the score of the ith scenario is computed as the **relative improvement over the baseline results**:
![图片](https://uploader.shimo.im/f/W3EE3j5KBDULyr2u.png!thumbnail)

The baseline result is based on the result from SOTL algorithm, which is provided in the sample code. 

For n different scenarioes, the overall score is:
![图片](https://uploader.shimo.im/f/yEehUkng6XIpLnaR.png!thumbnail)


##  Submission Requirements

### First Stage: submitting signal plan files 

- This file needs to have same format with '[signal_plan.txt](https://uploader.shimo.im/f/BdtT2wcYyFYYKbcO.txt)'. 
- The file needs to have a '.txt' extension.
- Each row represents a signal phase at that second.
- A mandatory 5-second yellow phase (represented as 0) is applied if and only if when the phase is going to change.
- There should be T+1 rows in this file. (First row for the header, and the next T rows for the signal phase). T is the length of the experiment in seconds.
- All signal timing files need to be put into 'signal_plan_your_team_id.zip' and submitted together.

### Second Stage: TBD
  

## References
1. Sample code
2. Book1
3. Book2




