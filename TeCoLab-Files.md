# Introduction to file types

TeCoLab works with three distinct types of files, each serving a specific role in system functionality and data analysis. Understanding how these files interact (and how they connect to the hardware) is key to successfully designing and analyzing experiments.

The relationships among these files, along with their integration with the hardware, are illustrated in the [TeCoLab Block Diagram](https://github.com/ytcsc/TeCoLab/blob/main/Manual/Figures/TeCoLabBlockDiagram.pdf).

The three types of files in TeCoLab are:

1. **Experiment File** (_.csv_): Located in **TeCoLab/Software/Experiments**. This file, provided by the user, defines the experiment setup, which includes details such as temperature setpoints, disturbances, and other parameters necessary for the description of the experiment. In the block diagram, the experiment file is responsible for providing the information in pink.

2. **Controller File** (_.py_): Located in **TeCoLab/Software/Controllers**. This file, provided by the user, encapsulates the control algorithm for the experiment. Its purpose is to compute the control action for the two heaters and the fan based on the setpoints provided by the experiment file and the temperatures measurements from the board sensors. In the block diagram the controller file is represented by the **Controller** block. Observe that TeCoLab provides auxiliary scripts to help on the creation of various classical control algorithms, which are described in the page Control Tools.

3. **Log File** (_.csv_): located in **TeCoLab/Software/Logs**. This file, created by the TeCoLab, contains detailed information about the experiment's execution, including timestamps, temperatures, and control actions. It is named with the date and time of the experiment.

Understanding the roles and formats of these files is essential for effectively using TeCoLab. Consult the respective sections for each file type to ensure proper file creation and utilization.

# The Experiment File

The Experiment File must be saved in **TeCoLab/Software/Experiments**. It is a CSV (Comma-Separated Values) which contains a detailed description of your experiment. The time indicated at the last row indicates the experiment's end in milliseconds (ms). For example, in the tutorial, the final value is 900000, equivalent to 15 minutes (900000 ms).

The columns of the Experiment File are explained as follows, with bold variables accessible to your control algorithm:

* TIME: The time when this experiment row is applied (in ms);
* **SP1\_ABS**: Absolute setpoint of Heater 1 (in °C);
* **SP2\_ABS**: Absolute setpoint of Heater 2 (in °C);
* **SP1\_REL**: Relative setpoint of Heater 1 (in °C);
* **SP2\_REL**: Relative setpoint of Heater 2 (in °C);
* H1\_MUL\_NOISE: Multiplicative noise for the control action of Heater 1 (dimensionless). The control action computed by the control algorithm is multiplied by this value. Default value is 1;
* H2\_MUL\_NOISE: Multiplicative noise for the control action of Heater 2 (dimensionless). The control action computed by the control algorithm is multiplied by this value. Default value is 1;
* F\_MUL\_NOISE: Multiplicative noise for the control action of the Fan (dimensionless). The control action computed by the control algorithm is multiplied by this value. Default value is 1;
* H1\_ADD\_NOISE: Additive noise for the control action of Heater 1 (in % of maximum power). This value is added to the control action computed by the control algorithm. Default value is 0;
* H2\_ADD\_NOISE: Additive noise for the control action of Heater 2 (in % of maximum power). This value is added to the control action computed by the control algorithm. Default value is 0;
* F\_ADD\_NOISE: Additive noise for the control action of the Fan (in % of maximum power). This value is added to the control action computed by the control algorithm. Default value is 0;
* H1\_NEG\_SAT: Negative saturation for the control action of Heater 1 (in % of maximum power). This represents the minimum possible value for the control action. Default value is 0;
* H2\_NEG\_SAT: Negative saturation for the control action of Heater 2 (in % of maximum power). This represents the minimum possible value for the control action. Default value is 0;
* F\_NEG\_SAT: Negative saturation for the control action of the Fan (in % of maximum power). This represents the minimum possible value for the control action. Default value is 0;
* H1\_POS\_SAT: Positive saturation for the control action of Heater 1 (in % of maximum power). This represents the maximum possible value for the control action. Default value is 100;
* H2\_POS\_SAT: Positive saturation for the control action of Heater 2 (in % of maximum power). This represents the maximum possible value for the control action. Default value is 100;
* F\_POS\_SAT: Positive saturation for the control action of the Fan (in % of maximum power). This represents the maximum possible value for the control action. Default value is 100;
* H1\_RATE\_SAT: Maximum allowable rate of change for the control action of Heater 1 (in % of maximum power per second). This represents the maximum possible rate of change for the control action. Default value is 1000;
* H2\_RATE\_SAT: Maximum allowable rate of change for the control action of Heater 2 (in % of maximum power per second). This represents the maximum possible rate of change for the control action. Default value is 1000;
* F\_RATE\_SAT: Maximum allowable rate of change for the control action of the Fan (in % of maximum power per second). This represents the maximum possible rate of change for the control action. Default value is 1000.

Note that there is no essential distinction among the parameters SP1\_ABS, SP2\_ABS, SP1\_REL and SP2\_REL. Your control algorithm can utilize the values specified in the experiment file for these fields according to your specific requirements.

# The Controller File

The controller file in TeCoLab is a Python (_.py_) script in **TeCoLab/Software/Controllers**. Its primary purpose is to implement the control algorithm for your experiment. The controller file interacts with the TeCoLab board to adjust the actuators (heaters and fan) based on the system's feedback.

Here are the steps to set up your controller file from scratch (that is, without using the control scripts provided by TeCoLab):

1. Import the TeCoLab Default Controller Module:

Begin your Python controller script by importing the default controller class from TeCoLab.
```
from Modules.tecolab_controller import Controller
```

2. Create a Class **Controller** that Inherits from **Controller**:

Define a class named **Controller** in your Python script, inheriting from the default **Controller** class. This new class will be the blueprint for your custom control algorithm.

```
class Controller(Controller):
	def __init__(self):
		super().__init__()
		# Create here your controller class attributes.
```
Your **Controller** class inherits access to the following attributes:

* **setpoint\_abs\_1**: absolute setpoint temperature (in °C) for heater 1, obtained from the experiment file;
* **setpoint\_abs\_2**: absolute setpoint temperature (in °C) for heater 2, obtained from the experiment file;
* **setpoint\_rel\_1**: relative setpoint temperature (in °C) for heater 1, obtained from the experiment file;
* **setpoint\_rel\_2**: relative setpoint temperature (in °C) for heater 2, obtained from the experiment file;
* **temperature\_heater\_1**: measured temperature (in °C) for heater 1, obtained from the board sensors;
* **temperature\_heater\_2**: measured temperature (in °C) for heater 2, obtained from the board  sensors;
* **temperature\_ambient**: measured ambient temperature (in °C), obtained from the board sensors;
* **actuator\_heater\_1**: control action for heater 1 (in \% of maximum power), which will be applied to the board;
* **actuator\_heater\_2**: control action for heater 2 (in \% of maximum power), which will be applied to the board;
* **actuator\_fan**: control action for the fan (in \% of maximum power), which will be applied to the board;

If your control class uses a setpoint attribute whose value is not specified in the experiment file, an error will occur. For instance, if you utilize the attribute **self.setpoint\_abs\_2** in your control algorithm without specifying values in the column **SP2\_ABS** of the experiment file, an error will be triggered.

3. Implement the **control\_setup()** Method:

The **control\_setup()** method is executed once by TeCoLab at the start of your experiment. It's where you configure your controller, creating and setting up any specific attributes needed for your control algorithm. 

* **Parameters**: None;

* **Returns**: None.

* **Example**:
```
def control_setup(self):
    # Your configuration code here
```

4. Implement the **control\_action()** Method:

The **control\_action()** method contains the computation of your control action. It must assign the calculated control actions to the following standard attributes from TeCoLab base controller class:

* **self.actuator\_heater\_1**
* **self.actuator\_heater\_2**
* **self.actuator\_fan**

If your control algorithm does not use some actuator (for example, the fan), no value need to be assigned for that attribute;

* **Parameters**: None;

* **Returns**: None.

* **Example**:
```
def control_action(self):
    # Your control action computation code here
```

5. Implement the **control\_signal()** Method:

The **control\_signal()** method returns a boolean value. True means that a new control action must be computed, that is, the method **control\_action()** will be called in the current moment of the TeCoLab experiment. False means that a new control action will not be computed at this moment and, therefore, the last computed control action will be applied;

* **Parameters**: None;

* **Returns**: Boolean;

* **Example**:
```
def control_signal(self):
    # Your control signal decision code here
    return True  # or False based on your logic
```

**Note: You don't have to build a controller file from scratch every time**. TeCoLab provides tools that you can use.

# The Log File

The log file is a CSV (comma-separated values) file stored in the **TeCoLab/Software/Logs** folder. Its purpose is to register the results of your experiment. Each iteration of your experiment generates a new row in this file, with a default time interval of 200 milliseconds. The columns in the log file mirror those in the experiment file, with the following additional columns:

* H1\_TEMP: Current temperature of Heater 1 (in °C).
* H2\_TEMP: Current temperature of Heater 2 (in °C).
* AMB\_TEMP: Current ambient temperature (in °C).
* H1\_C\_PWM: Computed value of the control action for Heater 1 (in \% of maximum power).
* H2\_C\_PWM: Computed value of the control action for Heater 2 (in \% of maximum power).
* F\_C\_PWM: Computed value of the control action for the fan (in \% of maximum power).
* H1\_D\_PWM: Disturbed value of the control action for Heater 1, accounting for multiplicative noise, additive noise, negative and positive saturation, and rate of change limitation (in \% of maximum power).
* H2\_D\_PWM: Disturbed value of the control action for Heater 2, accounting for multiplicative noise, additive noise, negative and positive saturation, and rate of change limitation (in \% of maximum power).
* F\_D\_PWM: Disturbed value of the control action for the fan, accounting for multiplicative noise, additive noise, negative and positive saturation, and rate of change limitation (in \% of maximum power).
* CTRL\_ACTION: A flag where the value 1 indicates whether a new control action was computed at that instant. If the value is 0, a new control action was not computed and the last computed control action was applied. This is equivalent to the return value of the **control\_signal()** method.
* CTRL\_TIME: The time (in ms) taken to compute your control algorithm. This value can be useful for comparing the performance of different control algorithms.