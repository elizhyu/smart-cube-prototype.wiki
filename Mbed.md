# Header Codes
## Libraries and Definitions

Include coding and IO devices libraries as well as define necessary constant(s).

```C
// Mbed device basis library
#include "mbed.h"
// Mbed official rtos library
#include "rtos.h"
// uLCD-144-G2 Library
#include "uLCD_4DGL.h"
// LSM9DS1 IMU Library
#include "LSM9DS1.h"
// π defined for pose calculation
#define PI 3.14159
```

## IO Declaration

Declare ports for IO devices.
```C
// ========================================================== 
// =========== Control board devices declaration ============
// ==========================================================
// USB UART interface
Serial pc(USBTX, USBRX);
// UART interface to ESP32 board
Serial ESP(p9, p10); // TX, RX
// I2C interface to LSM9DS1 pose sensor
LSM9DS1 IMU(p28, p27, 0xD6, 0x3C); // SDA, SCL

// ========================================================== 
// ============ FRONT panel devices declaration =============
// ==========================================================
// uLCD screen
uLCD_4DGL uLCD(p13,p14,p8); // TX, RX, RESET;
// RGB Notification LED
DigitalOut LED_R(p7); // red
DigitalOut LED_G(p5); // green
DigitalOut LED_B(p6); // blue

// ========================================================== 
// ========== RIGHT panel IO devices declaration ============
// ==========================================================
// Green status LEDs
DigitalOut LED_TL(p21); // top-left
DigitalOut LED_TR(p23); // top-right
DigitalOut LED_BL(p25); // bottom-left
DigitalOut LED_BR(p26); // bottom-right
// Pushbuttons
DigitalIn PB_TL(p22); // top-left
DigitalIn PB_TR(p24); // top-right
DigitalIn PB_BL(p29); // bottom-left
DigitalIn PB_BR(p30); // bottom-right
```
### Global Variables Declaration

Declare virtual Mutex to resolve RTOS multi-threading potential conflicts, and global variables used across threads.

```C
// ========================================================== 
// ============ RTOS multi-thread mutex locks ===============
// ==========================================================
Mutex usage_LCD;
Mutex usage_UART;

// ========================================================== 
// ============ Global variables declaration ================
// ==========================================================
// local variables storing pulled SNTP time  
int prev_min;
int min;
int year;
int month;
int date;
char day[3];
// status indication variables for shake and orientation
bool shake;
int orientation;
// notification flag
bool new_notification;
```

