# Password Manager Server
The server contains the database which contains all of the users passwords and login credentials. No worries all of your passwords are encrypted using triple-des symmetric encryption with your [key-file](https://github.com/Tready07/Password-Manager/wiki/The-Key-File) that the client generates for you. It is important to keep that keyfile because you have to have a specific key to decrypt your passwords.

## Getting Started

Getting started with the server is very easy simply click the **Password Manager Server.exe**
This will start up the server which runs on computer port 12086. Maybe in future releases this will be configurable. **Note the client is default set upt to 12086**  

Once the server has been started for the first time it creates a database and loads the **Users** table with default user ***admin*** who's default password is ***Admin***. It's strongly advised to [Change your password](https://github.com/Tready07/Password-Manager/wiki/Changing-Login-Credentials) once you log in that way no one else can log on with default credentials and steal your password. 

## Turning off the Server

Once you are done using the program you may want to turn off the server. This can be done pretty easily. Just click into the console window and press the key combination `CTRL + C`
