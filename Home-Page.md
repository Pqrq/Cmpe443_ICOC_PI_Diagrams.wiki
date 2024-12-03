```mermaid
%%{init: {'theme': 'default', 'themeVariables': {'sequenceWidth': 1500}}}%%
sequenceDiagram
    participant Main
    participant Timer
    participant GPIO
    participant Ultrasonic Sensor

    Main->>GPIO: init_GPIO()
    Main->>Timer: init_TIM15()
    Main->>Ultrasonic Sensor: start_trigger()

    rect rgb(191, 223, 255)
    Note over Timer: Interrupt Service Routine

    Timer->>Timer: stop_trigger()
    Timer->>Timer: capture_start()
    Timer->>Timer: capture_stop()
    Timer->>Timer: calculate_time_difference() (in clock cycles)
    Timer->>Timer: handle_overflow()
    Timer->>Timer: handle_overcapture()
    Timer->>Main: Notify Time Difference (in clock cycles)
    end

    loop Infinite Loop
    Main->>Main: calculate_distance()
    Main->>Main: check_range()
    alt Distance in Range
        Main->>GPIO: Turn On Buzzer
    else Distance Out of Range
        Main->>GPIO: Turn Off Buzzer
    end
    end
```