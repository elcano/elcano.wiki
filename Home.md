#Elcano Technical Design
#Preface
#Introduction
##Scope
The Elcano Project is developing low-cost hardware and software kits to convert any vehicle to self-drive. We are concentrating on recumbent tricycles, since that produces a real people mover at a total cost of under $5000. Our kits could also be used in full-sized cars or toy RC cars.

The kits are based on Arduino microcontrollers, and allow you to connect them robustly into a compact, low power package. The open source software is written in C++ and can run on many other platforms. The basic package uses several processors:

*    C2 – Dual control: low level vehicle control, either from the driver or the AI.
*    C3 – Pilot: Detects obstacles and feeds settings for the next path segment to C2.
*    C4 – Path Planner: Computes the best route from current location to destination.
*    C5 – Obstacle detection from sonars.
*    C6 – Navigator: Reads GPS, INU, Odometer, Compass etc. to get best position estimate.
*    C7 – Vision: Locates certain features of interest (Raspberry Pi).

Processing is supported by a set of custom circuit boards:
*    MegaShieldDB – Plugs into C2 and brings out signals on robust cables, making the wheels spin and steer.
*    MegaShieldTrio – Houses C3,  C6, INU and GPS.
*    Sonar – Houses eight sonar range finders.
*    RC – Interface to a standard model airplane/car radio controller; passes signals to C2.

The low level processor is C2, which is concerned with the specific vehicle. Other processors form the high-level Artificial Intelligence.

The MegaShieldTrio board originally held three processors. However the C4 mapping processor software has outgrown the original Arduino Micro, and is now hosted on an Arduino Mega.  The standard configuration uses an Arduino Mega for C6 and C4, and Arduino Micros for C3 and C5. The Mega SDK is a USB host and will interface to an Android smart phone.. The main communications link between processors is serial.

The C7 vision processor may be any suitable platform (such as Raspberry Pi), and communicates with C6 over USB at low-bandwidth. The link is restricted to text with images staying on the C7 processor. The C7 processor could be quite extensive, and incorporate V2V, I2V, radar and Lidar. The system will work without any C7 processor.
###Goals
1.  Use open source code and standardized hardware design (https://github.com/elcano/elcano; ) to routinely build vehicles capable of running Robo-Magellan (http://www.robothon.org/robothon/robo-magellan.php) at speeds of 20-30 mph (35-50 kph).
2. Market and support a hardware and software solution for low-cost automated vehicles.
3. When several vehicles have been built, demonstrate communication and control systems capable of operating the vehicles as a personal rapid transit (PRT).
4. Start a commercial company to build high quality urban transportation systems based on the hobbyist proof-of-concept.
5. Enable a post-automotive urban transportation system based on vehicles that weigh less than the riders and are powered by renewable energy.

#System Overview
Over 90% of traffic accidents are caused by driver error; the safety potential of self-drive is well understood.  When traffic accidents become rare, a motorcycle is almost as safe as an SUV.   Vehicle weights could fall to the point that pod-cars weighing less than the riders are the preferred choice in the city. Since 65% of U.S. vehicle miles traveled (VMT) are urban, the ramifications are enormous. An aerodynamic ultra-light vehicle that avoids stop-and-go needs only one-tenth the energy of an automobile; a 25 pound battery would suffice. Light batteries can be easily swapped, eliminating range anxiety. A bank of batteries can be recharged when the wind blows and the sun shines. Fossil fuel demand, pollution and green house gas production could fall dramatically.

For most people, transportation automation is rocket science.  The Elcano Project aims to make self-drive real for students and hobbyists, and build a popular demand to go ahead with traffic automation. The technology is here; laws and policies to take advantage of it are not.

An isolated autonomous car can improve safety, but the other benefits require choreographing road users; when done right, highway capacity goes up three times, and congestion mostly disappears. If manual and automated traffic were allowed to mix, the manually driven cars would snarl up the automated lane; thus there needs to be separated lanes. A lane set apart for automated vehicles looks a lot like Personal Rapid Transit (PRT), a technology that has been around for more than 40 years. Today PRT systems are in operation; other automated road systems are only at the testing phase.

When an automated vehicle is in a reserved lane, the sensors get simpler and less expensive — no need for lidar, radar or extensive machine vision. The Elcano Project provides a blueprint for building your own experimental automated vehicle using electronics and sensors costing under $2000.  A tricycle with an electric helper motor under 750 Watt and top speed under 20 mph is legally a bicycle, and thus street-legal without license, registration or insurance.

#System Context
#System Design
#Component Description
#Cost Estimate

