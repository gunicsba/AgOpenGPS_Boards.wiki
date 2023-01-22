# Assembling the board

TODO: what pieces you can do without, changes you need to make (solder the supply line, jumpers etc), fitting the Teensy, the

1.	Standard or Micro
The first choice that we will have to make is which model of GPS receiver we are going to use:

Standard 
 
![image](https://user-images.githubusercontent.com/20115439/213943440-7c6b640a-bec9-44e9-b30f-aa0a41d6fb78.png)

https://www.ardusimple.com/product/simplertk2b/

Micro
 
![image](https://user-images.githubusercontent.com/20115439/213943460-b886ff5e-c708-4b1e-b734-5e064e8353c0.png)

https://www.ardusimple.com/product/simplertk2b-micro/

Options :
RF connector --------> SMA
Form Factor----------> Through hole


2.	ANTENNA

 
![image](https://user-images.githubusercontent.com/20115439/213943680-a2d6ea84-3493-47e3-bd24-d71100185ac7.png)

https://www.ardusimple.com/product/ann-mb-00-ip67/


3.	SINGLE OR DUAL
This choice is not important for the PCB model that you are going to make, it is only important to buy the receivers and antennas.

4.	HOW ORDER/BUILD PCB

We use the JCLPCB service to manufacture our PCBs, but you can use another supplier if you prefer.

https://jlcpcb.com/

1.- Click on [Order Now](https://cart.jlcpcb.com/quote) to access the page to place the order

![image](https://user-images.githubusercontent.com/20115439/213943695-3865e262-f93f-4a1c-83ec-72a51bc7dda5.png)

2.- Add gerber file, this files contents all info about PCB desing, these files are located in  AgOpenGPS/Support/TeensyModules/Board

![image](https://user-images.githubusercontent.com/20115439/213943722-96aa4755-53b1-49d5-b68a-7386c69e9e0a.png)

 

3.- We will use the Micro or Standard folder depending on our choice of receiver

4.- Inside each folder we will find three files that we are going to use

 
![image](https://user-images.githubusercontent.com/20115439/213943728-d0ec7232-4ead-4de7-8909-05629bb5b3a0.png)

5.- Upload Gerber.zip file in JCLPCB
 
![image](https://user-images.githubusercontent.com/20115439/213943730-741c852c-1a7f-4213-9f1b-6b0f56ee45d6.png)

