# Bad Temper met KeebSupply Wireless Dongle

## Configuratie
De originele normal builds, persoonlijke keymap en hardwaredefinities zijn behouden.
De dongle gebruikt een Seeed Studio XIAO nRF52840 (`xiao_ble//zmk`).
De dongle is central; beide nice!nano-helften zijn peripherals.
Gebruik altijd `config/temper.keymap` voor keymapwijzigingen: de dongle-keymap
importeert dit bestand. ZMK Studio draait op de dongle.

De dongle-overlay deelt de fysieke layout (`temper-layouts.dtsi`) met de helften.
De matrix transform is onveranderd overgenomen; houd die bij toekomstige
matrixwijzigingen in beide overlays gelijk. De dongle heeft een mock kscan
en geen GPIO-matrix of OLED. Deep sleep is uitgeschakeld op de USB-dongle.
De bestaande host-BLE-, output- en Studio-bindings zijn behouden.

## Build
Upload de nieuwe/gewijzigde bestanden naar je fork (bij voorkeur op een
aparte branch), commit, en controleer alle zeven jobs in GitHub Actions.
Download vervolgens het samengevoegde firmware.zip-artifact.

| Firmware | Apparaat |
|---|---|
| temper_left_peripheral.uf2 | Linkerhelft, nice!nano |
| temper_right_peripheral.uf2 | Rechterhelft, nice!nano |
| temper_dongle.uf2 | Dongle, XIAO |
| settings_reset-nice_nano__zmk-zmk.uf2 | Reset voor beide nice!nano-helften |
| settings_reset_xiao_ble.uf2 | Reset voor XIAO-dongle |
| temper_left-nice_nano__zmk-zmk.uf2 | Normale linkerhelft (zonder dongle) |
| temper_right-nice_nano__zmk-zmk.uf2 | Normale rechterhelft (zonder dongle) |

## Flash pas als de dongle beschikbaar is
1. Bewaar de bekende werkende originele firmware. Zorg dat je alle drie de
   apparaten in bootloader-modus kunt zetten, ook de linkerhelft.
2. Schakel de andere apparaten uit. Zet elk apparaat afzonderlijk in bootloader,
   flash de bijbehorende settings-reset-UF2 en laat deze opstarten.
   Herhaal voor alle drie de apparaten. Dit wist oude bonds en Studio-wijzigingen
   die niet in de bron-keymap zitten.
3. Flash op de beide helften hun eigen peripheral-UF2 (niet de normale build).
   Houd de helften uit tot alle apparaten zijn geflasht.
4. Flash temper_dongle.uf2 op de XIAO. Sluit de dongle via USB aan.
5. Zet de linker- en rechterhelft aan. Ze horen automatisch met de dongle
   te koppelen; eventueel beide kort uit- en weer aanzetten.
6. Test beide helften in een teksteditor. Ubuntu en macOS zien de dongle als
   USB-toetsenbord, zonder BLE-hostkoppeling. Kies USB-output indien nodig:
   houd Esc/NAV vast, houd Q vast en tik A. Voor Studio: Esc/NAV + Q + Y.

## Terug naar de normale opstelling
Flash settings-reset op beide helften, zet de dongle uit, flash de originele
normale linker- en rechterfirmware en koppel opnieuw met de host. Zonder
dongle werken de peripheral builds niet zelfstandig als toetsenbord.

## Status
Statische controle uitgevoerd; de bronbestanden zijn nog niet gecompileerd
met de GitHub Actions/Zephyr-toolchain en de fysieke hardware is nog niet getest.
De fork gebruikt ZMK main zoals eerder; die versie is niet gewijzigd of gepind.

Officiële documentatie: https://zmk.dev/docs/hardware-integration/dongle
