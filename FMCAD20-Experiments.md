On this page we provide information related to the experiments described in Effective System Level Liveness Verification (FMCAD20 submission).

## To reproduce the experiments with idle and block equations for xMAS FSMs

1. Make sure that the folder with dlockdetect is in the system path.
2. Execute "python3 fmcad_experiments.py [output_file]". You can find fmcad_experiments.py and the corresponding experimental xMAS models in madl-dvt/examples/.

## Description of the models used in the paper.

### Go/no go models.
The ``go/no go'' models are built as follows. The basic building block is the FSM, depicted below:
![Go/no go FSM](https://github.com/MaDL-DVT/madl-dvt/blob/master/docs/images/gng.png)

Go/no go block.

![Go/no go block](https://github.com/MaDL-DVT/madl-dvt/blob/master/docs/images/block.png)

### Power domain models.