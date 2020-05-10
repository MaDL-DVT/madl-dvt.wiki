On this page we provide information related to the experiments described in Effective System Level Liveness Verification (FMCAD20 submission).

## To reproduce the experiments with idle and block equations for xMAS FSMs

If you already installed MaDL-DVT, skip 1-3.

MaDL-DVT installation.
1. Clone the repo.
2. Install the latest stack by executing either "curl -sSL https://get.haskellstack.org/ | sh" or "wget -qO- https://get.haskellstack.org/ | sh"
3. Execute "stack build" from the project folder.

Experiments, reported in our FMCAD20 submission can be reproduced as follows.

4. Make sure that the folder with dlockdetect is in the system path.
5. Execute "python3 fmcad_experiments.py [output_file]". You can find fmcad_experiments.py and the corresponding experimental xMAS models in madl-dvt/examples/.

## Description of the models used in the paper.

### Go/no go models.
The "go/no go" models are built as follows. The basic building block is the FSM:
![Go/no go FSM](https://github.com/MaDL-DVT/madl-dvt/blob/master/docs/images/gng.png)

The FSM has two inputs and two outputs. The FSM reads from the first input, writing the signal which is read to the second output. Then it reads from the second input, and depending on the data, which was read from both inputs, it either writes *ok*, or *nok* to the first output. By combining two such FSMs we obtain a "go/no go" building block:

![Go/no go block](https://github.com/MaDL-DVT/madl-dvt/blob/master/docs/images/block.png)

Models of **n** levels of go/no go blocks (each block consists of two FSMs) are constructed by composing 2<sup>n-1</sup> go/no go blocks as a balanced binary tree. The output channels of two adjacent blocks on one level are used as input channels of a block on the next level in the tree.

Go/no go models with deadlocks are obtained by modifying one FSM in a go/no go block whose inputs are not connected to another block as follows.
We add a new state with a self-loop reading *ok* from the first input channel, *i*. We add a transition that reads *nok* from *i* from the initial state of the FSM to this new state.
The new state is reachable, channel *i* is blocked for *nok*, and all output channels are idle.

### Power domain models.

Systems on chip require power efficiency. This is achieved by a power control architecture that turns power domains on and off depending on the needs of an application. For our experiments, we model a dynamic power management policy, which is an abstraction of the ones used in industrial practice. 

A power domain controller powers on the domain when a device belonging to the domain shows activity. When there is no activity within the power domain, and all device controllers indicate that their respective devices are turned off, the power domain controller cuts power.

Within every power domain, there is a number of device-controller pairs.  Devices are modelled using two FSMs:  the activity generation FSM:

![Activity generator](https://github.com/MaDL-DVT/madl-dvt/blob/master/docs/images/activity.png)

and the device FSM:

![Device](https://github.com/MaDL-DVT/madl-dvt/blob/master/docs/images/device.png)

We also connect a source to the input of every activity generator.  The device FSM reacts to turn on and turn off requests.  Note that a turn off request can be denied.  Device controllers are modelled by the following FSM:

![Device controller](https://github.com/MaDL-DVT/madl-dvt/blob/master/docs/images/controller.png)

A device controller responds to activity, by requesting to turn on the corresponding device.  Upon turning on the device, the controller sends a turned on signal to the power domain controller.  In the absence of activity, the controller sends a turn off request to the device, and in case the request is not denied, the controller sends a turned off signal further to the domain power controller.  Activity and powered on signals are combined using the the following FSM:

![Signal combo](https://github.com/MaDL-DVT/madl-dvt/blob/master/docs/images/combo.png)

An example of a power domain with two device-controller pairs is depicted below:

![Power domain](https://github.com/MaDL-DVT/madl-dvt/blob/master/docs/images/domain.png)

We scale the power domain models by adding more power domains. Note, that in our experimental set, every power domain consists of five device-controller pairs.

Power domain models with a deadlock are created by changing one of the device controller FSMs such that in its **off** state it expects to read *act(0)*, and in its **on** state, it expects to read *act(1)*, which leads to synchronisation issues and deadlocks.