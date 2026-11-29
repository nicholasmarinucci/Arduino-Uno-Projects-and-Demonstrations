# Demonstrations

Small Arduino demo sketches for trying out individual parts and techniques, such as displays, servos, sensors and buttons. There are 35 demos, each a single sketch in its own folder. Most are written for an Arduino UNO, and the wiring is noted in the comments of each sketch.

Libraries used: LiquidCrystal, Servo and SPI (built in), ezButton, Adafruit GFX, Adafruit SH110X, Adafruit NeoPixel, MCUFRIEND_kbv and Adafruit TouchScreen.

## Buttons

Button_Debouncer_and_toggler
Two debounced buttons each toggle their own LED on and off.

Debouncing_2_Buttons_LED_Control
A debounced button toggles an LED. Only one button is set up in this version, even though the name says two.

## Servos

Controlling_Servo_No_Libraries
Sweeps a servo back and forth by generating the 50 Hz control pulses by hand instead of using the Servo library. The comments explain how servo signals work.

Control_Servo_With_2_Buttons
Two buttons move a servo up or down in 5 degree steps.

Controlling_2_Servos_Sketch
Sweeps two servos one after the other.

Controlling_a_continous_servo
Controls a continuous rotation servo from the Serial Monitor: turn left or right (slow or fast) and stop, with a calibration value for the stop position.

Controlling_Continous_and_positional_servos
Controls a continuous servo and a positional servo at the same time from the Serial Monitor. Type a number from 1 to 9 to point the positional servo at that mark on a scale.

Controlling_Servo_With_Rotary_encoder
A rotary encoder sets the servo angle, and pushing the knob resets it to 90 degrees.

Controlling_Servo_With_Rotary_encoder_WITH_LCD
The same, but the angle is shown on a 16x2 LCD, with an "Angle limit!" warning above 180.

Controlling_Servo_with_Infared_Sensor
An infrared sensor reading sets the servo angle, and the angle is shown on the LCD.

## 16x2 LCD

LCD_Functions_Arduino
Shows text and custom characters, then blinks the display, scrolls it left and right, and blinks the cursor.

Custom_Characters_on_16x2_LCD
Shows a set of custom characters (lock, music note, happy face, bell, speaker, creeper and smiley) plus a larger picture made from four characters.

Animating_Images_on_16x2_LCD
A custom-character picture that changes with a sensor reading: "I am Awake! hi!" or "I am Asleep zzz".

Animating_Images_on_16x2_LCD_version_2
A virtual cat on the LCD. Triggering the sensor ("patting" the cat) makes it meow.

Stick_Figure_walking_across_16x2_LCD
A stick figure walks across the LCD, then jumps back to the start.

Fan_Speed_Conrol_With_Rotary_Encoder_and_LCD
A rotary encoder sets a DC fan's speed from 0 to 10, shown on the LCD. Pushing the knob switches the fan direction.

## OLED (SH1106)

Displaying_info_on_OLED
Shows the raw readings from analog pins A0 to A3.

Arduino_Voltmeter_Using_ADC
A 4 channel voltmeter. Shows the voltage (0 to 5 V) on A0 to A3 on the OLED, averaging several readings for stability.

Reading_Internal_CPU_temp_of_ATMEGA328P
Reads the ATmega328P's internal temperature sensor and shows the raw value on the OLED and over serial.

Fonts_on_OLED_display_demo
Shows the Adafruit GFX font styles (sans, serif, mono, bold, italic) and then inverts the screen.

OLED_SH1106_Functions_I2C_Arduino
A tour of the display functions: text, inverting, shapes, random pixels, a bitmap image, text sizes, scrolling, blinking, a moving pixel and contrast changes.

OLED_Typing
Text typed into the Serial Monitor appears on the OLED. Commands: Clear, Invert, Noninvert, Increase size and Decrease size.

Image_Animation_on_OLED
A 32x32 turtle bitmap walks around the edge of the screen, facing the direction it is moving. Bitmaps made with image2cpp.

## TFT (3.5 inch shield)

TFT_Display_demo
Cycles through a splash screen showing the detected driver, shapes, lines, pixels, text and inverted colours.

TFT_Text_Fonts_Demo
Prints a line in each of the 8 Adafruit GFX font styles.

TFT_Bitmap_Display_Demo
Tiles an 80x64 colour bitmap of a blue car across the whole screen.

TFT_Random_Color_Generator
Fills the screen pixel by pixel with random colours.

TFT_Touchscreen_Demo
Draws a dot wherever the screen is touched and prints the raw and mapped coordinates and pressure over serial.

## LEDs

Controlling_a_4x8_LED_Matrix
Scrolls a small image back and forth across a 4x8 LED matrix, driven directly from the pins.

NeoPixel_1x8_LED_Strip_demo
Fills an 8 LED NeoPixel strip with a random colour one LED at a time, then fades it out.

NeoPixel_16x16_Grid_Demo
Shows a colour gradient on a 16x16 NeoPixel grid that fades out and back in. The grid needs to be wired progressively, not in a serpentine pattern, as explained in the comments.

## Sensors and other

Analog_Joystick_Demo
Prints the joystick X and Y position (-100 to 100), whether it is pushed, and its direction over serial.

Infared_light_sensor_test_sketch
Prints "Obstacle detected" or "Sensor clear" from an infrared sensor.

Automatic_light_sensor_switch_with_ultrasonic_sensor
An ultrasonic sensor turns a relay on for one minute when something is detected within 3 metres.

EPK4131_Digpot_Control
Controls an EPK4131 digital potentiometer over SPI, ramping the wiper from 0 to 255 and back.
