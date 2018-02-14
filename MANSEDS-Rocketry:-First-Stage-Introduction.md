# Summary

This repository houses the code of the first stage of the ManSEDS rocketry
project 2017-18. All systems will be developed from the ground up. Where existing libraries are appropriate, they will be used to save development time. We have formed a
multi-disciplinary team of students at the University of Manchester. The knowledge and
skills gained from this will be utilised by MANSEDS for community outreach and future
projects. Members will gain valuable professional development and familiarity with a wide
variety of complex systems and techniques.

# Project overview
This group will design, prototype and iterate a design for a 2 stage rocket. The first
stage will be built with the capability of landing at a GPS coordinate, using automated
control systems during descent to steer and reduce velocity. The second stage will be
designed to meet the specifications of the UKSEDS rocketry competition and will be
entered into the competition.

Each stage will have five main systems: structure; propulsion; computer systems; electronics
and a payload.

# First Stage Outline
The first stage propulsion will, if possible, utilise a hybrid rocket motor being
designed in parallel. This design is an ambitious and challenging subproject, as such there
are contingencies in case the designed motor is not suitable for the rocket. These
contingencies are to either use a higher class solid rocket motor or an arrangement of G
class motors.

The computer systems will control the electronics systems. The electronics systems will
include sensors, microcontrollers and electronic actuators to measure the flight of the first
stage and redirect it to the landing location. It seems likely that a combination of IMUs,
GPS trackers and altimeters will be required for sensing. The specific microcontroller will be
chosen suitably. The electronic actuation will likely be servos driven by the microcontroller.
The programming language for the automated control system is undecided but the control
system will used a PID scheme to correct between the state vector generated from sensor
readings and the desired state vector calculated from the desired landing coordinates.

Structure will be determined based on the dimensions of the internal structure and
aerodynamic simulation.

The first stage payload is the second stage.

The automated landing capabilities will be achieved through automated control algorithms
and electronically actuated aerodynamic structures. The aerodynamic structures are being
designed to reduce terminal velocity to approximately 5 m/s. Through control of these
actuated structures, the rocket will direct itself to the landing coordinates by manipulating
aerodynamic forces. If achievable, the hybrid rocket will also be available for reducing
descent velocity on approach.