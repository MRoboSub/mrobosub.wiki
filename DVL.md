The DVL or doppler velocity logger is an additional sensor we have which tells us very accurate velocities in our x, y, and z axis. (Note it actually gives us velocities in cone axis which we need to convert to the subs x, y, z axis). 

# Basic Info
Our DVL is from Cerulean Sonar, it is the Tracker 650 and the documentation for it can be found here [Tracker 650 Docs](https://docs.ceruleansonar.com/c/dvl-50) (although they are sometimes not super helpful).

# Setup / Network
The DVL interfaces with the the rest of our components through the ethernet interface, and therefore should be plugged directly into our network switch. We communicate with the DVL using UDP communication protocol, to send messages to the DVL from terminal use netcat (nc on linux) with the -u flag then the ip of the DVL which has been set to 192.168.2.9 (Note you will need to be on the same subnet as the DVL to communicate with it, your ip must start with 192.168). You can listen to the DVL from terminal using ```nc -ul 27000```, which will listen to port 27000, the host ip for the DVL is set to 192.168.2.3 which is the ip of the jetson and port 27000, so this should listen to the DVL. You can also run the python script ```python udp_listener.py``` which will automatically connect to that port and listen to it. The commands you can send to the DVL can be found at the docs linked above.
Attached is an image of the configuration of the DVL.
![F6D2A03B-3DD6-4596-BA8C-077C68EA20D1_1_201_a](https://github.com/user-attachments/assets/e8ec67e5-874a-44fb-b3f8-488b1d8b4447)
