## ONE_AXIS_VARIANT Setup

Single motor control with encoder feedback - default seetings setup for FFB WheelBase, change if your project is different

#### MCU Selection
```c
#define GD32F103Rx              1       // Uncomment if using GD32 MCU (108MHz)
                                        // Comment out for STM32F103 (72MHz)
```

### Encoder Configuration

```c
#define ENCODER_X
#define ENCODER_X_PPR              2048     // Your encoder pulses per revolution
#define ALIGNMENT_X_POWER          6553     // Sensor alignment voltage out of 16000 for HW & SW-PWM, out of 1000 for the others
```

### Motor Enable/Disable

```c
#undef MOTOR_LEFT_ENA                       // Disable left motor driver
#define MOTOR_RIGHT_ENA                     // Enable right motor only
```

### Current and Speed Limits

```c
#define I_MOT_MAX                  15       // [A] Maximum motor current
#define I_DC_MAX                   17       // [A] DC link current limit, (Above this value, current chopping is applied. To avoid this make sure that I_DC_MAX = I_MOT_MAX + 2A)  
#define N_MOT_MAX                  2000     // [rpm] Maximum motor speed
```

**Safety Tip**: Start with conservative limits (e.g., `I_MOT_MAX = 5A`) for initial testing, then increase gradually.

### Brake Resistor Setup

Choose **ONE** of the following options:

#### Option A: Internal Brake Resistor
Uses the left motor driver as a brake resistor (left motor must be disabled).

```c
#define INTBRK_L_EN                         // Enable internal brake on left driver
```

#### Option B: External Brake Resistor
Uses an external brake resistor connected positive psu supply in series with a mosfet/gate driver conntected to ground, can be a bts7960 for example if using with under 24v supply.

```c
#define EXTBRK_EN                           // Enable external brake resistor
#define EXTBRK_USE_CH3                      // Use channel 3 for brake control
// OR
//#define EXTBRK_USE_CH4                    // Use channel 4 for brake control
```

#### Brake Resistor Parameters

```c
#define BRAKE_RESISTANCE           300      // [Ohm × 100] Your resistor value
                                            // Example: 3.0Ω = 300, 2.2Ω = 220, enter slightly higher resistance then measured for example 3.0Ω instead of 2.2Ω to ensure adequate braking

#define BRKRESACT_SENS            40/20     // [A] Activation threshold (40mA typical), increase in 20mA steps if braking resistor gets warm while wheel is stationary

#define MAX_REGEN_CURRENT         0/20      // [A] Maximum regen current in 20mA steps
                                            // PSU: Set to 0/20 (0mA) 
                                            // Battery: Set how much regenative braking you want to allow 20/20 (20ma), 40/20(40ma) etc.
```

**⚠️ Critical Notes:**
- **PSU users MUST set `MAX_REGEN_CURRENT = 0/20`** to prevent voltage spikes
- If `BRKRESACT_SENS` is set too high it may cause over voltage in psu
- Add 10-20% safety margin to `BRAKE_RESISTANCE` value

### Control Input Selection

Choose your preferred input method:

```c
// Hardware PWM (best performance)
#define HW_PWM                     0        // Priority 0 (highest), HW pwm outputs to Right Motor
```

### Input Range Configuration

```c
#define PRI_INPUT1                 0, -16000, 0, 16000, 0  //Left Motor disabled
#define PRI_INPUT2                 2, -16000, 0, 16000, 0  //Right Motor Output
// Format: TYPE, MIN, MID, MAX, DEADBAND
//   TYPE: 0=Disabled, 1=Normal Pot, 2=Middle Resting, 3=Auto-detect
//   MIN/MAX: Input signal range
//   MID: Center position for middle-resting inputs
//   DEADBAND: Center deadzone width
```

### Motor Direction

```c
//#define INVERT_R_DIRECTION                // Uncomment to reverse motor direction
```
---

## TWO_AXIS_VARIANT Setup

Dual motor control with encoders on both motors - default setup is for ffb joystick or seat belt puller using Software pwm inputs on right side uart port and external brake resistor on PA2 left uart port

**Same setup as ONE_AXIS_VARIANT with a few differences:** 
- Both Encoders enabled (ofcourse to achive two axis you need two encoders)
- Both Motors enabled (ofcourse to achive two axis you need two motors)
- External brake resistor (left driver is used by left motor now)
- Software pwm(hardware pwm pin is used by encoder_y)
---

## Common Configuration (Both Variants)

### Control Type and Mode

```c
#define CTRL_TYP_SEL               FOC_CTRL // Field Oriented Control (recommended)
#define CTRL_MOD_REQ               TRQ_MODE // Torque mode (best for encoders)
```

**Control Modes:**
- `TRQ_MODE`: Torque control with freewheeling (recommended)
- `SPD_MODE`: Speed control with active velocity regulation
- `VLT_MODE`: Voltage control (fastest response, no feedback)

### Additional Features

```c
#define DIAG_ENA                   0        // Disable diagnostics (allows stall)
#### Motor Configuration
#define N_POLE_PAIRS                15      // Standard hoverboard motors: 15                                     
#define INACTIVITY_TIMEOUT         100      // Power-off timeout (minutes)
#define HOCP                                // BKIN Tim 1/8 Hardware over-current protection
#define BEEPER_OFF                          // Use led as buzzer
#define DC_LINK_WATCHDOG_ENABLE             // Enable voltage and current monitoring watchdog on vbus (turns off driver in case of large voltage spike above/under vbus and large negative or positive current flow spikes)
#define FIELD_WEAK_ENA             0        // Field weakening, set to 0 for disable
#define RATE                       32767    // Acceleration rate (32767 = fastest) Lower `RATE` values make acceleration smoother but slower. 
#define FILTER                     65535    // Input filtering (65535 = minimal) Lower `FILTER` values increase filtering (smoother but more lag).
```
---
