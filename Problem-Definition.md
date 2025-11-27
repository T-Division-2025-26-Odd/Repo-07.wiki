flowchart TD

    A([Start System])

    B[Initialize Sensors<br>• IR Sensor<br>• Motor Controllers<br>• Display & LEDs<br>• Arm Servos]

    C[Detect Person in Lobby Area<br>(Ultrasonic / IR)]

    D[Rotate Towards Visitor<br>(Navigation / Base)]

    E[Greet Visitor<br>• Display "Welcome"<br>• Namaste Gesture<br>• Present Flowers (Left Arm)<br>• Present Drinks (Right Arm)]

    A --> B --> C --> D --> E