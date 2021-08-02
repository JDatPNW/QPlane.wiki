# Welcome to the QPlane wiki!

## This page should help you set up and run QPlane

### Required Software and tested software versions
Software | Version | Required
------------ | ------------- | -------------
**JSBSim** | 1.1.5 (GitHub build 277) | default Simulator
**Flightgear** | 2020.3.6 | optional – used for JSBSim rendering
**XPlane11**| 11.50r3 (build 115033 64-bit, OpenGL) | optional – used for testing
**XPlaneConnect** | 1.3-rc.2 | optional - used for XPlane
**Python** | 3.8.2 | Yes
**numpy** | 1.19.4 | Yes
**Matplotlib** | 3.3.2 | Yes
**tensorflow** | 2.3.0 | Yes
**Anaconda** | 4.9.2 | No
**Windows** | 1909 | Code also runs on Linux

Other versions might also work, these are the ones QPlane is tested with.

### Installing QPlane

Once all the software packages are installed, clone the github repository into the desired directory on your computer.
`git clone https://github.com/JDatPNW/QPlane`

#### JSBSim
After successfully cloning the repo, navigate into the JSBSim folder to clone the JSBSim repo (in case JSBSim is your simulator of choice)

`cd src/environments/jsbsim`

`git clone https://github.com/JSBSim-Team/jsbsim`

JSBSim also needs to be installed, instructions are found [here](https://github.com/JSBSim-Team/jsbsim)

#### FlightGear
If you want rendering to be available to the JSBSim simulator, then please follow the installation instructions for FlightGear [here](https://www.flightgear.org/)

Open FlightGear and Navigate to the Settings page. Before starting FligthGear please enter: 

`--fdm=null --native-fdm=socket,in,60,localhost,5550,udp --aircraft=c172r --airport=RKJJ`   

In the “Additional Settings” textbox at the bottom of the Settings page.

#### XPlane

To install XPlane support you need to purchase download the XPlane simulator. More information can be found [here](https://www.x-plane.com/desktop/buy-it/).

#### XPlaneConnect

Once the game is installed you will need to follow the instructions in the NASA XPC repository to install XPC. Instructions can be found [here](https://github.com/nasa/XPlaneConnect).

**When using XPlane, the game has to running at all times!**

#### DeepRL:
If you want to use the deep RL algorithms, then please install **tensorflow** following the instructions [here](https://www.tensorflow.org/)

### Testing

After all the software is installed you can proceed to test if QPlane works. 

For that go into the repos root folder and run the main file:

`python QPlane.py`

### Modifying QPlane
#### Switching Modules:
If you want to run QPlane with different modules than the default modules, then the include paths need to be adjusted to work with the desired module. All the built in modules that come with QPlane have their paths mentioned in the comments next to the includes.

Examples of that could look like this:

Before:
```python
from src.algorithms.QDoubleDeepLearn import QLearn
from src.environments.jsbsim.JSBSimEnv import Env
from src.scenarios.deltaAttitudeControlScene import Scene
```

After:
```python
from src.algorithms. QLearn import QLearn  
from src.environments. xplane.XPlaneEnv import Env  
from src.scenarios. sparseAttitudeControlScene import Scene
```

Now you can see that wee are using regular QLearn instead of the Double Deep QLearning module, sparse rewards instead of the delta module and we are now also using the XPlane Simulator in place of the JSBSim environment.

#### Changing Parameters

