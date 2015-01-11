## How will you stabilize/control the attitude of the SC? 
The initial design is being done using a gravity gradient boom which will stabilize us about the x and y rotation axis. The deployment of whip antennas from the cubesat is being considered to reduce our rotational velocity about the z axis. The plan is to use a set of reaction wheels if we raise enough money (the ones we have found so far for CubeSats are $40,000)

## How are you designing the SC?
We are going to be using 3D modeling packages. We will be using CFD and FEA to do some virtual tests. So far the people working on the CAD are using Solidworks and we are looking to get people with experience with ANSYS for more detailed analysis later.

## CFD isn't really needed for SC, why are you using that?
One of the options for passively reducing the spin on the z-axis is to use a fluid-heat dissipation method which would be modeled using CDF. 

## Fluid heat dissipation for attitude control?
The heat dissipation is a ball in a viscous fluid in a toroid. As the SC changes in rotation the ball resists the motion against the fluid, generating a little heat from friction which slowly (VERY slowly) dissipates the momentum as heat. Its not fast or very mass effective but it is passive. It will likely saturate quite fast, which is something we need to try to model. This would mainly be used to try and reduce any spin given to the SC when it is ejected from our Griffin Lander host.

## What sort of propulsion will you use? 
Propulsion is low on our list as we are being placed into lunar orbit by the Griffin lander. Should we raise enough money we are looking to add something small like a PPT or cold gas thruster for extending the mission a little.

## The communication problems are going to be severe, how will you get any data back?
That they are. Communications is an area that we are researching now. So far the link doesn't seem impossible, should be able to get at least 1 picture an orbit using home made ground stations. That may not seem like much but that will be about 500 images over the primary mission. This number can only go up as the systems improve.

## Radiation will be a large problem, that's a design challenge in itself for inexperienced engineers! How are you going to deal with that?
The exact radiation environment is being looked into right now by /u/trekimann and /u/Riemero. So far our thoughts are to use a FPGA as a watchdog computer as they are naturally radiation resistant and to code such that we have lots of error checking. The primary mission is only expected to last 50 days which will negate the radiation effect slightly. Just hope we aren't hit with a solar flare!

## Any non-amateur radio band will require going through regulatory bodies to get frequencies, which will take years. How are you getting around this?
The frequency we are going to use is about 2.6 GHz which is the amateur band in a group known as s-band. This means that we don't need to fill in as much paperwork.

## How will you model the orbits and ground tracks? 
STK is very good, When it comes to profiling the orbit and ground track we expect we will use it if we can get access (it’s too expensive for us poor graduates) Failing that there are a few free bits of software which would be accurate enough for early work.

## What size will the SC be?
We are looking at 2U for now but if we can get the funds for 3-axis reaction wheels we want to go to 3U. 2U is about 10x10x20 cm and 3U is about 10x10x30cm.

## Why wait until then for the larger size?
As said before the attitude control is expensive, it is also large. If we can afford the 3-axis reaction wheel we will be able to afford the larger solar panels too. If we can't afford the 3-axis reaction wheels then its not as desperate to go 3U (Although we will if we can as it means more solar power!)

## CubeSats sound expensive. Where is your money coming from?
The panels we are looking at are $4525 each, and the launch will be close to $500,000! We are looking at crowdfunding and sponsorships. Much of the SC Bus is going to be off the shelf and already tested in space and as such is expensive but part of this mission it to act as a technology demonstrator/tester and use off the shelf commercial parts such as the Raspberry PI.

## A project of this scope with a timeline of less than a year... that's extremely aggressive for a team with little engineering experience.
It is a short time (Something everyone has brought up when they first heard about it) but by using some parts off the shelf we can cut the development time, we have a worldwide group so at any given time someone is awake and hopefully working on the project, Although our group so far consists of people with little engineering experience that is why we are pushing to recruit more people.