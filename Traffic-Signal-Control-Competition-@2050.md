## 0. Motivation

Traffic congestion is one of the most severe urban issues nowadays, which has resulted in tremendous economic cost and waste of people's time. Congestion is caused by many factors, such as overloaded number of vehicles and bad design of road structures. Some factors may require more sophisticated policy or long-term planning. But one direct factor that could be potentially improved by today's big data and advanced learning technology is traffic signal control. Therefore, a competition is hosted to encourage people to design novel and effective algorithms to allocate time resource for traffic lights reasonably and to mitigate traffic congestion.

## 1. Problem Definition

As shown in figure below, this competition will take a traffic scenario as input for a traffic simulator. The participants are required to provide the traffic signal plan for that traffic scenario. The final result is the travel time of vehicles based on the traffic signal plans. 

<div align="center"><img width="200" height="200" src="https://uploader.shimo.im/f/p7gCtFOTrA4hlzFw.png!thumbnail"/></div>
<div align="center"><img width="230" height="230" src="https://uploader.shimo.im/f/bLIYcyRG7eEkbOtC.png!thumbnail"/></div>

Input 

Road network: This file describes the geometrical structure of the road network (roads, lanes, intersections), and their connection relationship. The potential signal phase is also defined in this file.

Traffic data: For each vehicle, we have a starting time ts, and a traveling path consisting of each road segments that this vehicle will pass through. In our problem setting, the vehicle always starts from an starting road segment and it ends after entering the last road segment (after this, this vehicle will be running freely out of the system). 

Output

Traffic Signal Controller: For each intersection, a signal timing plan file which specifies the phase for each second should be generated. Particularly, a mandatory 5-second yellow phase (represented by 0) is applied if and only if when the phase is going to change, e.g., from 1 to 2. (One integer stands for a phase and details are displayed in Section 3.3.) This file will mediate the moving of the traffic flow in the simulator.

Evaluation:  The evaluation metric is average travel time. 

For those vehicles which complete the trip from the starting road to the ending road, we define the timestamp it reaches the destination (enter the last road segment) as t_e. Then the travel time is defined as the time difference between its starting time t_s and ending time t_e and it is calculated by

![图片](https://uploader.shimo.im/f/WvuJ2Yv3s7QoKWhZ.png!thumbnail)

As for the rest of the vehicles which have not reached the region until the simulation ends, their ravel time is calculated as follows where T is the given running time of the simulator

![图片](https://uploader.shimo.im/f/zedGePtBRNUzj8GS.png!thumbnail)

Note that, t_s is the planed starting time of one vehicle (according to the traffic data). This means that, if the entering road segment is congested, the time for one vehicle to actually enter the system might be later than t_s.

Then for one test scenario, the metric **Travel Time** (TT) is calculated as the average travel time of **n** vehicles

![图片](https://uploader.shimo.im/f/hdR4dT5JhfsmiWvN.png!thumbnail)

Obviously, the objective of this problem is to seek a better signal timing plan to minimize the Travel Time (TT).
## 2. Getting Started

In this section, we describe how to set up the environment with the simulator and how to run the simulator with the given traffic signal plan.  
### 2.0 Sample code download
Download the sample code from [https://github.com/zxsRambo/competition](https://github.com/zxsRambo/competition)
### 2.1 Environment setup
Docker is used by default to set up the competition environment. Beginners to dockers may need to refer to the docker tutorial in [https://docker-curriculum.com/](https://docker-curriculum.com/). 
#### 2.1.0 Set up a docker environment
There are two ways to set up the docker environment.

**Option 1. Use the default docker image.** One basic image has been built in advance, which sets up the environment for CityFlow, Tensorflow and Keras.
You can pull this image from DockerHub to your computer by the following command:

```bash
docker pull synthzxs/competition:latest
docker tag synthzxs/competition competition
```

Or, you can download the image from the online box ([https://jbox.sjtu.edu.cn/l/vuB3o5](https://jbox.sjtu.edu.cn/l/vuB3o5)), and load this image by:

```bash
docker load --input competition:latest.tar
```

**Option 2. Build your own docker image using dockerfile.** The original dockerfile is provided and the images can be built from scratch. The guide to build such a image is as follows. You need run the following command in ./Docker/ 

```bash
docker build -t competition -f competition.dockerfile --rm context/
```

#### 2.1.1 Check the environment

```bash
docker run -it --rm -v local_absolute_path:/competition competition:latest /bin/bash
cd /competition
```

The command above will build a docker container, where the **local absolute directory** of your project is mounted in the contrainner. Everytime you want to run a code, please remember to start a container and run the code inside the container.

When the image is successfully built in the system, you can check whether the environment is set up correctly by the following commands:

```bash
python3 -c "import engine" # success if no error
```

### 2.2 Run the simulator with the default signal plan
You can first run the simulator using the default signal plan which is defined in the road network file. The command is:

```bash
python3 run_default_plan.py --scenario 1
```

Here we use an integer to stand for a scenario and commands below are similar. **Default scenario is 0.**

In run_default_plan.py, the main \


code segment is shown below, where the simulator (Engine) takes road netwrok and traffic data as input and operates the default signal plan.

```python
rlTrafficLight = False # this will allow the default signal plan in road network
eng = engine.Engine(sim_setting_default["interval"],
                    sim_setting_default["threadNum"],
                    sim_setting_default["saveReplay"],
                    sim_setting_default["rlTrafficLight"],
                    sim_setting_default["changeLane"])
roadnetFile = "data/uniform_200/roadnet.json"
flowFile = "data/uniform_200/flow.json"
eng.load_roadnet(roadnetFile)
eng.load_flow(flowFile)	
for step in range(num_step):
	eng.next_step()
    eng.get_...()
    ...
```

### 2.3 Run the simulator by reading a signal plan from file
Then, you can also prepare a signal plan file and run the simulator using it. The command is:

```bash
python3 run_signal_plan.py --scenario 1
```

This customized signal plan will replace the default plan to control traffic signal. The signal plan takes the format that the first line is fixed as a header 'phase' and the following lines are the indices of the phase for each second. The rule about the phase order is defined in Section 1 (signal timing plan file), and the meaning of the phase indices will be introduced in Section 3. A sample signal plan can is as follows:
```
phase
1
1
0
0
0
0
0
2
...
```

The follwing code segment in 'run_signal_plan.py' illustrates how to run a pre-defined signal plan from file. The 'rlTrafficLight' must be set True to ignore the default signal plan.  

```python
eng = engine.Engine(sim_setting_control["interval"],
                    sim_setting_control["threadNum"],
                    sim_setting_control["saveReplay"],
                    sim_setting_control["rlTrafficLight"],
                    sim_setting_control["changeLane"])
roadnetFile = "data/uniform_200/roadnet.json"
flowFile = "data/uniform_200/flow.json"
planFile = "data/uniform_200/signal_plan.txt"
eng.load_roadnet(roadnetFile)
eng.load_flow(flowFile)
plan = open(planFile)
plan.readline()
for step in range(num_step):
	phase = int(plan.readline())
	eng.set_tl_phase("intersection_1_1", phase)
    eng.next_step()
    eng.get_...()  
```

### 2.4  Evaluation

You can just run the following command with a specific scenario to get the evaluation result. 

```bash
python3 evaluate.py --scenario 1
```

evaluate.py takes the signal plan as the input and outputs a score for the proposed method. And it is very simple to run this code.

```python
def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--scenario", type=int, default=0)     
    args = parser.parse_args()

    sim_setting = sim_setting_control
    sim_setting["num_step"] = 3600

    evaluate_one_traffic(sim_setting, args.scenario)
```

## 3. Traffic Signal Controller Sample Code

Here we provide a sample code to illustrate how to generate a traffic signal plan based on the traffic environment. The algorithms used here is self-organizing traffic light (SOTL) and reinforcement learning. 
The sample code is here: [https://github.com/zxsRambo/competition](https://github.com/zxsRambo/competition) and you can use following commands to run these two methods respectively.

```bash
python3 run_sotl.py --scenario 1
```

```bash
python3 run_rl.py --scenario 1
```

### 3.1 Preliminary

![图片](https://uploader.shimo.im/f/tTimLWAs6ZwYxcsf.png!thumbnail)

Figure 1 Description of the intersection

* **Road**: For an intersection, there are several starting roads from which vehicles come. In Figure 1 shows a typical intersection with four starting roads named as 'Road_W', 'Road_S', 'Road_E', and 'Road_N' respectively.
* **Lane**: Each starting road can be divided into one or multiple lanes, indexed by 0, 1, ... from the inside to the outside. Lane_id = road_id_{i}, where i is the lane index.
* **Road****l****ink (road id - road id)**: A roadlink is defined as the traffic moving from one road towards another road, i.e., Road_W->Road_E. Note that there might be more than one lane for each road in a specific roadlink, e.g., there are two lanes on the Road_W towards Road_E. Roadlinks are contained in the list of intersection["roadLinks"]. Each roadlink is stored in a dictionary like:

```python
road_link = {"type":..., "startRoad":..., "endRoad":...,
             "direction":..., "laneLinks":...}
```

* Lanelink: A roadlink consist of several lanelinks. The dictionary of lanelink is like:

```python
lane_link = {"startLaneIndex":..., "endLaneIndex":..., "points":...}
```

The part of points can be neglected for the control method design. "startLaneIndex" means the lane index of the start road while "endLaneIndex" is the lane index of the end road.
* **Signal phase: **A specific combination of roadlinks can form a signal phase.

Given a road network, all the components mentioned above are defined beforehand. You are suggested to read the file of roadnet at the beginning. It is very important to figure out the mapping from lanes to the signal phase, because in the simulator, you can only get information like the number of vehicles in the lane level but you are required to control the signal phase rather than a single lane. 

Here is an example of a control algorithm. In these codes, you will know how to get features from the simulator, how to map lanes to a phase, and how to set the phase more clearly.
## 3.2 Read traffic environment from simulator 
In the [cityflow_env.py](https://github.com/zxsRambo/competition/blob/master/cityflow_env.py), a class of the cityflow environment is provided. There is a function to get the state features of the environment.

```python
def get_state(self):
    state = {
    # {lane_id: lane_count, ...}
    state['lane_vehicle_count'] = self.eng.get_lane_vehicle_count() 
    # {lane_id: lane_waiting_count, ...} 
    state['lane_waiting_vehicle_count'] = self.eng.get_lane_waiting_vehicle_count()  
    # {lane_id: [vehicle1_id, vehicle2_id, ...], ...}
    state['lane_vehicles'] = self.eng.get_lane_vehicles() 
    # {vehicle_id: vehicle_speed, ...} 
    state['vehicle_speed'] = self.eng.get_vehicle_speed()  
    # {vehicle_id: distance, ...}
    state['vehicle_distance'] = self.eng.get_vehicle_distance() 
    state['current_time'] = self.eng.get_current_time()
    state['current_phase'] = self.current_phase
    state['current_phase_time'] = self.current_phase_time
    return state
```

### 3.3 Calculate traffic signal plans

As mentioned above, for a control algorithm, the mapping from lanes to a phase is crucial. We obtain the mapping by the function ***parse_roadnet(roadnetfile)***.

The first step is to read the roadnet json file into a dictionary with the intersection_id as the key and the details of this intersection as the value.

```python
roadnet = json.load(open(roadnetFile))
```

Then we process each intersection respectively. 

```python
lane_phase_info_dict = {}
for intersection in roadnet["intersections"]:
    if intersection['virtual']:
        continue
    lane_phase_info_dict[intersection['id']] = {
                        "start_lane": [],
                        "end_lane": [],
                        "phase": [],
                        "phase_startLane_mapping": {},
                        "phase_roadLink_mapping": {}
                        }
```

For an intersection, we record the mapping in a dictionary. Note that only non-virtual intersections are controlled by the traffic signal.

You can traverse the list of intersection["roadLinks"] and then the list of road_link["laneLinks"] to record the roadLink_lane_pair, showing which lane pairs form a roadlink.

```python
road_links = intersection["roadLinks"]
start_lane = []
end_lane = []
# roadLink includes some lane_pair: (start_lane, end_lane)
roadLink_lane_pair = {ri: [] for ri in
                      range(len(road_links))}  

for ri in range(len(road_links)):
    road_link = road_links[ri]
    for lane_link in road_link["laneLinks"]:
        sl = road_link['startRoad'] + "_" + str(lane_link["startLaneIndex"])
        el = road_link['endRoad'] + "_" + str(lane_link["endLaneIndex"])
        start_lane.append(sl)
        end_lane.append(el)
        roadLink_lane_pair[ri].append((sl, el))

lane_phase_info_dict[intersection['id']]["start_lane"] = sorted(list(set(start_lane)))
lane_phase_info_dict[intersection['id']]["end_lane"] = sorted(list(set(end_lane)))
```

Finally, we can figure out the mapping from lanes to a phase.

```python
for phase_i in range(1, len(intersection["trafficLight"]["lightphases"])):
    p = intersection["trafficLight"]["lightphases"][phase_i]
    lane_pair = []
    start_lane = []
    for ri in p["availableRoadLinks"]:
        lane_pair.extend(roadLink_lane_pair[ri])
        if roadLink_lane_pair[ri][0][0] not in start_lane:
            start_lane.append(roadLink_lane_pair[ri][0][0])
    lane_phase_info_dict[intersection['id']]["phase"].append(phase_i)
    lane_phase_info_dict[intersection['id']]["phase_startLane_mapping"][phase_i] = start_lane
    lane_phase_info_dict[intersection['id']]["phase_roadLink_mapping"][phase_i] = lane_pair
```

The information of phases is stored in the list of intersection["trafficLight"]["lightphases"] and the index of the list just represents a phase. Note that the phase #0 is ignored since it serves as the yellow signal and it is not controlled by the algorithm. 
Each phase contains a certain number of roadlinks so given available roadlinks, lanes of the phase can be known through roadLink_lane_pair.

#### 3.3.1 SOTL method

As for the SOTL([run_sotl.py](https://github.com/zxsRambo/competition/blob/master/run_sotl.py)), it is a simple adaptive method for traffic signal control.

```python
def choose_action(self, state):
    cur_phase = state["current_phase"]
    print("Time: {}, Phase: {}".format(state['current_time'], cur_phase))
    if state["current_phase_time"] >= self.phi:
        num_green_vehicle = sum([state["lane_waiting_vehicle_count"][i] for i in self.phase_startLane_mapping[cur_phase]])
        num_red_vehicle = sum([state["lane_waiting_vehicle_count"][i] for i in self.lane_phase_info[self.intersection_id]["start_lane"]]) - num_green_vehicle
        if num_green_vehicle <= self.min_green_vehicle and num_red_vehicle > self.max_red_vehicle:
            self.action = cur_phase % len(self.phase_list) + 1
    return self.action
```

There are some pre-defined parameters, *minimum green time **\**phi,* *minimum waiting vehicles* *on the lanes with a green signal*, and *the threshold of waiting vehicles on the lanes with a red signal*. When the following three conditions are satisfied, the phase will be set to the next one.

(1) the time of current phase exceeds the minimum green time \phi;
(2) the number of "green vehicles" is less than the min waiting vehicles on green lanes;
(3) the number of "red vehicles" surpasses the threshod of waiting vehicles on red lanes;

#### 3.3.2 Reinforcement learning method

Apart from SOTL, a simple deep q-learning algorithm ([run_rl.py](https://github.com/zxsRambo/competition/blob/master/run_rl.py)) is also provided to calculate traffic signal plan. In this sample code, there are following definitions.

* state: number of vehicles on the starting lane, current phase 
* reward:  the total number of waiting vehicles on the starting lane
* action: set the signal to some phase every 10 seconds
* model: DQN with 2 hidden layers

The following code segement illustrates these four definitions in the sample code.

```python
# state definition in run_rl.py
state = env.get_state()
state = np.array(list(state['start_lane_vehicle_count'].values()) + [state['current_phase']]) # a sample state definition
state = np.reshape(state, [1, state_size])

# action definition in run_rl.py
action = phase_list[agent.choose_action(state)]

# reward function in CityFlow.py
lane_waiting_vehicle_count = self.eng.get_lane_waiting_vehicle_count()
reward = -1 * sum(list(lane_waiting_vehicle_count.values()))  

# model network in agent.py
model = Sequential()
model.add(Dense(40, input_dim=self.state_size, activation='relu'))
model.add(Dense(40, activation='relu'))
model.add(Dense(self.action_size, activation='linear'))
```

Please note that this reinforcement learning algorithm is just for your reference and you may need to redesign more suitable rl algorithm, including network structure, state definition, reward function and so on.

### 3.4 Feed one traffic signal to simulator

In particular, we recommend that you implement your control method in an agent class as we write in [agent.py](https://github.com/zxsRambo/competition/blob/master/agent.py). A function of choose_action in this class return an action to tell the simulator next phase that should be set.

In [cityflow_env.py](https://github.com/zxsRambo/competition/blob/master/cityflow_env.py), the step function in the cityflow_env class controls the simulator to carry out an action. Please pay attention that there is a mandatory 5-second yellow signal when the phase is going to change. And then the phase is set through the function ***self.eng.set_tl_phase("intersection_1_1", self.current_phase)***. Two paramters of set_tl_phase are the intersection_id and phase_id.

```python
def step(self, next_phase):
    if self.current_phase == next_phase:
        self.current_phase_time += 1
    else:
        self.current_phase = next_phase
        self.current_phase_time = 1

    self.eng.set_tl_phase("intersection_1_1", self.current_phase)
    self.eng.next_step()
    self.phase_log.append(self.current_phase)
```

## 4. Data

First stage:

| uniform_1_1_200   | scenario_0   | 
|:----:|:----:|
| uniform_1_1_400   | scenario_1   | 
| uniform_1_1_600   | scenario_2   | 
| synthetic-day-p5-d0-WE4435-EW5287-SN5287-NS5287-WN3582-ES3921-NE3921-SW3921-35641-9h-2145   | scenario_3   | 
| hangzhou_baochu_tiyuchang_1h_8_9_2231.json   | scenario_4   | 
| hangzhou_kangning_huazhong_1h_7_8_827.json   | scenario_5   | 
| hangzhou_baochu_tiyuchang_1h_2021   | scenario_6   | 
| hangzhou_baochu_tiyuchang_1h_7_8_1848.json   | scenario_7   | 
| hangzhou_shenban_shixiang_1h_7_8_1671.json   | scenario_8   | 

Second stage:
| synthetic-day-p3-d0-WE3985-EW4754-SN4905-NS4905-WN3226-ES3538-NE3620-SW3620-32553-21h-1052.json   | scenario_0   | 
|:----:|:----:|
| hangzhou_kangning_huazhong_1h_8_9_743.json   | scenario_1   | 
| hangzhou_qingchun_yanan_1h_7_8_1289.json   | scenario_2   | 
| hangzhou_qingchun_yanan_1h_8_9_1417.json   | scenario_3   | 
| hangzhou_shenban_shixiang_1h_8_9_2032.json   | scenario_4   | 
| hangzhou_tianmushan_xueyuan_1h_7_8_1969.json   | scenario_5   | 
| hangzhou_tianmushan_xueyuan_1h_8_9_2159.json   | scenario_6   | 

Detailed information can be found:
[https://shimo.im/docs/dd5BEMNd2LQOqjJG](https://shimo.im/docs/dd5BEMNd2LQOqjJG)


## 5. Competition Rules

### 5.1 Overall Score

For each test scenario i, we have a baseline travel time b_i, then the score of the ith scenario is computed as the **relative improvement over the baseline results**:

![图片](https://uploader.shimo.im/f/sv8DISdWJOIdCe3Z.png!thumbnail)

For n different scenarioes, the overall score is:

![图片](https://uploader.shimo.im/f/yEehUkng6XIpLnaR.png!thumbnail)

### 5.2 Timeline

April 5th, First stage starts 
April 12th, First stage ends, second stage starts
April 20th, Second stage ends
April 27th, Announcement 2050

### 5.3 Submission Instructions

#### 5.3.1 First Stage: Optimizing training traffic 

During the first stage, each team is required to submit a text file describing the signal timing for each test scenario. This file should be formated according to the following instructions.

* This file needs to have same format with 'signal_plan_scenario_x.txt'. , where x=1, 2, 3, ..., 
* The file needs to have a '.txt' extension.
* Each row represents a signal phase at that second.
* There should be T+1 rows in this file. (First row for the header, and the next T rows for the signal phase). T is the length of the experiment in seconds.
* All signal timing files need to be put into 'signal_plan_your_team_id.zip' and submitted together.
[signal_plan.txt](https://uploader.shimo.im/f/me044y6DgIY6tkgg.txt)


#### 5.3.2 Second Stage: Model being tested on testing traffic

During the second stage, each team is required to submit a docker image and a copy of excutable code to run on this docker image. 
The docker image needs to satisfy the following requirements:

* The docker image should be formated as a 'competition_your_team_id.tar' file.
* The size of the docker image should not exceed 10 GB.
* The docker image should be compatible with docker-ce-xxx.

The code should be 
* The code should be compressed in a 'code_your_team_id.zip' file.
* The main entrance to the code should be runexp.py.
* One should be able to run the code by excuting the following bash command.

```bash
docker load -i your_image_name.tar
docker run -it -v /path/to/your/code/:/work --memory 100g --cpus 30 --ulimit nproc=40000 -w /work your_image_name python3 runexp.py
```

* The code should generate a file named 'signal_timing_scenario_x.txt', where x=1, 2, 3, ..., that follows the instructions in the first stage.

