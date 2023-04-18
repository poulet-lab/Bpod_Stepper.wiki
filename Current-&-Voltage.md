## Rated Current

A stepper motor's _rated current_ is the maximum current that the motor is designed to handle safely. This parameter is typically provided in the motor's datasheet by the manufacturer, and is crucial for ensuring safe operation and achieving maximum torque. If you want to operate the motor at lower temperatures, consume less power, or avoid the general risks associated with running a system at its limit, you can run the motor at smaller currents. This will still allow the motor to operate, but with reduced torque and speed. Do not, however, _exceed_ the rated current as it can cause the motor to overheat and potentially suffer damage. The motor could even cause burns or cause plastic parts in its vicinity to melt. While it's normal for a motor to feel warm during operation, it should not become so hot that it's uncomfortable or even painful to touch. Thus, when configuring the motor, always start at the lower end of the current scale and err on the safe side!


## RMS Current

The _root mean square current_ or _RMS current_ of a stepper motor is a measure of the average current that the motor draws during operation. It takes into account the fact that the current drawn by the motor varies as it steps - with a microstepping driver as used in the _Bpod Stepper Module_ the current fluctuations resemble a sine wave. The motors maximum RMS current can be calculated [by dividing the rated current by the square-root of two](https://en.wikipedia.org/wiki/Root_mean_square#In_common_waveforms) (i.e., approximately 70% of the rated current).


## Voltage

Stepper motors are driven by current rather than voltage. They can thus be used across a wide range of voltages. A driver should supply at least as much voltage as needed to achieve the required RMS current. If you have the option to select the driver supply voltage, keep in mind that a higher voltage results in greater torque at higher velocities. The motor's torque diagrams are typically based on a specific supply voltage, but you can adjust the velocity axis in proportion to the supply voltage to adapt the curve. For example, if the curve is based on a 48V supply voltage and you plan to operate at 24V, you can halve all values on the x-axis to estimate the motor's performance.


## Warning / Disclaimer

It's important to note that these guidelines should be used with caution. The actual safe current for a stepper motor may depend on a variety of factors, such as the ambient temperature, cooling conditions, and the duty cycle of the motor. It's always a good idea to consult the manufacturer's recommendations or seek expert advice if you're unsure about the safe operating conditions for your motor. 

The copyright holder and any party modifying or conveying the _Bpod Stepper Module_ will not be liable for any damages arising from its use or inability of use, even if advised of the possibility of such damages, unless required by law or agreed to in writing. Please refer to section 16 of the [GPLv3](https://www.gnu.org/licenses/gpl-3.0.txt) for details.