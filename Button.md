```
import pifacedigitalio
import sys
import time

pifacedigital = pifacedigitalio.PiFaceDigital()
PIN = 0
initial_input = pifacedigital.input_pins[PIN].value
LOW = 1 if initial_input else 0
HIGH = 0 if initial_input else 1

try:
   prev_input = LOW
   start = None
   while True:
      curr_input = pifacedigital.input_pins[PIN].value
      if prev_input == LOW and curr_input == HIGH:
         # Button pressed
         print("button pressed")
         start = time.time()
      if prev_input == HIGH and curr_input == LOW:
         # Button unpressed
         print("button unpressed")
         delta = time.time() - start
         print(delta) 
         if delta > 10:
            # TODO Unlock door
            print("Someone unlock the door...")
            time.sleep(5)
            # TODO Lock the door
         else:
            print("A trigger occurred ! Running processus...")
            time.sleep(5) 
      prev_input = curr_input
      # slight pause to debounce
      time.sleep(0.05)
   
except Exception as e:
   print(e)
   sys.exit()
```