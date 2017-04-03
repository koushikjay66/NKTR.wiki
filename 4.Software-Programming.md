The software is programmed in Python language. The system is divided according to 3 parts. RFID reader and LCD are the devices and MYSQL is the database system. Python’s GPIO library is used for PIN configuration. Also, MYSQL connector for Linux is used to access and manage the database in python. It will take not more than 30 seconds to boot the Raspberry Pi from the state power off to power on. The whole system program will automatically start right after the boot and show the message “Welcome to our project” to the LCD display. 

***



<img src="https://preview.ibb.co/iaxkOv/j.png" alt="j" border="0">

***
In the loop, the Raspberry Pi will continuously be searching for any change in the input device and handle it accordingly. The students, who want to enter into the classroom, will put his RFID based ID card in front of the RFID reader. The system will read the RFID card and check the database according to that RFID card and also fetch the corresponding students name to show it on the LCD display. Attendance count will increase and also show the number of students currently present in the class on the LCD display. Besides checking and showing the students name, the system also updates the database whenever a student enters into the class. The system also has a user friendly management system for the teacher. This feature gives teacher the opportunity to view the attendance of a particular date. To get access to this feature, the teacher has to log in to the system.