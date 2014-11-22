This is an unordered list of things we have at some point expressed interest in doing.

Things we know:
- ROS
- OpenCV
- Multi-vehicle cooperation (From Congregators)
- TF

Things we want more experience with:
- Gazebo
- PCL
- OpenCL
- Mapping
- Autonomous Planning

# Sensors
## Low Cost Velodyne
"Ghetto" Velodyne - Rotate two low-cost plane-scanning Hokuyos placed on their side, to emulate the extraordinarily expensive Velodyne sensor, with substantially less quality. Our thinking is that a $3,000 sensor that can perform at 10% of what a Velodyne can do, will do almost everything that MIL needs in a 3D environment sensor for the boat and Congregators/SWARM.
People: Lucas, Madison, Evan

## DVL
The math behind the DVL is not hard to understand, and we're confident we could implement a simpler, cheaper DVL for the Sub for 50-75% the price of the one currently on the sub. Making for a potential savings of $10,000.

## Kinect
The Kinect already exists - it doesn't work well outside, has a minimum range and a small maximum range, but it's an incredible sensor, we should leverage it. There's one sitting in Jacob's drawer in MIL.

## GPS INS
Using CPGPS, create an attitude sensor for boat and Maverick. [Example](http://acl.mit.edu/papers/Adams_PhD.pdf)

## Robot BIOS
Not quite a sensor, but implement hardware level fault-tolerance and detection using the spare ATMega boards lying around the lab. Use this to do an initial full diagnostic check of the robot's subsytems, automatically prevent hardware damaging commands from affecting hardware, and distributing the task of control.
People: Zach Goins, Zach Brown, others?

# Vehicles
## Swarm Segways
Leverage the Congregators framework to build small inverted pendulum vehicles that cooperatively perform simple tasks. This provides ample work until we switch over to working on the Subjugator.

# ROS Packages
- Release the Xmega Serial Proxy and jOS.h as ROS packages for directly interfacing ROS with a microcontroller
- Tidy up the Congregators framework, reimplement the broken parts, and release it as a ROS package
- Merge the Dynamixel driver bug-fixes we made

# Other
- Non-Holonomic path planning (holonomic is too easy!)
- More advanced FDIR (Fault Detection Isolation and Response) + hardware level fault prevention

