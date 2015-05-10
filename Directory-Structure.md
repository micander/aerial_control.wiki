docs
* xbee.txt - Xbee protocol documentation

include
* protocol - submodule to aerial_protocol repository, wireless comms protocol
* Eigen - copy of the Eigen algebra library (http://eigen.tuxfamily.org/)

src
* communication - Basic network connection, wrap ChibiOS SequentialStream interfaces
* controller - Motor controllers (PID, position, velocity, etc.)
* drivers - Wrappers of ChibiOS I/O interface drivers and additional drivers for external chips
* estimator - Algorithms for estimation of robot location and orientation based on sensors
* filesystem - Wrappers of ChibiOS SD card and filesystem interfaces, plus data logging code
* input - Interfaces for grabbing robot orientation data from PWM or other interfaces
* motor - Low-level control and abstraction of individual motor models
* sensor - Medium-level interfaces for various types of sensors (accelerometer, GPS, etc.)
* system - High level control and state machines for generic robots of various types (rocket, multirotor, etc.)
* util - Small macros and functions useful for inclusion in multiple places
* variant - Abstract classes for various physical interface types (SPI, PWM, etc.)

variants - Build configs and code for specific robot models and individual physical robots
* platforms - Build configs and code for various types of dev boards and generic robot types
* units - Build configs and code for individual named, physical robots
* \*.config - Tup variant config files for individual units (robots)