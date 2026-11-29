# Complete Projects

A set of finished Arduino projects. Each project is a single sketch in its own folder. Most are written for an Arduino UNO, and the comments in each sketch cover the wiring.

Libraries used: ezButton, Adafruit GFX, Adafruit SH110X (for the OLED projects), and MCUFRIEND_kbv with Adafruit TouchScreen (for the TFT projects).

## Projects

Door_Alarm_using_Ultrasonic_Sensor
An ultrasonic sensor watches across a doorway. If anything is detected closer than the doorway width (set to 118 cm), an LED flashes and a buzzer alternates between two tones.
I made this because my cat kept coming into my room and peeing on my bed. Problem solved.

Electronic_Arduino_Dice
A dice made from 7 LEDs laid out like the spots on a die. Shaking the tilt switch runs a slowing-down animation, then shows a random number from 1 to 6.

OLED_SH1106_Catch_Game
A game on a 128x64 SH1106 OLED. An ultrasonic sensor is the controller: you move your hand or the sensor along a wall to move a basket left and right and catch falling fruit. It has a score, 3 lives, levels that get faster, and a start/restart button and buzzer sounds.

OLED_SH1106_Catch_Game_Improved_Graphics
The same game with better graphics and extra features: a basket sprite, round food, a level progress bar, a pause screen when the sensor loses its range, and a startup tune. The comments at the top describe building it as a standalone handheld on two breadboards with a bare ATmega328P chip and a 9V battery.

Pixel_art_with_OLED_screen
A pixel drawing tool for the SH1106 OLED. Four buttons move the cursor, one button toggles between drawing and erasing, one clears the screen, and a switch changes between small and large cursor steps.

Serial_Monitor_Password_Controlling_relay
Toggles a relay on and off when the correct password is typed into the Serial Monitor. Five wrong attempts in a row locks you out for 20 minutes.

TFT_Clock_without_RTC_module
A clock for a 3.5 inch touchscreen TFT shield that keeps time using the Arduino's own timer instead of an RTC module. It shows the time, day and date, has a night mode button, and a touch settings menu to set the time, date, day and 12 or 24 hour format.

TFT_Color_Drawing
A touchscreen drawing program for the same 3.5 inch TFT shield. It has 8 colours, 6 brush sizes from 1 to 11 pixels, an eraser and a clear button.
