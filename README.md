# NULLLAB LoRa-Nano · 915 MHz

[Quick start](#quick-start) · [Pin guide](#pin-guide) · [Radio settings](#radio-settings) · [Hardware](#hardware) · [Troubleshooting](#troubleshooting)

LoRa-Nano combines an Arduino Nano–compatible ATmega328P and a Semtech SX1262 radio on a 48 × 18 mm board. Use it to send short messages, switch events or sensor readings directly between boards without Wi-Fi or a gateway. The processor and radio are already wired together.

## Quick start

Send a message between two LoRa-Nano boards using **SimpleTx** and **SimpleRx** from Mitch Davis’s **LoraSx1262 1.0.0** library. Both sketches are available in Arduino IDE. You can leave their code unchanged.

> [!IMPORTANT]
> With power disconnected, align each 915 MHz antenna plug over the small round **ANT** connector and press straight down. Attach both antennas before powering the boards. Check local frequency, power and airtime rules before transmitting. The examples use 915 MHz by default.

### 1. Install the library

1. Open [Arduino IDE](https://www.arduino.cc/en/software/). In **Boards Manager**, install **Arduino AVR Boards** if needed.
2. Open **Library Manager** and search for `LoraSx1262`. Select **LoraSx1262 by Mitch Davis**, choose **1.0.0** and click **Install**.
3. Open **File → Examples → LoraSx1262 → Basic**. Look for both **SimpleRx** and **SimpleTx**. Choose **Basic** without a final “s”.

### 2. Set up the receiver

Connect board A to your computer with a USB-C data cable. Open **SimpleRx**, then check these settings in the **Tools** menu.

| Setting | Selection |
| --- | --- |
| Board | Arduino AVR Boards → Arduino Nano |
| Processor | ATmega328P |
| Port | The port that appears when you connect board A |

Click **Upload**. Open **Serial Monitor** at **9600 baud**. Press RESET to see the startup message again. You should see `Booted` followed by silence until a packet arrives. If you see `Failed to initialize radio`, [check the hardware](#troubleshooting) before proceeding.

**Only one board?** You can complete this step to check uploading and radio initialization. To verify reception, you need a second compatible transmitter.

### 3. Start the transmitter

Connect board B with its own antenna attached. Open **SimpleTx**, select **Arduino Nano → ATmega328P** and choose **board B’s port**. Upload the sketch. Keep both boards powered. No jumper wires are needed between them.

If you have only one USB port, program B first, move it to a USB power supply, then connect and program A.

### 4. Check the received message

Return to **board A’s port** and open Serial Monitor at **9600 baud**. The examples produce the following output, with the long message shortened here.

| Board | Library example | Expected serial output |
| --- | --- | --- |
| A · Receiver | [SimpleRx](https://github.com/thekakester/Arduino-LoRa-Sx1262/blob/2e8bc569b10d223f6d108a4ee363e02de22410ef/examples/Basic/SimpleRx/SimpleRx.ino) | `Received: Hello world. …` |
| B · Transmitter | [SimpleTx](https://github.com/thekakester/Arduino-LoRa-Sx1262/blob/2e8bc569b10d223f6d108a4ee363e02de22410ef/examples/Basic/SimpleTx/SimpleTx.ino) | `Transmitting... Done!` |

**A matching message on A confirms the wireless link.** B prints `Done!` after the transmit call without waiting for an acknowledgment. The sender pauses one second after each transmission and repeats while powered. Disconnect B when you finish testing.

To try your own message, save a copy of **SimpleTx** and replace only the text inside the quotation marks on the `payload` line. Upload it to B again. A should print the new text without any receiver changes.

## Pin guide

![LoRa-Nano viewed from above with USB-C on the left. Seven blue markers identify the SX1262 connections.](assets/pins.png)

The header pins below are wired to the radio. **Leave them free when adding sensors.** The table follows the photo from left to right, with USB-C on the left.

| Row | Nano pin | SX1262 signal | Function |
| --- | --- | --- | --- |
| Upper | D12 | MISO | Data from the radio |
| Upper | D11 | MOSI | Data to the radio |
| Upper | D7 | NSS | Chip select |
| Upper | D5 | DIO1 | Radio interrupt |
| Upper | D3 | BUSY | Radio busy status |
| Lower | D13 | SCK | SPI clock |
| Lower | A0 | NRESET | Radio reset |

**Where can I connect a sensor?**

- Use **D2** for a switch or **A1** for an analog signal. D4, D6, D8, D9 and D10 are other digital options.
- For I²C, connect **A4 to SDA** and **A5 to SCL**. Share ground and check the module’s supply and logic voltage. The Nano uses 5 V logic.
- A1–A7 accept analog inputs. A6 and A7 are analog-only. A4 and A5 are occupied when using I²C. D0 and D1 share the USB serial connection.

## Radio settings

For your first test, leave both sketches at their defaults. The library starts at **915 MHz** with `PRESET_DEFAULT` (250 kHz bandwidth, spreading factor 7, coding rate 4/5). If you change the frequency or preset, make the same change on both boards. Keep the packet format and sync word aligned as well.

| Library call | Purpose |
| --- | --- |
| `radio.begin()` | Initialize the SX1262 and check SPI communication. A return value of `false` indicates a failure. |
| `radio.transmit(data, length)` | Send up to 255 bytes. Shorter messages spend less time on air. |
| `radio.lora_receive_async(buffer, size)` | Poll for a packet while the sketch continues doing other work. |
| `radio.lora_receive_blocking(buffer, size, timeout)` | Wait for a packet or a timeout. |
| `radio.configSetFrequency(hz)` | Set the carrier frequency in hertz, for example `915000000L`. |
| `radio.configSetPreset(preset)` | Select `PRESET_DEFAULT`, `PRESET_FAST` or `PRESET_LONGRANGE`. |

The SX1262 is half-duplex. It can transmit or receive at a given moment. For several sensor nodes sharing one receiver, stagger transmissions to reduce collisions.

## Hardware

| Item | Specification |
| --- | --- |
| Processor | ATmega328P · 16 MHz · 32 KB flash including bootloader · 2 KB SRAM |
| Radio | Semtech SX1262 · 915 MHz board variant |
| Antenna | External 915 MHz FPC antenna · IPEX 1 connector |
| USB | USB-C · CH340G USB-to-serial bridge |
| Power | USB-C 5 V or VIN 6–12 V · use USB for the first test |
| Board size | 48 × 18 mm |

**Can I use this with LoRaWAN or Meshtastic?** These sketches exchange plain, unencrypted point-to-point LoRa packets. They do not join a LoRaWAN network or implement the Meshtastic protocol. Matching the radio chip and frequency alone does not establish compatibility. Keep sensitive data out of the examples.

## Troubleshooting

| Symptom | First checks |
| --- | --- |
| No serial port | Try a known data cable and a direct USB port. Check whether the operating system detects the CH340G. See the [driver guide](https://docs.emakefun.com/#/zh-cn/driver/ch340_driver/ch340_driver). |
| Upload fails with `avrdude` sync errors | Close other serial tools, disconnect devices from D0/D1 and verify the port. If needed, try **Tools → Processor → ATmega328P (Old Bootloader)**. |
| `LoraSx1262.h` missing | Install LoraSx1262 by Mitch Davis in Library Manager, then reopen the Basic example. |
| Blank or unreadable output | Select the correct port, set 9600 baud and press RESET. |
| Failed to initialize radio | Power down, remove external wiring, reconnect USB and reset the board. Check the seven reserved pins first. |
| No packets arrive | Check both antennas with power off. Use Basic → SimpleRx on A and Basic → SimpleTx on B. Check A’s port at 9600 baud. Test a few metres apart with a clear path. |

## Resources and support

[Original board guide (Chinese)](https://docs.emakefun.com/#/zh-cn/arduino_products/nano/lora-nano/README_zh) · [Schematic (PDF)](https://docs.emakefun.com/zh-cn/arduino_products/nano/lora-nano/schematic/LORA_NANO.pdf) · [Nano pin reference (PDF)](https://docs.arduino.cc/resources/pinouts/A000005-full-pinout.pdf) · [Driver source and license](https://github.com/thekakester/Arduino-LoRa-Sx1262)

The LoraSx1262 driver and its examples by Mitch Davis are distributed separately under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Review its terms before commercial use.

For help, email [support@null-lab.com](mailto:support@null-lab.com) with your operating system, IDE version, processor selection, sketch name and full serial output or upload error.
