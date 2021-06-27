# Measurement the T-N curve

## 1. Introduction

We obtained the following values 1)-3) used in the proto file through experiments. We plotted the T (Torque) - N (Angular Velocity) curve by measuring angular velocity of the servo motor under different loads applied by a powder brake.

1) Maximum torque
2) maximum velocity
3) damping constant

## 2. Experimental Setup

The experimental setup is shown below.

1) Servo motors		Kondo B3M-SC-1040-A x 1
Kondo B3M-SC-1170-A x 1
2) Powder brake		Ogura clutch OPB20N ( Maximum load torque 2.0Nm ) x 1
3) Stabilized power supply	Takasago KX-100L x 1 (for powder brake)
TDK-Lambda EWS-150-12 x 1 (for servo motor)
4) Gears			Misumi GEAS2.0-13-15-B-10-KC90 ×1
Misumi GEAHS2.0-50-15-A-10-KFC17-K3 ×1
5) USB/RS485 converter	Kondo USB/RS485 converter 02133 ×1
6) Control software		Kondo B3M Manager Ver 1.1.3.2 x 1
7) Camera			Apple iPhone11 x 1

<img src ="https://user-images.githubusercontent.com/53966346/123537506-c36ae580-d76a-11eb-93d0-8b81ab988ae9.jpg" width="320px"> 
<img src ="https://user-images.githubusercontent.com/53966346/123537507-c4037c00-d76a-11eb-8ba6-dfa0d3d5cd99.jpg" width="320px"> 

Fig. A-1 Experimental Setup

### Powder brake

We used a Ogura clutch’s powder brake, OPB20N. The brake has the following features:
(1) The load torque varies almost linearly with current.
(2) The load torque is constant regardless of the rotation speed.

We use the device to apply a constant load torque to the servo motor

<img src ="https://user-images.githubusercontent.com/53966346/123537701-c31f1a00-d76b-11eb-9f9f-af2548476fce.png" width="320px"> 

Fig. A-2 Powder brake Ogura clutch OPB20N

Datasheet

https://www.oguraclutch.co.jp/wp-content/themes/oguraclutch/pdf/catalog/powder-tension/powder2020.pdf#page=8
powder2020.pdf (in Japanese)	p.21

Rated torque 2.0 Nm
Maximum Current 0.3A
Maximum rotation speed 1800 rpm 

<img src ="https://user-images.githubusercontent.com/53966346/123537707-c914fb00-d76b-11eb-84c8-46b98732fd0d.png" width="640px">

FIg. A-3 specification of the powder brake

## 3. Experimental Method

1) Mounting the servo motor to be measured on the fixed base.
Connecting to the powder brake via gears.


<img src ="https://user-images.githubusercontent.com/53966346/123537718-cdd9af00-d76b-11eb-9450-cd78d7ce621c.jpg" width="320px"> 

The rated torque of the powder brake OPB20N is relatively small.
Therefore, we make the reduction ratio 1/4 and increase the rated torque by 4 times.

2) Connecting the power supply to the actuator and the powder brake. To control the actuator, we connect the servo motor to the PC via USB/RS485 converter.

<img src ="https://user-images.githubusercontent.com/53966346/123537697-c0bcc000-d76b-11eb-9e65-9b6a5606d975.jpg" width="320px"> 

3) Applying a predetermined current to the powder brake. The powder brake applies a constant load torque to the servo motor.

4) Selecting the pwm control mode of the servomotor. By setting the duty ratio to 100%, the motor is supplied with 12V.

5) Taking pictures of the rotation with a high-speed camera that takes 240 pictures per second.

6) Determining the rotation speed visually from the video.

7) Repeat the procedure above several times using different loads (current to the powder brake) to calculate the T-N curve based on the obtained data.

8) Calculating the following values based on the obtained data.
.
Maximum torque
Maximum velocity
Damping constant




