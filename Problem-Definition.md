┌──────────────────────┐
                   │      Start System     │
                   └────────────┬─────────┘
                                ↓
                   ┌────────────────────────┐
                   │   Initialize Sensors    │
                   │  • IR Sensor            │
                   │  • Motor Controllers    │
                   │  • Display & LEDs       │
                   │  • Arm Servos           │
                   └────────────┬───────────┘
                                ↓
              ┌──────────────────────────────────┐
              │ Detect Person in Lobby Area       │
              │ (Ultrasonic / IR Sensors)         │
              └──────────────────┬────────────────┘
                                 ↓
              ┌──────────────────────────────────┐
              │   Rotate Towards Visitor          │
              │   (Navigation / Base Motor)       │
              └──────────────────┬────────────────┘
                                 ↓
              ┌──────────────────────────────────┐
              │           Greet Visitor           │
              │  • Display "Welcome"              │
              │  • Namaste Gesture                │
              │  • Present Flowers (Left Arm)     │
              │  • Present Drinks (Right Arm)     │
              └──────────────────────────────────┘