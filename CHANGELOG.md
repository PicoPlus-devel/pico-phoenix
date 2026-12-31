# CHANGELOG

**v0.5** adds a graphical menu, with settings that open over the running game, three color themes and a splash screen with a tune.

pico-phoenix: the arcade game Phoenix (Amstar, 1980) for RP2350 boards with HDMI/DVI output. Besides HDMI, LCD screens are supported, starting with the Fruit Jam Touch Deck and the PicoPocket handhelds.

# General Info

[Binaries for each configuration and PCB design are at the end of this page](#downloads___).

The game ROMs are not included. Copy MAME's `phoenix.zip` to `/roms/arcade/PHOENIX` on the SD card, as it is or unzipped. See the [README](https://github.com/PicoPlus-devel/pico-phoenix#game-data).

# v0.5

<img src="https://github.com/PicoPlus-devel/pico-phoenix/raw/main/docs/screenshots/graphical-menu.png" alt="The splash screen, the settings over a running game, the game's DIP switches and a message about the game files">

- **Settings.** The settings open in a panel, and the game stays visible behind it. The DIP switches of the game have a group of their own. The controller test and USB drive mode have a new look as well, and *System info* shows the version, the board and the free space. Changes are saved when the settings are closed, and the menu asks first when a change restarts the game.
- **Select button.** When the game is not on the SD card, Select now opens the settings, where you find USB drive mode. During the game, Select+Start still opens them.
- **Themes.** Choose Dark, Light or NES grey with *Theme* in the settings menu.
- **Splash screen.** A new splash screen, with a game playing on the arcade cabinet, a short 8-bit tune and a small firework. *Startup tune* in the settings menu turns it off.
- **Button clicks.** With *Button clicks* in the settings menu, a short click is heard when a button is pressed in the settings. It is off by default.
- **Messages.** The screen that says which files are missing has a new look.
- **PicoPocket.** The controller test in the settings menu shows the built-in buttons, and SELECT + UP leaves it. Before, it did not react and the board had to be switched off. The sound no longer drops out for a moment every few seconds.
- **SD card.** When the board was reset while it read the SD card, the card was sometimes not found until the next reset.

See [Graphical menu](https://github.com/PicoPlus-devel/pico-phoenix#graphical-menu).

# v0.4.1

- **PicoPocket and PicoPocket Royale.** The game now runs on these handhelds with a Raspberry Pi Pico 2, with their own display, buttons and speaker, standalone or started from pico-bootLoader. See [PicoPocket and PicoPocket Royale](https://github.com/PicoPlus-devel/pico-phoenix#picopocket-and-picopocket-royale) in the readme.

# previous changes

See [HISTORY.md](https://github.com/PicoPlus-devel/pico-phoenix/blob/main/HISTORY.md)

<a name="downloads___"></a>
## Downloads by configuration

Binaries for each configuration are listed below. Only RP2350 boards are supported (Pico 2, Pimoroni Pico Plus 2 and the boards below); there are no binaries for the RP2040 (Pico). Binaries for the Pico 2 also work on the Pico 2 W.

Wiring and assembly are the same as for the NES emulator; the Readme links go to the [pico-infonesPlus README](https://github.com/PicoPlus-devel/pico-infonesPlus#setup).

### Standalone boards

| Board | Binary | Readme |
|:--|:--|:--|
| Adafruit Metro RP2350 | [picoPhoenix_AdafruitMetroRP2350_arm.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_AdafruitMetroRP2350_arm.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#adafruit-metro-rp2350) |
| Adafruit Fruit Jam | [picoPhoenix_AdafruitFruitJam_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_AdafruitFruitJam_arm_piousb.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#adafruit-fruit-jam) |
| Adafruit Fruit Jam with the Fruit Jam Touch Deck | [picoPhoenix_AdafruitFruitJamTouchDeck_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_AdafruitFruitJamTouchDeck_arm_piousb.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#adafruit-fruit-jam) |
| PicoPocket and PicoPocket Royale with a Pico 2 | [picoPhoenix_PicoPocket_arm.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_PicoPocket_arm.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-phoenix#picopocket-and-picopocket-royale) |
| Waveshare RP2350-PiZero | [picoPhoenix_WaveShareRP2350PiZero_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_WaveShareRP2350PiZero_arm_piousb.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#waveshare-rp2040rp2350-pizero-development-board) |
| Olimex RP2040-PICO-PC with a Pico 2 | [picoPhoenix_OlimexPicoPC_arm.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_OlimexPicoPC_arm.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#olimex-rp2040-pico-pc) |
| Pico Computer 3 (PC3) | [picoPhoenix_PicoComputer3_arm.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_PicoComputer3_arm.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#pico-computer-3) |

### Breadboard

| Board | Binary | Readme |
|:--|:--|:--|
| Pico 2 | [picoPhoenix_AdafruitDVISD_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_AdafruitDVISD_pico2_arm.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#raspberry-pi-pico-or-pico-2-setup-with-adafruit-hardware-and-breadboard) |
| Pimoroni Pico Plus 2 | [picoPhoenix_AdafruitDVISD_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_AdafruitDVISD_pico2_arm.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#raspberry-pi-pico-or-pico-2-setup-with-adafruit-hardware-and-breadboard) |
| Adafruit Feather RP2350 with HSTX Port and TLV320DAC3100 I2S DAC | [picoPhoenix_AdafruitFeatherRP2350_TLV320DAC3100_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_AdafruitFeatherRP2350_TLV320DAC3100_arm_piousb.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-phoenix#supported-hardware) |

### PCB Pico 2 and Pimoroni Pico Plus 2

| Board | Binary | Readme |
|:--|:--|:--|
| Pico 2 | [picoPhoenix_AdafruitDVISD_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_AdafruitDVISD_pico2_arm.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#pcb-with-raspberry-pi-pico-or-pico-2-and-pimoroni-pico-plus-2) |
| Pimoroni Pico Plus 2 (PCB v2.6 and up, headers required) | [picoPhoenix_AdafruitDVISD_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_AdafruitDVISD_pico2_arm.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#pcb-with-raspberry-pi-pico-or-pico-2-and-pimoroni-pico-plus-2) |

PCB: [pico_nesPCB_v2.6.zip](https://github.com/PicoPlus-devel/pico-infonesPlus/releases/latest/download/pico_nesPCB_v2.6.zip)

### PCB Waveshare RP2350-Zero (PCB required)

| Board | Binary | Readme |
|:--|:--|:--|
| Waveshare RP2350-Zero | [picoPhoenix_WaveShareRP2350ZeroWithPCB_arm.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_WaveShareRP2350ZeroWithPCB_arm.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#pcb-with-waveshare-rp2040rp2350-zero) |

PCB: [Gerber_PicoNES_Mini_PCB_v2.0.zip](https://github.com/PicoPlus-devel/pico-infonesPlus/releases/latest/download/Gerber_PicoNES_Mini_PCB_v2.0.zip)

### PCB Waveshare RP2350-USBA with PCB

[Binary](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_WaveShare2350USBA_arm_piousb.uf2)

PCB: [Gerber_PicoNES_Micro_v1.2.zip](https://github.com/PicoPlus-devel/pico-infonesPlus/releases/latest/download/Gerber_PicoNES_Micro_v1.2.zip)

[Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#pcb-with-waveshare-rp2350-usb-a)

### PCB Waveshare RP2350-PiZero

| Board | Binary | Readme |
|:--|:--|:--|
| Waveshare RP2350-PiZero (*) | [picoPhoenix_WaveShareRP2350PiZeroLiuPCB_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_WaveShareRP2350PiZeroLiuPCB_arm_piousb.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#pcb-with-waveshare-rp2350-pizero) |

This binary is only for the RP2350-PiZero on this PCB. The PCB design is not yet available.

(*) If you fitted this board with PSRAM and it has a non-Winbond flash chip, apply the [flash_config fix](https://github.com/PicoPlus-devel/pico-infonesPlus#psram-with-a-non-winbond-flash-chip) before flashing the emulator.

### Pimoroni Pico DV

| Board | Binary | Readme |
|:--|:--|:--|
| Pico 2/Pico 2 w | [picoPhoenix_PimoroniDVI_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_PimoroniDVI_pico2_arm.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#raspberry-pi-pico-or-pico-2-setup-for-pimoroni-pico-dv-demo-base) |
| Pimoroni Pico Plus 2 | [picoPhoenix_PimoroniDVI_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_PimoroniDVI_pico2_arm.uf2) | [Readme](https://github.com/PicoPlus-devel/pico-infonesPlus#raspberry-pi-pico-or-pico-2-setup-for-pimoroni-pico-dv-demo-base) |

### SpotPear HDMI

| Board | Binary |
|:--|:--|
| Pico 2/Pico 2 w | [picoPhoenix_SpotpearHDMI_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_SpotpearHDMI_pico2_arm.uf2) |

### Murmulator M1

| Board | Binary |
|:--|:--|
| Pico 2/Pico 2 w | [picoPhoenix_MurmulatorM1_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_MurmulatorM1_pico2_arm.uf2) |

### Murmulator M2

| Board | Binary |
|:--|:--|
| Pico 2/Pico 2 w | [picoPhoenix_MurmulatorM2_arm.uf2](https://github.com/PicoPlus-devel/pico-phoenix/releases/latest/download/picoPhoenix_MurmulatorM2_arm.uf2) |

### pico-bootLoader

Phoenix is also part of the [pico-bootLoader](https://github.com/PicoPlus-devel/pico-bootLoader) SD-card bundle, in the Arcade category. Download the bundle from the pico-bootLoader releases page.
