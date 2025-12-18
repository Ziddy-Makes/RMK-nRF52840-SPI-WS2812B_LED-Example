# RMK-nRF52840-SPI-WS2812B_LED-Example

This repository demonstrates how to drive WS2812B (or SK6812MINI-E) RGB LEDs using SPI on the nRF52840 microcontroller in an embedded Rust keyboard firmware project.

## Overview

The project uses the nRF52840's SPI peripheral to generate the precise timing signals required by WS2812B LEDs. Instead of using bit-banging or dedicated PWM timers, this implementation leverages SPI at 4MHz to efficiently drive the LED data protocol.

| BLE Pairing Animation                                   | Boot Animation                           |
|---------------------------------------------------------|------------------------------------------|
| ![BLE Pairing Animation](docs/BLE_PARING-ANIMATION.gif) | ![Boot Animation](docs/BOOT-ANIMATION.gif) |

## How SPI is Used for WS2812B LEDs

### Why SPI?

WS2812B LEDs require a specific timing protocol where each bit is encoded as either a "0" or "1" based on pulse width:
- **Bit "0"**: Short high pulse (~0.3µs) followed by long low pulse (~0.9µs)
- **Bit "1"**: Long high pulse (~0.6µs) followed by short low pulse (~0.6µs)

The `ws2812-spi` crate converts RGB color data into SPI bit patterns that match these timing requirements when transmitted at 4MHz. This approach is more efficient than bit-banging and doesn't require dedicated PWM timers.

### Hardware Configuration

**SPI Peripheral Setup:**
- **SPI Instance**: SPI3 (`SPIM3`)
- **Frequency**: 4MHz (configured in `main.rs` line 252)
- **Pins**:
  - **MOSI/Data**: `P0_26` - Connected to the first WS2812B LED's data input
  - **SCK**: `P0_28` - SPI clock (used internally by the protocol)
  - **MISO**: `P0_21` - SPI master out (not used for LEDs, but required for SPI configuration)

**Power Control:**
- **Power Pin**: `P0_25` - Controls a PMOS high-side switch
  - **High**: LED power enabled
  - **Low**: LED power disabled (saves battery when LEDs aren't needed)

**LED Configuration:**
- **Number of LEDs**: 9 (arranged in a 3×3 grid)
- **LED Type**: WS2812B or SK6812MINI-E
- **Connection**: First LED connected to `P0_26`, subsequent LEDs daisy-chained

### Implementation Details

#### 1. SPI Initialization (`main.rs`)

```rust
let mut spim_config = spim::Config::default();
spim_config.frequency = spim::Frequency::M4;  // 4MHz

let spim = spim::Spim::new(p.SPI3, Irqs, p.P0_21, p.P0_28, p.P0_26, spim_config);
let ws2812 = Ws2812::new(spim);
```

The SPI is configured at 4MHz, which is the optimal frequency for generating WS2812B timing signals on the nRF52840.

#### 2. Startup Animation (`src/led/startup_animation.rs`)

On boot, the firmware runs a startup animation:
- Powers on the LEDs via the MOSFET control pin
- Creates a wave effect by lighting LEDs sequentially from first to last
- Flashes all LEDs white
- Turns off LEDs and powers down to save battery

#### 3. Status LED Controller (`src/led/status_controller.rs`)

The `StatusLedController` provides visual feedback for:
- **BLE Connection Status**: 
  - Blue blinking LED (at profile index) when advertising
  - Green flash (4 times) when connected
- **Battery Level**: 
  - Shows battery percentage as a bar (1-9 LEDs)
  - Red for <30%, green otherwise
  - Triggered by pressing the User7 key (BAT_CHK)

The controller implements the RMK `Controller` trait, allowing it to respond to keyboard events and BLE state changes.

### Key Libraries

- **`ws2812-spi`**: Converts RGB color data into SPI-compatible bit patterns
- **`smart-leds`**: Provides the `SmartLedsWrite` trait for sending color data to LEDs

### Power Management

The firmware implements power-saving features:
- LEDs are powered off when not in use (via `P0_25` MOSFET control)
- Power is only enabled during:
  - Startup animation
  - BLE status indication
  - Battery level display
  - User-triggered LED operations

This is crucial for battery-powered keyboards, as WS2812B LEDs can consume significant power when all are lit.


| ![LED Array Schematic](docs/LED_ARRAY_SCH.png) | ![MOSFET Power Switch Schematic](docs/LED_VCC-MOSFET-PWR-SW-SCH.png) |
|:----------------------------------------------:|:--------------------------------------------------------------------:|
|      LED Array Schematic                       |    MOSFET Power Switch for LED_VCC                                   |




## Usage Example

```rust
// Create LED array with colors
let mut data = [RGB8::default(); NUM_LEDS];
data[0] = RGB8 { r: 255, g: 0, b: 0 };  // Red
data[1] = RGB8 { r: 0, g: 255, b: 0 };  // Green

// Power on LEDs
power_pin.set_high();

// Send data to LEDs
ws2812.write(data.iter().cloned()).await;

// Power off when done (optional, for power saving)
power_pin.set_low();
```

## See Also

- [About the ZM9K-BLE R5.3 Board](docs/ABOUT-ZM9K-BLE-R5.3.md) - Hardware details and pinouts
