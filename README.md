# Clean Air Mini  
So you wanna build the Clean Air MINI , for those who don't know it is a small indoor air-quality monitor that notifies users when pollution or poor ventilation makes the room unsafe to breathe
 SunGuard >> a handheld UV-exposure reminder that warns users when outdoor sunlight reaches harmful levels.  

Without wasting anymore time , let's get started right into it. For designing the PCB we will be using [KICAD](https://www.kicad.org/) , the setup is super simple.  

## Initial Setup  
Start by opening up KiCad, a window will pop up, create a new project.  
Before getting into the schematics, we will need to install the pre-requisite library which you can download from [here](https://github.com/Shadow220108/CleanAir-Mini).  

To install these into your project , go to Preferences in the top toolbar and click 'Manage Symbol libraries'.  
![Symbol](images/1.png)  
Here navigate to 'Project Specific libraries' click on the folder button and select the xiao_esp32c3.kicad_sym.  
![Sym](images/2.png)  
Now you can click okay.  


## Designing the schematics  
We are ready to design the schematics for our PCB. For this project we will be using XIAO-ESP32 C3 
