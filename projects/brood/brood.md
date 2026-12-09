---
title: "Bioacoustic Real-time Outbreak Observation Device (BROOD)"
date: "June 2026 – August 2026"
summary: "Designed a poultry shed sensor node and tested audio capture on three V1 units."
---

<div class="brood-carousel" data-carousel-index="0" style="position: relative; display: flex; align-items: center; gap: 0.75rem; max-width: 100%; margin: 1rem 0;">
  <button type="button" aria-label="Previous BROOD image" onclick="var c=this.parentNode;var s=c.querySelectorAll('.brood-slide');var i=(parseInt(c.getAttribute('data-carousel-index'),10)-1+5)%5;c.setAttribute('data-carousel-index',i);s.forEach(function(el,j){el.style.display=j===i?'block':'none';});" style="flex-shrink: 0; width: 36px; height: 36px; border-radius: 50%; border: 1px solid rgba(255,255,255,0.4); background: rgba(255,255,255,0.1); color: #fff; font-size: 1.25rem; cursor: pointer; display: flex; align-items: center; justify-content: center;">‹</button>
  <div style="flex: 1; min-width: 0; aspect-ratio: 16/9; min-height: 200px; background: rgba(255,255,255,0.06); border-radius: 6px; overflow: hidden; position: relative;">
    <div class="brood-slide" style="width:100%;height:100%;position:absolute;inset:0;"><img src="./broodimage1.jpg" alt="BROOD V1 sensor node inside a poultry shed" style="width: 100%; height: 100%; object-fit: contain; border-radius: 6px;" /></div>
    <div class="brood-slide" style="width:100%;height:100%;position:absolute;inset:0;display:none;"><img src="./broodimage2.jpg" alt="Close-up of the BROOD V1 sensor node" style="width: 100%; height: 100%; object-fit: contain; border-radius: 6px;" /></div>
    <div class="brood-slide" style="width:100%;height:100%;position:absolute;inset:0;display:none;"><img src="./Brooddashboardhome.png" alt="BROOD dashboard farm overview" style="width: 100%; height: 100%; object-fit: contain; border-radius: 6px;" /></div>
    <div class="brood-slide" style="width:100%;height:100%;position:absolute;inset:0;display:none;"><img src="./brooddashboard%20farm%20data.png" alt="BROOD dashboard farm trends" style="width: 100%; height: 100%; object-fit: contain; border-radius: 6px;" /></div>
    <div class="brood-slide" style="width:100%;height:100%;position:absolute;inset:0;display:none;"><img src="./brooddashboardnodedata.png" alt="BROOD dashboard node history" style="width: 100%; height: 100%; object-fit: contain; border-radius: 6px;" /></div>
  </div>
  <button type="button" aria-label="Next BROOD image" onclick="var c=this.parentNode;var s=c.querySelectorAll('.brood-slide');var i=(parseInt(c.getAttribute('data-carousel-index'),10)+1)%5;c.setAttribute('data-carousel-index',i);s.forEach(function(el,j){el.style.display=j===i?'block':'none';});" style="flex-shrink: 0; width: 36px; height: 36px; border-radius: 50%; border: 1px solid rgba(255,255,255,0.4); background: rgba(255,255,255,0.1); color: #fff; font-size: 1.25rem; cursor: pointer; display: flex; align-items: center; justify-content: center;">›</button>
</div>

BROOD is a prototype for recording conditions inside poultry sheds between farm visits. I designed a battery-powered node with an ESP32-S3, a BME680 for temperature and humidity, a TSL2591 for light, and an I2S microphone.

The design uses four AA batteries and a 3.3 V regulator. In July 2026, I tested audio capture on three V1 nodes.

The [BROOD dashboard](https://dashboard.brood.co.in/) shows archived temperature, humidity, light, sound, and health-score data. The V1 nodes no longer collect data. Use the public test login: username `KMP Farm`, password `kmpfarm`. Disease-specific detection was not validated.
