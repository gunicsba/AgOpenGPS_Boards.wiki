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

 
6.- Activate PCB Assembly
 
![image](https://user-images.githubusercontent.com/20115439/213943829-993757e2-939e-4f71-8bf2-7b3ad8a16df4.png)


Here you need select assemble top side, and other important things are PCBA quantity, you can choose 5 full PCB (with SMD components soldered) or only 2 full PCB and 3 empty. If you choose Confirm Parts placement an JCLPCB engineer will correct your part placement and polarity (this action need your confirmation)

7.- Bom and CPL files

 
![image](https://user-images.githubusercontent.com/20115439/213943839-a3b9d638-71e3-4275-932a-586958af9e7a.png)


Here upload the other two files, the BOM and the CPL, BOM is components list, and CPL is the place


3.- We will use the Micro or Standard folder depending on our choice of receiver.

4.- Inside each folder we will find three files that we are going to use.

 
![image](https://user-images.githubusercontent.com/20115439/213943728-d0ec7232-4ead-4de7-8909-05629bb5b3a0.png)

5.- Upload Gerber.zip file in JCLPCB by clicking on Add Gerber big blue at top of page.
 
![image](https://user-images.githubusercontent.com/20115439/213943730-741c852c-1a7f-4213-9f1b-6b0f56ee45d6.png)

6.- Activate PCB Assembly
 
![image](https://user-images.githubusercontent.com/20115439/213943885-7e63e74f-138a-4745-8bd5-20055d2d02e9.png)

Here you need select assemble top side, and other important things are PCBA quantity, you can choose 5 full PCB (with SMD components soldered) or only 2 full PCB and 3 empty. If you choose Confirm Parts placement an JCLPCB engineer will correct your part placement and polarity (this action need your confirmation)

7.- Bom and CPL files
 
![image](https://user-images.githubusercontent.com/20115439/213943900-79b07382-0259-4c69-9f61-1df55e9c1273.png)

Here upload the other two files, the BOM and the CPL, BOM is components list, and CPL is the place

![image](https://user-images.githubusercontent.com/20115439/213943947-f72cf8f6-1779-4817-a04c-e9e39383678b.png)


8.- Select Parts

 
![image](https://user-images.githubusercontent.com/20115439/213943928-9af659bf-e1a0-43af-af80-b00dee0386a5.png)



A list of all the components opens, with all the details of each one, the name, the quantity, the price...

We will have Confirmed parts, Non-selected parts (in red), which are the components that we will have to buy elsewhere (for example, the GPS receiver or the BNO085) and parts in Inventory Storage (restocking) due to supply problems. In these parts you can try to find a substitute in JLCPCB or in another provider (with this last option you will have to solder it yourself).

9.- Quote
 
![image](https://user-images.githubusercontent.com/20115439/213943977-ef4fedd8-8df4-41ce-a8d7-8cf92268828d.png)

We are done, we just need to pay and wait for the postman :)

