# MOTOR SIZING

##  DC MOTOR CALCULATIONS

T=Load torque in N-m

u=coefficient of friction

D=diameter of the rotator in m

g=acceleration due to gravity

**DC MOTOR 1-100RPM**

Volume=3.14*(3.5)^2*4

      =153.53cm^3

Mass=Volume*Density

    =153.53 * 0.00019

    =0.029kg

T=(mgD)/2

=(0.029 * 9.8 * 7)/2

=0.99 kg-cm

Tmax=T*1.5

    =1*1.5

    =1.5  (Suitable for 100 RPM)

In our course project we have used 100rpm dc motor to rotate the wheel and dispense the card


**DC MOTOR 2-30RPM**

Volume of rack= 23 * 0.81 *  1

              =184cm^3

Mass of rack= Volume *Density

            =18.4 * 1.38

            =25.392g 

Volume of card=  63 * 88 * 0.3

              =1663.2 mm^3

              =1.6632 cm^3


Mass of card =Volume * Density

            =1.6632 * 0.8

            =1.3305g

Volume of box = (16 * 17 * 0.4) +( 10 * 10 * 0.4 * 2)

              =108.8+80
 
              =189.2766cm^3


Mass = Total mass of box

     =189.2766+1.3305+25.3929

     =216.723g


T=(mgD)/2

 =(0.21627 *9.8 * 3.5)/2

 =3.7    (Suitable for 30 RPM)

In our course project we have used 30rpm dc motor for output tray.


## SERVO MOTOR CALCULATIONS

Volume of the foam sheet=(5.6 * 8* 0.5)-(3 * 2* 0.5)

                        =19.4cm^3


Mass of the foam sheet=Volume*Density

                      =19.4*1

                      =19.4g

T=(mgD)/2

=(19.4 * 9.8* 0.03)/2

=1.71

In our course project we use tower pro SG-90 Servo motor.

## ADAPTOR CALCULATIONS

We are using 1 Servo motor and 2 DC motor in course project.

For DC motor load current =300mA

Factor of safety=1.2

300 * 1.2 = 3.60mA

For inserting the card we needed 100rpm DC motor and for shuffling the card we needed 30rpm DC motor.

Therefore, we use 12V,0.5A adaptor.

Servo motor is used to dispense the card. Hence, for that we use 5V adaptor.







