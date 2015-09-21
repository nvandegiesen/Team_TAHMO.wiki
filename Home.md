## Lightning detection for TAHMO stations

Our Lightning Detector is our entry to the [Hackaday Prize 2015](http://hackaday.com/2015/03/10/2015-hackaday-prize-because-a-simple-idea-can-change-the-world/). We made it to the semifinals...!

###Electronics
We use the AS3935 Lightning Sensor on an existing board (['Thunder Click'](http://www.mikroe.com/click/thunder/)) and build a PCB that houses this board, an AtMega328 and connections for solar power and battery back-up. The complete package can run on very low power and the data are communicated to existing TAHMO stations through the SDI12 connector/protocol. In addition, there is a connection for a [GPS module](http://www.drotek.fr/shop/fr/home/679-module-gps-ublox-neo-m8t-magnetometre-hmc5983-xxl.html) that allows for very exact timing (20 ns) and, in a later phase, the determination of the atmospheric delay and, thereby, the precipitable atmospheric moisture.

We try to gather all information and files needed to produce the Lightning Detector here.

The latest PCB design can be seen in the picture below:
![PCB Design](https://github.com/nvandegiesen/Team_TAHMO/blob/master/ld_pcb.png)
The Gerber files are available in this [Zip File](https://github.com/nvandegiesen/Team_TAHMO/blob/master/LightningDetector1.zip).

The schematic can be found below: ![Schematic](https://github.com/nvandegiesen/Team_TAHMO/blob/master/LightningDetector_schem.png)

The Fritzing file used to create the Gerber files and the schematic view (no breadboard view) can be found in this [Fritzing file](https://github.com/nvandegiesen/Team_TAHMO/blob/master/LightningDetector1.fzz).

The parts list can be found in this [Google Sheet](https://docs.google.com/spreadsheets/d/1f64lq3rWebMx1BCG00LNtlg1ddGnNV9878ABtIFNNEs/edit?usp=sharing).

###Code
Code development takes place through [Codebender](http://www.codebender.cc). We try to keep the latest functioning code on GitHub at [this code link](https://github.com/nvandegiesen/Team_TAHMO/blob/master/AS3935.zip).

###Housing
We have designed the housing to fit the components (GPS, PCB with ThunderClick, solar panel, and batteries) while minimizing interference. OpenSCAD was used to produce the [bottom](https://github.com/nvandegiesen/Team_TAHMO/blob/master/housing_bottom.scad) and [top](https://github.com/nvandegiesen/Team_TAHMO/blob/master/housing_top.scad) parts. In case you want to 3D print these files, you can .stl files for the [bottom](https://github.com/nvandegiesen/Team_TAHMO/blob/master/housing_bottom.stl) and [top](https://github.com/nvandegiesen/Team_TAHMO/blob/master/housing_top.stl). A rendering of the bottom part can be found below. Actually, the .stl links above render directly very nicely in GitHub!

![Rendering](https://github.com/nvandegiesen/Team_TAHMO/blob/master/bottom_housing.png) 

Pictures of the final product can be found here:
![Picture bottom](https://github.com/nvandegiesen/Team_TAHMO/blob/master/IMAG1706.jpg)
![Picture top](https://github.com/nvandegiesen/Team_TAHMO/blob/master/IMAG1710.jpg)



