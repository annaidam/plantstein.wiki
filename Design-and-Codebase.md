# System design
![System design diagram](https://git.chalmers.se/courses/dit113/2023/group-11/plant-stein/-/raw/main/out/diagrams/system_design/System%20Design.png)
[Diagram source code (PlantUML)](https://git.chalmers.se/courses/dit113/2023/group-11/plant-stein/-/blob/main/diagrams/system_design.puml)

The microcontroller reads data from the sensors and sends it over MQTT. The server subscribes to the relevant topics, saves the data in a database, and provides it to the app. The app lets the user interact with the system, and the microcontroller notifies the user with a sound and flashing LED when the conditions in the room change and a plant is no longer in its optimal environment.

# Database design (WIP)
![Database design diagram](uploads/d5fcef370362fedb2b49475ccee54905/database.png)
[Diagram source code (DBML, graphic generated using dbdiagrams.io)](https://git.chalmers.se/courses/dit113/2023/group-11/plant-stein/-/blob/main/diagrams/database.dbml)

# Sensor Connectivity Map
![sensor_connectivity_map](uploads/9f563f057ba5962ccff2ecce5c2a37d9/sensor_connectivity_map.png)

# Sitemap

The current version of the sitemap can be found on [Miro](https://miro.com/app/board/uXjVMTBLnAg=/?moveToWidget=3458764551547639288&cot=14).

# UI Design
The current version of the UI design can be found on [Figma](https://www.figma.com/file/tcFozMLMcu6WJB8CeOsnYf/PlantStein)

# User Testing
The results for the User Testing can be found [here](https://drive.google.com/file/d/1X4X6j3SwhTzsDpdHL4hy6m1arqVKl61b/view?usp=sharing)![database]