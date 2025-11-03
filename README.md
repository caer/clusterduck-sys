A work-in-progress Rust wrapper for the [ClusterDuck Protocol](https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol).

## "Hello, World!" Quick-Start (MacOS)

> For simplicity, these instructions assume a `Heltec Wi-Fi LoRa 32 V3.2` is being used.
> If using another board, substitute `local_heltec_wifi_lora_32_V3` for any of the
> `default_envs` in `vendor/ClusterDuck-Protocol/platformio.ini`.

1. Install [`platformio`](https://docs.platformio.org/en/latest/core/installation/index.html): `brew install platformio`

2. Clone the [`ClusterDuck-Protocol`](https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol.git) repo into `vendor/`:  `git clone https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol.git vendor/ClusterDuck-Protocol`

3. _Compile_ the ClusterDuck Protocol examples:
    - `EXAMPLE_DIR=Basic-Ducks/MamaDuck platformio run -d vendor/ClusterDuck-Protocol -e local_heltec_wifi_lora_32_V3`
    - `EXAMPLE_DIR=Basic-Ducks/DuckLink platformio run -d vendor/ClusterDuck-Protocol -e local_heltec_wifi_lora_32_V3`

4. Connect one of the dev boards to the computer.

5. List available boards' serial ports: `platformio device list`

6. `???` (guess which port belongs to the board).

7. _Upload_ one of the ClusterDuck Protocol examples, substituting `$PORT` for the port identified above (like `/dev/cu.usbserial-4 `):
    - "MamaDuck" (Leader Node): `EXAMPLE_DIR=Basic-Ducks/MamaDuck platformio run -d vendor/ClusterDuck-Protocol -e local_heltec_wifi_lora_32_V3 -t upload --upload-port $PORT`
    - "DuckLink" (Follower Node): `EXAMPLE_DIR=Basic-Ducks/DuckLink platformio run -d vendor/ClusterDuck-Protocol -e local_heltec_wifi_lora_32_V3 -t upload --upload-port $PORT`

8. _Attach_ a serial monitor to the board, substituting `$PORT` similarly to above: `platformio device monitor -p $PORT`

## License

Copyright © 2025 With Caer, LLC.

Licensed under the MIT license. Refer to [the license file](LICENSE.txt) for more info.