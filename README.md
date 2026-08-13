Piezoelectric-Based Footstep Energy Harvesting

An Arduino-based embedded system that uses piezoelectric sensors to harvest energy from footsteps while monitoring generated voltage and counting footsteps in real time.

Project Overview

The system uses six piezoelectric sensors placed beneath a footstep platform. When pressure is applied by a person stepping on the platform, the piezoelectric elements generate an electrical signal.

An Arduino UNO processes the sensor signals and provides real-time monitoring through an LCD display.

Features

* Six piezoelectric sensor inputs
* Footstep energy harvesting
* Real-time voltage monitoring
* Automatic step counting
* LCD display
* Serial Monitor output
* Arduino-based embedded control

Hardware Components

* Arduino UNO
* 6 × Piezoelectric sensors
* 16×2 I2C LCD
* Breadboard
* Connecting wires
* Battery supply
* Supporting signal-conditioning components

Software and Technologies

* Arduino IDE
* Embedded C/C++
* Arduino programming
* Analog sensor interfacing
* I2C LCD communication

Working Principle

1. A person steps on the platform.
2. The piezoelectric sensors generate electrical signals due to mechanical pressure.
3. The generated signals are conditioned and monitored by the Arduino.
4. The Arduino monitors the sensor voltage.
5. A footstep is detected when the sensor signal crosses the configured threshold.
6. The LCD displays the monitored voltage and accumulated step count.

Applications

* Smart flooring
* Footstep energy harvesting
* Low-power sensing systems
* IoT sensor applications
* Energy-aware embedded systems

Project Status

Prototype completed and demonstrated using Arduino UNO and piezoelectric sensors.

Author

Gurrala Manikanta