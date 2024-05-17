Car door actuators drive the flippers. These actuators require 12 volts and 10 amps. 

![IMG_5007-transformed](https://github.com/agrosjean0/ECE484_Pinball_Group_Project/assets/92701723/55ec3e17-3f7e-47d9-9c0a-313fcc50b701)

In the diagram above each element of the Flipper system is labeled by color and letter. The first element is four relays (Label A) which change the polarity of each actuator. These relays are controlled by an Arduino Uno (Label B). The system organizes 5V and 12V sources via terminal blocks (Label D). Relays (Label C) control the 12V source going to both actuators. These relays ensure that both actuators are never kept powered. They also help ensure that only one actuator is powered at a time. The final element (Label E) is a 12-volt and 5v power source that powers all the previous elements. To ensure enough current is supplied to each of these elements a mix of 12 awg, 18awg, and 22awg wire is used.

![IMG_5010_copy-transformed](https://github.com/agrosjean0/ECE484_Pinball_Group_Project/assets/92701723/71c376ee-5afe-4a5f-9054-0f10cc39157c)

Pictured above (Label A) are the actuators which are mounted to the pinball machine using brass rods and healthy amounts of hot glue. The Arduino Uno controls the switching of all of the previously described relays. The program is a loop that first checks if the right button is being pressed if it is then between a series of delays the relays are arranged to pull the actuator back, fire it forward, and then pull it back again the loop then checks the condition of the left side. The program is named flippers.ino.

# 
## Time Record Spreadsheet

* 4/4 - 2 hours
* 4/11 - 2 hours
* 4/18 - 2 hours
* 4/25 - 3 hours
* 5/2  - 1 hour
* 5/6  - 2 hours
* 5/9  - 4 hours
<br>
Total: 16 hours 

## Bill of Materials Spreadsheet
|         Item          |  Qty  |  Total Cost |
|-----------------------|-------|-------------|
|     Arduino Uno       |   1   |    $27.33   |
|        Wires          |  N/A  |             |
|   Terminal Blocks     |   6   |    $10.53   |
|   Power Supply        |   1   |    $22.99   |
|   Car Door Actuator   |   6   |    $25.98   |

### Total: $186.77