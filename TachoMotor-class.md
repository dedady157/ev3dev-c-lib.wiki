# how to use the TachoMotor class in Ev3Dev c# Lib

the TachoMotor class is a class to controll Large and Medium motors
these
![Ev3 L&M Motors](www.robot-advance.com/userfiles/www.robot-advance.com/images/moteurs%20mindstorms%20ev3.jpg)

there are a few Values
1. Address                      #this is the PORT to witch the device is connected to
2. Max_Speed                    #this is the maximum speed that the motor can go
3. Speed                        #this is the current speed
4. Position                     #this is where the motor is (it is allways at 0 when first connected)
5. Dutycycle                    #this is the dutycycle of the motor  (how offten it gets a jolt of power)
6. RampUpSpeed                  #how fast it ramps up when gaining speed
7. RampDownSpeed                #how fast is will lose speed while breaking
8. polarity                     #wether it will go left or right with running
9. RPM                          #you know what this is but it inst the Current RPM its the max posibal RPM with the settings given
10. Drivername                   #what driver is it using
11.LastCommand                  #last command enterd (this is because you cant read from the command file)
12.State                        #what state is the motor at
13.StopAction                   #what action to take when stoped
then you have your standard Device settings

now the functions
1. MoveTo                         #moves the motor to that specific position
2. MoveRelativeTo                 #moves to x from Current_Position
3. MoveFor                        #run for x amount of time
4. RunOn                          #run with this DutyCycle
5. RunAt                          #run forever at this speed
6. Stop                           #stops the motor
7. Reset                          #does the same thing as re-connecting the motor

the rest of the functions are there for more advanced users who know how the motor works at the FSCLASS level.