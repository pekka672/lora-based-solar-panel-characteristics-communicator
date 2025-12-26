# lora based solar panel characteristics communicator
At the core was our custom voltage sensor, designed to be adjustable for different PV panels:
 🔹 12V panels (21V–24V OCV)
 🔹 24V panels (36V–44V OCV)
 🔹 48V panels (60V–72V OCV)
Built using an HCPL-7840 optocoupler, LM358 op-amp, and ADS1115 ADC, the sensor used a high-impedance voltage divider (1MΩ + 47kΩ pot) for adaptability. Current sensing was handled by an ACS712 20A Hall effect sensor.
With LoRa integration, we ensured real-time remote monitoring. Testing on a breadboard wasn’t perfect—noise errors were present, but the concept worked. Now, we’re finalizing a PCB version, refining trace routing and power/ground planes in KiCad and FreeRouting.
We also started integrating an MPU6050 IMU for concept testing of dual-axis tracking, using predetermined sun paths and EPW data to improve efficiency—an exciting work in progress.
This project was recognized at GENESIS 2025, securing Runner-up at the student project/startup expo. 
