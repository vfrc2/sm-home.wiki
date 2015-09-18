Welcome to the sm-home wiki!

sm-home it's a concept of destibuted smart home and automation system. Base on script languages javascript (nodejs), lua or other. Main idea is what device (switche, sensors, etc) groups by controler wich contain logic, and controllers whemself can talk to each over and share diveces.  

Base system contains of several buses:
 - Event bus (MQTT AMQT ?)
 - Distribute bus (git or something light)
 - Direct acces bus ( ? )

System itself consist of collaboration of controllers. Controlers can be different hw for ex. rasppebery pi, openwrt device, linux device, android etc.

Each controller may have some devices for ex. push buttons, lightswitches, termomiters

< pic of high level struct here >

HW part can serve multilply hw buses such i2s, 1wire, wirless 433, etc

Software part is bunch of scripts wich contains ligic of
