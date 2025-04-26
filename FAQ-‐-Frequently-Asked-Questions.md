# Why is the green LED blinking?

The green LED blinks to indicate that the TeCoLab is awaiting the execution of a new experiment.

# Why is the green LED on?

The green LED on indicates that the TeCoLab is currently executing an experiment.

# Why is the red LED blinking?

The red LED blinks to indicate that the TeCoLab's heater elements are warm within a safe temperature range. **Do not touch the heater elements when the red LED is blinking.**

# Why is the red LED on?

The red LED on indicates that the TeCoLab's heater elements are dangerously hot. In such a situation, TeCoLab will halt the current experiment and activate the fan to cool down the heater elements. **Do not touch the heater elements when the red LED is on.**

# Why the fan turned on without a command?

If the heater elements are dangerously hot, TeCoLab will halt the current experiment and activate the fan to cool down the heater elements.

# Why the heaters are not heating?

Check if you executed an experiment without connecting the 12 V DC power supply. In such case, the experiment will run normally, but without the power supply, the heaters and the fan will not activate.

# Why the time in log files are not equally spaced?

Ideally, the time values in the log file should be evenly spaced, with a default spacing of 200 ms. However, some variation (around 10 ms) is not uncommon. If the variation is excessive, potential causes include:
* Your computer is overloaded: Try closing other applications or restarting your computer before running a TeCoLab experiment.
* Your control algorithm takes too long: Check the control algorithm computation time in the log file. If the time is excessive, consider optimizing your algorithm or adjusting the experiment period. Note: changing the experiment period may also impact your algorithm's execution period.

# Why a log file was not saved for my experiment?

An experiment must run for more than 5 seconds to save a log file.

# Why don't all the temperatures match at the beginning of the experiment?

A slight temperature difference (around 1 °C) between the initial heater temperatures and the ambient temperature is common due to sensor variations. If the difference is greater, ensure you are not running consecutive experiments. After one experiment, wait for sufficient time for the heater elements to cool down before starting another one.

# Why the temperature experienced a non-specified disturbance?

Note that TeCoLab is a physical system, which means that external disturbances, not specified in the experiment file, might affect its sensors. For example, if a gust of wind blows on TeCoLab's temperature sensors, it can introduce unexpected disturbances. To prevent such scenarios, it is recommended to run TeCoLab experiments in an environment where the system will not be subject to external disturbances.
