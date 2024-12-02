@startuml

actor Main
actor Timer
actor GPIO
actor UltrasonicSensor

Main -> GPIO : Initialize GPIO pins (PA9, PB7, PB11, PC7)
Main -> Timer : Initialize Timer 15 (set prescaler, ARR, interrupt)
Main -> Timer : Enable Timer 15 interrupts
Main -> UltrasonicSensor : Send Trigger Pulse
Main -> GPIO : Set PA2, PA3 as alternate function (TIM15_CH1, TIM15_CH2)

== Interrupts ==

Timer -> Timer : Rising Edge Detected (Capture Start)
Timer -> Timer : Falling Edge Detected (Capture End)
Timer -> Timer : Calculate Time Difference (Echo Duration)
Timer -> Timer : Handle Timer Overflow (if needed)
Timer -> Main : Notify Distance Calculation

Main -> Main : Calculate Distance from Time
Main -> Main : Check if Distance in Range (17-34 cm)
Main -> GPIO : Turn On Buzzer if in Range
Main -> GPIO : Turn Off Buzzer if Out of Range

== Continuous Loop ==
Main -> Timer : Trigger Pulse
Main -> GPIO : Set Trigger High (PA2)
Main -> GPIO : Set Trigger Low (PA2)

@enduml

