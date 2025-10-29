It is my first time to submit code, and the readme may be incompleted. Any one has questions, please don't hesitate to send me an email: truther@hit.edu.cn
  
As there is no UDP modules in XCOS, I develope a C block 4 UDP module (UDP.c) that can be applied in practice. It will complete the initialization, receiving and sending task. The parameter setup is as illustrated as 'Parameter Setup for C block 4 Resistance Furnace.png'. 

This block is used in a control experiment of a resistance furnace, the XCOS model is built as 'TemperatureTest2.zcos'. More details can be found in paper 'A Networked Controller Platform Based On Open-Source Hardware And Software'. To execute this module, there must be an Arduino UNO procedure + a HC-25 (or ESP8266 module) to cooperate with it. I will upload the precedure sometime when I am free. 

The PC executing the Scilab/XCOS installs Windows 64bit OS, and the Scilab version is 5.5.2.

For more information, please refer to the paper 'A networked controller based on open-source hardware and software'(link:https://ieeexplore.ieee.org/abstract/document/10905635)