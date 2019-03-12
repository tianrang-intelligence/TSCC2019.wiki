Traffic congestion is one of the most severe urban issues nowadays, which has resulted in tremendous economic cost and waste of people's time. Congestion is caused by many factors, such as overloaded number of vehicles and bad design of road structures. Some factors may require more sophisticated policy or long-term planning. But one direct factor that could be potentially improved by today's big data and advanced learning technology is traffic signal control. Therefore, a competition is hosted to encourage people to design novel and effective algorithms to allocate time resource for traffic lights reasonably and to mitigate traffic congestion.

## 1. Problem Definition

As shown in figure below, this competition will take a traffic scenario as input for a traffic simulator. The participants are required to provide the traffic signal plan for that traffic scenario. The final result is the travel time of vehicles based on the traffic signal plans. 

<div align="center"><img width="200" height="200" src="https://uploader.shimo.im/f/ILv7ciL1jaQX33B8.png!thumbnail"/></div>

### 1.1 Input of traffic signal controller 

Traffic signal control takes traffic situation as input. This input comes from the simulator, which requires road network and traffic flow as its input.

Road network describes the geometrical structure of the road network (roads, lanes, intersections). The candidate phases for each intersecction are also included in road roadnetwork file. 

Traffic flow data describes the planned route of a vehicle. For each vehicle, we have a starting time ts, and a traveling route consisting of each road segment that this vehicle will pass through. 

### 1.2 Output

Traffic signal controller generates traffic signal plan and the simulator takes that as input to run the traffic for next second. For one intersection, the output of the signal plan is a number per second. This number indicates which phase this intersection will use for this second. In particular, a mandatory 5-second yellow phase (represented as 0) is applied if and only if when the phase is going to change, e.g., from 1 to 2. 

### 1.3 Evaluation

 The evaluation metric is average travel time. 

For those vehicles which complete the trip from the starting road to the ending road, we define the timestamp it reaches the destination (enter the last road segment) as t_e. Then the travel time is defined as the time difference between its starting time t_s and ending time t_e and it is calculated by:

<div align="center"><img width="150" height="30" src="https://uploader.shimo.im/f/WvuJ2Yv3s7QoKWhZ.png!thumbnail"/></div>

As for the rest of the vehicles which have not reached the destination when the system time is over at timestamp T_max, their travel time is calculated as:

<div align="center"><img width="150" height="30" src="https://uploader.shimo.im/f/sWsGoqQCPoQVvanH.png!thumbnail"/></div>

Then for one test scenario, the metric **Travel Time** is calculated as the average travel time of all vehicles:

<div align="center"><img width="160" height="50" src="https://uploader.shimo.im/f/C6ACttroHmMaYLgb.png!thumbnail"/></div>

where n is the number of vehicles.

Obviously, the objective of this problem is to seek a better signal timing plan to minimize the average travel time T.

## 2. Getting Started

In this section, we describe how to set up the environment with the simulator and how to run the simulator with the given traffic signal plan. 
### 2.1 Sample code download
Download the sample code from [https://github.com/tianrang-intelligence/TSCC2019](https://github.com/tianrang-intelligence/TSCC2019)
### 2.2 Environment setup
Docker is used by default to set up the competition environment. Beginners to dockers may need to refer to the docker tutorial in [https://docker-curriculum.com/](https://docker-curriculum.com/). 
#### 2.2.1 Set up a docker environment
There are two ways to set up the docker environment.

**Option 1. Use the default docker image.** One basic image has been built in advance, which sets up the environment for CityFlow, Tensorflow and Keras.

You can pull this image from DockerHub to your computer by the following command:

```bash
docker pull tscc2050/competition:latest
docker tag tscc2050/competition competition
```

Or, you can download the image from Google Drive （[https://drive.google.com/file/d/1A9Q4Mj2GS6vhizKWHS0DKZkiXeBnn5_9/view?usp=sharing](https://drive.google.com/file/d/1A9Q4Mj2GS6vhizKWHS0DKZkiXeBnn5_9/view?usp=sharing）)) or
Baidu Yun（[https://pan.baidu.com/s/1DZkO_rtsWm0hvs4y8y55qw](https://pan.baidu.com/s/1DZkO_rtsWm0hvs4y8y55qw）)) and load this image by:

```bash
docker load --input competition:latest.tar
```

**Option 2. Build your own docker image using dockerfile.** The original dockerfile is provided and the images can be built from scratch. The guide to build such an image is as follows. You need to run the following command in ./Docker/ . The dockerfile is placed in the folder of ./Docker/

```bash
docker build -t competition -f competition.dockerfile --rm context/
```

#### 2.2.2 Check the environment

```bash
docker run -it --rm -v local_absolute_path:/competition -w /competition competition:latest /bin/bash
```

The command above will build a docker container, where the **local absolute directory** of your project is mounted to a contrainner. If you want to run the code, please remember to start a container and run the code inside the container.

When the image is successfully built in the system, you can check whether the environment is set up correctly by the following commands:

```bash
python3 -c "import engine" # success if no error
```

### 2.3 Run simulator with the default signal plan
You can first run the simulator using the default signal plan which is defined in the road network file. The command is:

```bash
python3 run_default_plan.py --scenario "hangzhou_bc_tyc_1h_7_8_1848"
```

In run_default_plan.py, the main code segment is shown below, where the simulator (Engine) takes road netwrok and traffic data as input and operates the default signal plan.

```python
args = parse_arguments()
num_step = args.num_step
eng = engine.Engine(sim_setting_default["interval"],
                    sim_setting_default["threadNum"],
                    sim_setting_default["saveReplay"],
                    sim_setting_default["rlTrafficLight"],
                    sim_setting_default["changeLane"])
roadnetFile = "data/{}/roadnet.json".format(args.scenario)
flowFile = "data/{}/flow.json".format(args.scenario)
eng.load_roadnet(roadnetFile)
eng.load_flow(flowFile)

for step in range(num_step):
    eng.next_step()
    eng.get_...()
    ...
```

### 2.4 Run the simulator by reading a signal plan from file
You can run the simulator by reading a traffic signal plan from the file. The command is:

```bash
python3 run_signal_plan.py --scenario "hangzhou_bc_tyc_1h_7_8_1848"
```

"hangzhou_bc_tyc_1h_7_8_1848" is a folder name, which includes three files: road network file, traffic flow file, and a traffic signal plan.

In the signal plan file, the first row is a header indicating the intersection name, seperated by '\t'. Following that, each line is one second, and each column is the selected phase for that corresponding intersection. A special phase number 0 indicating yellow light when switching from one phase to another. a mandatory 5-second yellow phase (represented ass 0) is applied if and only if when the phase is going to change. A sample signal plan can is as follows:

```
intersection_1_1  intersection_1_2
1  2
1  2
0  2
0  0
0  0
0  0
0  0
2  0
...
```

The follwing code segment in 'run_signal_plan.py' illustrates how to run a pre-defined signal plan from file. The 'rlTrafficLight' must be set "True" to ignore the default signal plan.  

```python
eng = engine.Engine(sim_setting_control["interval"],
                    sim_setting_control["threadNum"],
                    sim_setting_control["saveReplay"],
                    sim_setting_control["rlTrafficLight"],
                    sim_setting_control["changeLane"])
roadnetFile = "data/{}/roadnet.json".format(args.scenario)
flowFile = "data/{}/flow.json".format(args.scenario)
planFile = "data/{}/signal_plan_{}.txt".format(args.scenario, args.scenario)
eng = engine.Engine(sim_setting_control["interval"],
                    sim_setting_control["threadNum"],
                    sim_setting_control["saveReplay"],
                    sim_setting_control["rlTrafficLight"],
                    sim_setting_control["changeLane"])
roadnetFile = "data/{}/roadnet.json".format(args.scenario)
flowFile = "data/{}/flow.json".format(args.scenario)
planFile = "data/{}/signal_plan.txt".format(args.scenario)
eng.load_roadnet(roadnetFile)
eng.load_flow(flowFile)
plan = pd.read_csv(planFile, sep="\t", header=0, dtype=int)
intersection_id = plan.columns[0]
for step in range(num_step):
    phase = plan.loc[step]
    eng.set_tl_phase(intersection_id, phase) 
    eng.next_step()
    eng.get_...()
    ...
```

### 2.5  Evaluation

You can run the following command with a specific scenario to get the evaluation result. The 'num_step', 3600 by default, determines the evaluation time and need be identical to the running time of the signal plan.

```bash
python3 evaluate.py --scenario "hangzhou_bc_tyc_1h_7_8_1848" --num_step 3600
```

evaluate.py takes the signal plan as the input and outputs a score for the proposed method. 

```python
def main():
    args = parse_arguments()
    sim_setting = sim_setting_control
    sim_setting["num_step"] = args.num_step
    evaluate_one_traffic(sim_setting, args.scenario)
```

## 3. Traffic Signal Controller Sample Code

Here we provide a sample code to illustrate how to generate a traffic signal plan through interacting with the simulator. 
The sample code is here: [https://github.com/zxsRambo/competition](https://github.com/zxsRambo/competition)
In the sample code, we implement two baseline methods: Self-organizing traffic light (SOTL) and reinforcement learning. 

You can run SOTL using the following command:

```bash
python3 run_sotl.py --scenario "hangzhou_bc_tyc_1h_7_8_1848"
```

You can run a basic reinforcement learning code using the following command:

```bash
python3 run_rl.py --scenario "hangzhou_bc_tyc_1h_7_8_1848"
```

### 3.1 Preliminary

![图片](https://uploader.shimo.im/f/Bfbuv2Q7rcQgvit0.png!thumbnail)

Figure 1 Description of the intersection

- **Road**: For an intersection, there are two kinds of roads: start road and end road. Start road is where a car enters an intersection; end road is where a car leaves an intersection. Figure 1 shows a typical intersection with four start roads and four end roads.
- **Lane**: Each road can be divided into one or multiple lanes, indexed by 0, 1, ... from the inner lane to the outter lane. Lane_id = road_id_{i}, where i is the lane index.
- **Roadlink (road id - road id)**: A roadlink is defined as the traffic moving from one start road towards another end road. Roadlinks are contained in the list of intersection["roadLinks"]. Each roadlink is stored in a dictionary like:

```python
road_link = {"type":..., "startRoad":..., "endRoad":...,
             "direction":..., "laneLinks":...}
```

* **Lanelink**: A roadlink consists of several lanelinks. The dictionary of lanelink is like:

```python
lane_link = {"startLaneIndex":..., "endLaneIndex":..., "points":...}
```

The part of points are the geometric points to define the lane physical positions. "startLaneIndex" means the lane index of the start road while "endLaneIndex" is the lane index of the end road.
* **Signal phase**: A specific combination of roadlinks can form a signal phase.

### 3.2 Read traffic environment from simulator 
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

As mentioned above, for a control algorithm, the mapping from lanes to a phase is crucial. We obtain the mapping by the function ***parse_roadnet(roadnetfile)*** in the [utility.py](https://github.com/zxsRambo/competition/blob/master/utility.py).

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

The information of phases is stored in the list of intersection["trafficLight"]["lightphases"] which is listed below. The index of the list represents a phase. Note that the phase #0 is ignored since it serves as the yellow signal and it is not controlled by the algorithm. 

```
"lightphases": [
  {"time": 5, "availableRoadLinks": []},
  {"time": 30, "availableRoadLinks": [0, 4]},
  {"time": 30, "availableRoadLinks": [2, 7]},
  {"time": 30, "availableRoadLinks": [1, 5]},
  {"time": 30, "availableRoadLinks": [3, 6]},
  {"time": 30, "availableRoadLinks": [0, 1]},
  {"time": 30, "availableRoadLinks": [4, 5]},
  {"time": 30, "availableRoadLinks": [2, 3]},
  {"time": 30, "availableRoadLinks": [6, 7]},
  ]
```

Each phase contains a certain number of roadlinks so given available roadlinks, lanes of the phase can be known through roadLink_lane_pair.

#### 3.3.1 SOTL method

As for the SOTL(run_sotl.py), it is a simple adaptive method for traffic signal control.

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

There are some pre-defined parameters, *minimum green time* phi, *minimum waiting vehicles* *on the lanes with a green signal*, and *the threshold of waiting vehicles on the lanes with a red signal*. When the following three conditions are satisfied, the phase will be set to the next one.
(1) the time of current phase exceeds the minimum green time \phi;
(2) the number of "green vehicles" is less than the min waiting vehicles on green lanes;
(3) the number of "red vehicles" surpasses the threshod of waiting vehicles on red lanes;

#### 3.3.2 Reinforcement learning method

Apart from SOTL, a simple deep q-learning algorithm ([run_rl.py](https://github.com/zxsRambo/competition/blob/master/run_rl.py)) is also provided to calculate traffic signal plan. In this sample code, there are following definitions.

- state: number of vehicles on the starting lane, current phase 
- reward:  the total number of waiting vehicles on the starting lane
- action: set the signal to some phase every 10 seconds
- model: DQN with 2 hidden layers

The following code segement illustrates these four definitions in the sample code.

```python
# state definition in run_rl.py
state = env.get_state()
state = np.array(list(state['start_lane_vehicle_count'].values()) + [state['current_phase']]) # a sample state definition
state = np.reshape(state, [1, state_size])

# action definition in run_rl.py
action = phase_list[agent.choose_action(state)]

# reward defined in CityFlow_env.py
reward = env.get_reward() 
'''
def get_reward():
   lane_waiting_vehicle_count = self.eng.get_lane_waiting_vehicle_count()
  reward = -1 * sum(list(lane_waiting_vehicle_count.values())) 
  return reward
'''

# model network defined in dqn_agent.py
model = Sequential()
model.add(Dense(40, input_dim=self.state_size, activation='relu'))
model.add(Dense(40, activation='relu'))
model.add(Dense(self.action_size, activation='linear'))
```

Please note that this reinforcement learning algorithm is just for your reference and you may need to redesign more suitable rl algorithm, including network structure, state definition, reward function and so on.

### 3.4 Feed one traffic signal to simulator

In particular, we recommend that you implement your control method in an agent class as we write in sotl_agent.py and dqn_agent.py. A function of choose_action returns an action indicating the phase to be set in the simulator.

In cityflow_env.py, the step function in the cityflow_env class controls the simulator to carry out an action. And then the phase is set through the function ***self.eng.set_tl_phase(******self.intersection_id******, self.current_phase)***. Two paramters of set_tl_phase are the intersection_id and phase_id.

```python
def step(self, next_phase):
    if self.current_phase == next_phase:
        self.current_phase_time += 1
    else:
        self.current_phase = next_phase
        self.current_phase_time = 1

    self.eng.set_tl_phase(self.intersection_id, self.current_phase)
    self.eng.next_step()
    self.phase_log.append(self.current_phase)
```

### 3.5 Record your traffic signal plan

Everytime when you finish controlling, the traffic signal plan can be recorded by runing 'env.log()', like in the 'run_sotl.py' and 'run_rl.py'. 

```python
# defined in CityFlow_env.py
env.log()
'''
def log(self):
    df = pd.DataFrame({self.intersection_id: self.phase_log[:self.num_step]})
    if not os.path.exists(self.config['data']):
        os.makedirs(self.config['data'])
    df.to_csv(os.path.join(self.config['data'], 'signal_plan.txt'), index=None
'''
```

## 4. Data

Game Data

| hangzhou_bc_tyc_1h_8_9_2231 |
| :-------------------------: |
|  hangzhou_kn_hz_1h_7_8_827  |
|   hangzhou_bc_tyc_1h_2021   |
| hangzhou_bc_tyc_1h_7_8_1848 |
| hangzhou_sb_sx_1h_7_8_1671  |

Detailed information can be found:
[https://shimo.im/docs/dd5BEMNd2LQOqjJG](https://shimo.im/docs/dd5BEMNd2LQOqjJG)


## 5. Competition Rules

### 5.1 Overall Score

For each test scenario i, we have a baseline travel time b_i, then the score of the ith scenario is computed as the **relative improvement over the baseline results**:
![图片](https://uploader.shimo.im/f/W3EE3j5KBDULyr2u.png!thumbnail)

The baseline result is based on the result from SOTL algorithm, which is provided in the sample code. 

For n different scenarioes, the overall score is:
![图片](https://uploader.shimo.im/f/yEehUkng6XIpLnaR.png!thumbnail)

### 5.2 Timeline

March 15th, First stage starts 
March 25th, First stage ends, second stage starts
April 15th, Second stage ends
April 27th, Announcement 2050

### 5.3 Submission Instructions

#### 5.3.1 First Stage: submitting signal plan files 

- This file needs to have same format with 'signal_plan.txt'. 
- The file needs to have a '.txt' extension.
- Each row represents a signal phase at that second.
- A mandatory 5-second yellow phase (represented as 0) is applied if and only if when the phase is going to change.
- There should be T+1 rows in this file. (First row for the header, and the next T rows for the signal phase). T is the length of the experiment in seconds.
- All signal timing files need to be put into 'signal_plan_your_team_id.zip' and submitted together.
  [signal_plan.txt](https://uploader.shimo.im/f/BdtT2wcYyFYYKbcO.txt)


#### 5.3.2 Second Stage: submitting the trained model

During the second stage, each team is required to submit a docker image and a copy of excutable code to run on this docker image. 
The docker image needs to satisfy the following requirements:

- The docker image should be formated as a 'competition_your_team_id.tar' file.
- The size of the docker image should not exceed 10 GB.
- The docker image should be compatible with docker-ce-xxx.

The code should be 

- The code should be compressed in a 'code_your_team_id.zip' file.
- The main entrance to the code should be runexp.py.
- One should be able to run the code by excuting the following bash command.

```bash
docker load -i your_image_name.tar
docker run -it -v /path/to/your/code/:/work --memory 100g --cpus 30 --ulimit nproc=40000 -w /work your_image_name python3 runexp.py
```

* The code should generate a file named 'signal_timing_scenario_x.txt', where x=1, 2, 3, ..., that follows the instructions in the first stage.

