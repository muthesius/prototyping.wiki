#Laser Cutting/Engraving Glossary
_What do all these words mean?_

####A
* **ABS:** A thermoplastic. It is very tough and resistant to weather, temperature, oils and greases. And it's toxic when laser-cut.

####B
* **Backlash:** Low or unequal tension on belts. Motors go to next position, while the tool head is still on its way in the previous direction. Thus, the geometry will not be precise at all.
* **Bed:** The surface on which your material will be put on.
* **Belt:** Flexible toothed belts are commonly used to translate a motor's rotation into linear motion of the tool head.

####C
* **CNC:** Computer Numerical Control. The computer controls the machine. You control the computer.

####D


####E
* **Endswitch:** Tiny switches at one end of each axis (X,Y,Z) that tell the machine where to stop. In fact, these parts are very similar to the ones under your mouse buttons. See homing. 


####F
* **Focus:** Small area of highest concentration of laser energy. This has to be set according to your material height, or else the cut will be unprecise or even fail.

####G
* **G-Code:** The machine language that most 3D printers understand. Its a plain text (.txt/.g/.nc/.gcode/...) file that is generated from 3D geometry coordinates and tells the machine where to go and what to do there. Also, some humans claim they are able to 'read' G-Code.
* **GRBL:** A high performance, low cost motion control for CNC milling. This translates the G-Code commands into pulses for the motors, heaters and/or lasers. It will run on Arduino (Atmega 328). 

####H
* **Home/Homing:** Before a print job starts, the machine needs to know where the toolhead is. This is simply done by slowly moving backwards in X and Y direction until an endswitch is hit. This position is then set to 0 or 'home'. For example, if you move the toolhead by hand to the middle of the bed and then start a job _without homing_, it will likely crash into the machine frame because it tries to reach a position that is outside of the build area. 

####I

####J

####K

####L

####M

####N


####O
* **Open Source:**

####P


####Q
* **Quality:**

####R

* **Resolution:**

####S
* **Stepper Motor:**

####T


####U


####V

####W

####X
* **X-Axis:** The left-right axis of your machine's toolhead.

####Y
* **Y-Axis:** The forward-back axis of your machine's toolhead.

####Z
* **Z-Axis:** The up-down axis of your machine's toolhead or print bed.
* **Zero:** Home position of the toolhead.

***
[back to lasers](laser)