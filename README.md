# Flying Carpet

Runs a repeating stepper sequence with signed moves, direction changes and pauses.

[Flying Carpet on mini-fair](https://mini-fair.com/en/model/flying-carpet/)

[Building instructions](https://mini-fair.com/wp-content/uploads/2025/10/Anleitung_Fliegender_Teppich.pdf) · [Wiring diagram](https://mini-fair.com/wp-content/uploads/2025/10/wiring_fliegender_teppich.pdf) · [STL files on Cults3D](https://cults3d.com/en/3d-model/game/fairground-ride-in-h0-flying-carpet-fliegender-teppich)

## Build and upload

1. Copy [`fliegender_Teppich.ino`](fliegender_Teppich.ino) into a folder named `fliegender_Teppich` and open it in the Arduino IDE.
2. In Boards Manager, install the package for the board specified in the wiring diagram. Select your board and serial port under **Tools**.
3. Install **Stepper** from Library Manager. Click **Verify** and then **Upload**. Leave the motor supply disconnected during upload.

## Pin assignments

These are the pin numbers used by the sketch. Use the model documentation for the power supply and complete wiring.

| Arduino pin | Connection |
| --- | --- |
| D8, D10, D9, D11 | Stepper constructor order |

## Configuration

The `steps` and `delays` arrays pair each signed move with its subsequent pause in milliseconds. Keep both arrays the same length. The sketch is configured for 2,048 steps per revolution.

## License

The original mini-fair firmware and repository documentation are covered by the [MIT License](LICENSE). See [third-party notices](THIRD_PARTY_LICENSES.md) for the Arduino platform and libraries. Downloadable model files follow the terms on their own listing.
