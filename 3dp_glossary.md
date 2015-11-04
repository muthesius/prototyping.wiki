#3D Printing Glossary
_What do all these words mean?_

####A
* **ABS:** A thermoplastic used in FDM printing. It is very tough and resistant to weather, temperature, oils and greases. It tends to warp when cooling down, so a heated bed is recommended. Use proper ventilation when printing ABS.
* **Arduino:** A microcontroller capable of many awesome things. One purpose is driving the motors of a 3D printer.

####B
* **Backlash:** Low or unequal tension on belts. Motors go to next position, while the tool head is still on its way in the previous direction. Thus, the geometry will not be precise at all.
* **Bed (Print Bed):** The surface on which the first layer of molten plastics will be put on.
* **Belt:** Flexible toothed belts are commonly used to translate a motor's rotation into linear motion of the tool head.

####C
* **Clog:** Congratulations, your nozzle is crammed with carbonized plastics and/or foreign particles like dust, etc. Now follow [unclogging instructions](https://github.com/muthesius/prototyping/wiki/3dp_troubleshooting#unclogging) and consider [clogging prevention](https://github.com/muthesius/prototyping/wiki/3dp_troubleshooting#clogging-prevention)
* **CNC:** Computer Numerical Control. The computer controls the machine. You control the computer.
* **Cura:** An Open Source 3d printer controller developed by Ultimaker. Slices 3D models and writes/sends a G-Code file._Very handy._

####D
* **Dual Extrusion:** The ability to switch materials/colors on-the-fly during a FDM print. Obviously, you need a second extruder for that.

####E
* **Endswitch:** Tiny switches at one end of each axis (X,Y,Z) that tell the machine where to stop. In fact, these parts are very similar to the ones under your mouse buttons. See homing. 
* **Extruder:** A motor that pushes filament into the Hot End, either directly or through a Bowden. Also referred to as _E-Axis_.

####F
* **FDM:** _Fused Deposition Modeling_. A copyrighted name for an additive manufacturing procedure to melt and lay material.
* **FFF:** _Fused Filament Fabrication_. Same as FDM, but Open Source.
* **Filament:** FDM printing 'raw material', can be any thermoplastic. Comes on spools in 1,75mm or 2,85mm diameter. 

####G
* **G-Code:** The machine language that most 3D printers understand. Its a plain text (.txt/.nc/.gcode) file that is generated from 3D geometry coordinates and tells the machine where to go and what to do there. Also, some humans claim they are able to 'read' G-Code.
* **GRBL:** A high performance, low cost motion control for CNC milling. This translates the G-Code commands into pulses for the motors, heaters and/or lasers. It will run on Arduino (Atmega 328). 

####H
* **Home/Homing:** Before a print job starts, the machine needs to know where the toolhead is. This is simply done by slowly moving backwards in X and Y direction until an endswitch is hit. This position is then set to 0 or 'home'. For example, if you move the toolhead by hand to the middle of the bed and then start a job _without homing_, it will likely crash into the machine frame because it tries to reach a position that is outside of the build area. 
* **Hot End:** The assembly that moves around in your printer and drops all that molten gunk. Consists of nozzle, heater block, heater cardridge, thermistor, heatsink, some sliders or linear bearings and (in some cases) a bowden coupler. Some hot ends contain more than one nozzle and some printers even use more than one hot-end.

####I

####J

####K

####L

####M

####N
* **Nozzle:** The lowest part of a Hot-End. This is where your 3D print comes out. Usually made of brass and available in 0,2 - 1,0mm diameter. For filaments that contain abrasive additives (like glass, wood, carbon fibre, etc.), use a steel nozzle instead.

####O
* **Open Source:** The best way to share knowledge.

####P
* **Pillowing:** A FDM surface defect that appears if the fill amount and/or the top thickness is too low.

####Q
* **Quality:** See **Resolution**, it determindes the quality of a 3D print.

####R
* **Resin:** Synthetic resins that harden under UV or laser radiation are used in high-quality 3D printing. Toxic, don't swallow! Expensive, don't waste!
* **Resolution:** Determines the quality of a print. In FDM processes, there are two values, _layer height_ and _nozzle size_: Lower values mean higher quality. In high-end printers, resolution is often measured in _dpi(x,y)_ and _dpi(z)_: Higher values mean higher quality.

####S
* **Slicing:**Process of dividing a 3D model into a stack of 2D Layers. Very similar to bread slices.
* **Stereolithography:**
* **Stepper Motor:**

####T
* **Thermistor:** A temperature sensor which is located in the hot end to control the print temperature. There's another thermistor under the heated print bed.

####U
* **Under-extrusion:** Less filament than expected is pushed through the nozzle. This can have various reasons.
* **Universal GCode Sender:** Open Source tool for sending large gcode files to an Arduino or GRBL device. _Very handy._

####V

####W

####X
* **X-Axis:** The left-right axis of your machine's toolhead.

####Y
* **Y-Axis:** The forward-back axis of your machine's toolhead.

####Z
* **Z-Axis:** The up-down axis of your machine's toolhead or print bed.
* **Zero:** Home position of the toolhead.

[back to 3D printers](3dprint)