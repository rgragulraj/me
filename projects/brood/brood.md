---
title: "BROOD"
date: "June 2026 – August 2026"
summary: "Designed a poultry shed sensor node and tested audio capture on three V1 units."
image: "broodimage1.jpg"
---

![BROOD V1 sensor node inside a poultry shed](./broodimage1.jpg)

BROOD is a prototype for recording conditions inside poultry sheds between farm visits. I designed a battery-powered node with an ESP32-S3, a BME680 for temperature and humidity, a TSL2591 for light, and an I2S microphone.

The design uses four AA batteries and a 3.3 V regulator. In July 2026, I tested audio capture on three V1 nodes.

The [BROOD dashboard](https://dashboard.brood.co.in/) shows archived temperature, humidity, light, sound, and health-score data. The V1 nodes no longer collect data. Use the public test login: username `KMP Farm`, password `kmpfarm`. Disease-specific detection was not validated.

![Close-up of the BROOD V1 sensor node](./broodimage2.jpg)

## Dashboard screenshots

![BROOD dashboard farm overview](./Brooddashboardhome.png)

![BROOD dashboard farm trends](./brooddashboard%20farm%20data.png)

![BROOD dashboard node history](./brooddashboardnodedata.png)
