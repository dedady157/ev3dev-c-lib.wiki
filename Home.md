welcome to the Ev3Dev c# Lib wiki pages here you will hopefully find out how to use the Ev3Dev c# lib

# setting up you Ev3Brickmann
first burn the latest jessie img form [Ev3Dev](www.ev3dev.org/downloads/) it will be the botton that says Download for EV3
to an micro sd card then plug the micro sd into the ev3brick (left side) it should be turned off while doing this.

now turn the Ev3 brick on and wait for the brickmann os to boot.

now that you have booted into the brickmann os on you Ev3 brick we need to configure networking to be able to access the low level things that we want, make your way to 'Wireless and Networks' then 'wi-fi' now plug a usb wifi card (left side) and wait for 2 options to pop up when thay have poped up turn 'Powered' on and then select 'Start Scan' wait untill you see your netowork and then connect to it.

now you should select you network agen and select 'Status' now write your 'Ip Address' down we will be needing this to connect to the Ev3 Brick throu ssh later.

now on your computer (note this is for windows), we need to install [putty](www.putty.org/) for windows.

after you have installed putty open it and you should have something like this
![putty](www.putty.org/Putty.png)

where it says 'Host Name (or IP address)' we want to put the ip address from the Ev3brick that we got erlier then press the bottom right button 'Open' and your semi-in just type in 'robot' and then 'maker' this is the deffult username and password

now beffore we install mono we should do some updates to make shure everything is up to date
´sudo apt-get update´
this will update the package list

´sudo apt-get upgrade -y´
this will up date any old packages
this will take some time so be preped to sit a while


now we install mono
type in
`sudo apt-get update && sudo apt-get install mono-complete -y`
this will update the package list and then install every thing for mono
this will take a lot longer so i suggest you watch a film or something

after you have installed mono you are done, you can now go ahead and start coding in c# and running code on the Ev3 Birck.


Happy coding!

-dedady 157