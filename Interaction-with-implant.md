## Configuring implant
EternalHushFramework provides a modular ClingySpider implant to infect and control Windows OS. To get the configured binary (.exe or .dll) it is necessary to run the ```clsp_prepare``` configurator.

![](https://i.ibb.co/TbCrKyQ/configure.png)

As a result, you will have an implant that is ready to work.

(Note: RSA keypair can be generated manually using ```keygen <path_to_save>``` command, which will generate and save private.key and public.key).

## Connection to implant
To connect to an implant and make modules execute in its context you can do this in two ways. 
### Method 1
You can open a connection using the console command ```cs_connect -host <host> -port <port> -key <name_of_keypair>```. This command will open a new connection to the implant, perform a basic authentication process, and export this connection as a global connection for this console. This means that now all modules that want to access the implant must use this configured connection. If you want to reconnect automatically, add the following flags: ```-relock -restart```.
### Method 2
You can use the ```ClingySpider``` tab for the same effect. The ClingySpider tab provides a graphical interface to run the ```cs_connect``` command.