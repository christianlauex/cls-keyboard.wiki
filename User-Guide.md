How to use the CLS Keyboard.

___

## Table of Contents

* **[Setting Up the CLS Keyboard](#setting-up-the-cls-keyboard)**
    * [Build and Assemble the Keyboard](#build-and-assemble-the-keyboard)
	* [Connect the Keyboard](#connect-the-keyboard)
	* [Choose OS Mode](#choose-os-mode)
	* [Setup VIA for Key Remapping](#setup-via-for-key-remapping)
* **[Using the CLS Keyboard](#using-the-cls-keyboard)**
	* [Typing](#typing)
	* [Layers and Keymap](#layers-and-keymap)
	* [Media, Volume and Brightness Controls](#media-volume-and-brightness-controls)
	* [Mouse Controls](#mouse-controls)
	* [Windows and macOS Modes](#windows-and-macos-modes)
	* [LED Indicator](#led-indicator)
	* [Key Remapping](#key-remapping)
* **[Using the CLS Keyboard (Advanced)](#using-the-cls-keyboard-advanced)**
	* [Erase Memory](#erase-memory)
	* [Factory Reset](#factory-reset)
	* [Flash Firmware](#flash-firmware)
	* [Bootloader Mode](#bootloader-mode)
	* [Custom Firmware](#custom-firmware)

___

## Setting Up the CLS Keyboard

### Build and Assemble the Keyboard

Refer to the [Build Guide](Build-Guide) and [Assembly Guide](Assembly-Guide).

### Connect the Keyboard

Use a suitable cable to connect the keyboard USB C port and your device.

### Choose OS Mode

By default, the CLS keyboard operates in Windows mode. If you are connected to a Windows device, the keyboard will work as expected. But if you are using macOS, you may want to [change to macOS mode](#windows-and-macos-modes).

### Setup VIA for Key Remapping

If you intend to remap keys or create custom macros, you will need to [setup VIA on your connected device](#key-remapping).

___

## Using the CLS Keyboard

### Typing

![layout](assets/touchtype.png)

The CLS is designed around the concept of [touch-typing](https://www.uow.edu.au/student/support-services/academic-skills/online-resources/technology-and-software/typing). The main keys of the keyboard can be grouped into 8 columns for 8 of your fingers. Each finger should only type the keys in its column.

Learning to touch-type like this will help you master the CLS keyboard and type faster in general.

### Layers and Keymap

The keymap contains the layers and function of each key. The functions change depending on the current layer activated.

![keymap](assets/keymap.png)

### Media, Volume and Brightness Controls

Control media, volume and brightness from the keyboard.

**Using the Keys**

&emsp;**1.**

![keymap pinky](assets/keymap_right_pinky.png)

&emsp;**2.**

![keymap media control](assets/keymap_media_control.png)

### Mouse Controls

Use the mouse from the keyboard.

**Using the Keys**

&emsp;**1.**

![keymap mouse control](assets/keymap_mouse_control.png)

### Windows and macOS Modes

Change OS modes to use the native OS modifiers on the keyboard.

![keymap os modifiers](assets/keymap_os_modifiers.png)

<!-- | Mode    | Native OS Modifier |
| ------- | ------------------ |
| Windows | `win` `alt`        |
| macOS   | `option` `command` | -->

**Changing OS Modes**

&emsp;**1.**

![keymap os switch](assets/keymap_os_switch.png)

### LED Indicator

The CLS keyboard has a LED indicator under the spacebar to display the connected device and keyboard statuses.

**Caps Lock Indication**

| Color | Effect | Description  |
| ----- | ------ | ------------ |
| White | Solid  | Caps lock on |

**OS Mode Change Indication**

| Color | Effect | Description  |
| ----- | ------ | ------------ |
| Azure | Blink  | Windows mode |
| Pink  | Blink  | macOS mode   |

**Adjusting Indicator Brightness**

&emsp;**1.**

![keymap pinky](assets/keymap_right_pinky.png)

&emsp;**2.**

![keymap os switch](assets/keymap_led_indicator.png)

### Key Remapping

Customise and change the default functions of the keys.

**Using VIA**

&emsp;**1A. Open VIA**

Open the VIA web app from [usevia.app](https://usevia.app) or open the [desktop app](https://github.com/the-via/releases/releases/tag/v3.0.0).

![via home page](assets/via_open.png)

&emsp;**1B. Setup VIA**

> [!TIP]
> You only need to setup VIA once on your connected device. Subsequently, VIA will work with the keyboard seamlessly.

&emsp;&emsp;**a. Open the design tab**

![via design tab](assets/via_design_tab.png)

&emsp;&emsp;**b. Click "Load" and upload `via.json`**

Download `via.json` from the [Kitsune PCB Firmware Repository](https://github.com/christianlauex/qmk-keyboard-kitsune/blob/master/keymaps/via/via.json)

![via load draft definition](assets/via_upload.png)

&emsp;**2. Select and connect device**

<!-- ![via connect device](assets/via_connect.png) -->

<img alt="via connect device" src="assets/via_connect.png" width="500">

&emsp;**3. Select key**

![via select key](assets/via_select_key.png)

&emsp;**4. Select new function**

![via select function](assets/via_select_function.png)

___

## Using the CLS Keyboard (Advanced)

### Erase Memory

Resets the keymap to the defaults of the loaded firmware.

**Erasing Memory**

&emsp;**1. Disconnect cable from keyboard**

&emsp;**2. Hold key in the top left corner**

&emsp;**3. Connect cable to keyboard**

&emsp;**4. Release key**

&emsp;**5. Disconnect cable from keyboard**

&emsp;**6. Connect cable to keyboard**

### Factory Reset

Reset all settings to the factory defaults.

> [!TIP]
> If you have not flashed custom firmware onto the keyboard, [erasing memory](#erase-memory) is equivalent to a factory reset

**Factory Resetting**

&emsp;**1. [Enter bootloader mode](#flash-firmware)**

&emsp;**2. [Flash firmware](#bootloader-mode)**

&emsp;**3. [Erase memory](#erase-memory)**

### Flash Firmware

Default firmware can be downloaded from the [Kitsune PCB Firmware Repository](https://github.com/christianlauex/qmk-keyboard-kitsune/blob/master/keymaps/via/via.json)

**A. Using QMK Toolbox (Recommended)**

&emsp;**1. Open [QMK Toolbox](https://qmk.fm/toolbox)**

&emsp;**2. [Enter bootloader mode](#flash-firmware)**

&emsp;**3. Click “Open”**

&emsp;**4. Open firmware file**

&emsp;**5. Click “Flash”**

**B. Using SWD Programming Pins**

&emsp;**1. Disconnect cable from keyboard**

&emsp;**2. Connect all debugger SWD pins to all Kitsune board SWD Programming Pins (3V3, SWD, SWC, GND)**

&emsp;**3. Use debugging software to flash firmware file (e.g. OpenOCD, STM32CubeProgrammer)**

### Bootloader Mode
 
Puts the board into a state that accepts flashing of new firmware. In this mode, the board will be exposed as the DFU device `STM32 BOOTLOADER`.

**A. Using Keycode in Layout**

&emsp;**1.**

![keymap bootloader](assets/keymap_bootloader.png)

**B. Using Bootmagic Reset**

&emsp;**1. Disconnect cable from keyboard**

&emsp;**2. Hold key in top left corner**

&emsp;**4. Connect cable to keyboard**

&emsp;**5. Release key**

**C. Using Physical Bootloader Button**

&emsp;**1. Disconnect cable from keyboard**

&emsp;**2. Remove spacebar keycap**

&emsp;**3. Hold push button (SW1/ BOOT)**

&emsp;**4. Connect cable to keyboard**

&emsp;**5. Release push button**

>[!NOTE]
> **A.** and **B.** may not work if you have changed the keymap or flashed custom firmware. **C.** will always work.

### Custom Firmware

Refer to the [Kitsune PCB Firmware Repository](https://github.com/christianlauex/qmk-keyboard-kitsune/blob/master/keymaps/via/via.json)