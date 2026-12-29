# Gearing and Motors

![Gear train](images/gear-train.svg)

## Current Capra, AXI-1543

![Final drive by pinion](images/gearing.svg)

| Pinion, 36T spur | Final drive |
|---|---|
| 11T | 57.74:1 |
| 12T | 52.93:1 |
| 13T | 48.85:1 |
| 14T (stock) | 45.37:1 |
| 15T | 42.34:1 |
| 16T | 39.69:1 |
| 17T | 37.36:1 |

**Formula:** 36 ÷ pinion × 54/22 (gearbox) × 30/8 (axle) × 23/12 (portal)

The tooth counts come from Axial's gear set pages, and the 14T result matches the 45.37:1 Axial prints. The other rows are *worked out*. Not every pinion will fit the motor slot.

## The axle ratio is 7.19:1

30/8 × 23/12 = **7.1875:1**. This is the same on every Capra. Some shops and articles quote 7.39:1, which the tooth counts do not support. It may be a misprint of 7.19.

## The older Capra ratio

Axial has published **two different figures** for the 2019 and 2021 gearbox:

| Figure | Gearbox ratio | Where |
|---|---|---|
| 37:1 | 5.14:1 | Product pages for AXI03004, AXI03000 and AXI03022 |
| 31.4:1 | 4.37:1 | The AXI-1543 page, comparing it with the old one |

- The stated gearbox ratio includes the 14T pinion.
- 5.14 × 7.19 = 36.9 and 4.37 × 7.19 = 31.4, so each figure agrees with itself.
- **Which one is right is not settled here.** No Axial page found gives the tooth counts for the old gear set.

**To find out on your buggy:**

1. Take the pinion off the motor. Make sure dig is off.
2. Mark the spur gear and one driveshaft.
3. Turn the spur and count its turns for ten turns of the driveshaft.
4. About **20 turns** means the 37:1 figure is right. About **17 turns** means 31.4:1.

Both figures assume the older spur is also 36T, so count that too.

## Choosing a pinion

| Use | What to do |
|---|---|
| Slow rock crawling | 35T or higher-turn motor. Go down a tooth or two |
| Trail driving | Stock 14T |
| Hot motor | Smaller pinion |

*General* advice. Run for five minutes, then feel the motor. If you cannot keep a finger on it, gear down.

## Overdriving the front

**AXI332001** (27T/8T) goes in the **front axle only** and turns those wheels about **11% faster** (*worked out*; Axial says 12%). It fits the standard 6-bolt locker. The front axle becomes 6.47:1.

It helps the buggy pull round turns. It also strains the gears on hard, grippy ground.

## Motor and speed control

| Item | 2019 RTR | 4WS 2021 | AXI-1543 |
|---|---|---|---|
| Motor | 35T 540 brushed, AX31312 | 35T | 35T 540, AXI-1376 |
| Battery | 2S or 3S shorty | 2S or 3S shorty | 2S or 3S |
| Space for the battery | 98 x 47 x 26 mm | – | – |
| Recommended pack | – | 96 mm shorty | 3400 mAh 3S |

## Sources

- Axial manuals: [Capra kit AXI03004](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw836bcc3b/Manuals/AXI03004-Manual-MULTI.pdf), [Capra RTR AXI03000](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw5dcc771c/Manuals/AXI03000-Manual-EN.pdf), [Capra 4WS RTR AXI03022](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw02fed0ce/Manuals/AXI03022-Capra-4WS-Unlimited-Trail-Buggy-RTR-Manual-EN.pdf), [4WS exploded view](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dwbba25b16/Manuals/AXI03022-Capra-4WS-Unlimited-Trail-Buggy-RTR-Exploded-View.pdf), [4WS rear steer on a DX5](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dwf59bd012/Bulletins/AXI03022-Rear-Steer-DX5-Information.pdf), [UTB10 Capra AXI-1543](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dwb6b96da2/Manuals/AXI-1543_MANUAL_MULTI.pdf), [AXI-1543 radio sheet](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dwb6921928/Manuals/AXI-1543_SLIP_SHEET_MULTI.pdf)
- [Metal gear set AXI-2327](https://www.axialadventure.com/product/metal-gear-set-v2-capra-1.9-utb/AXI-2327.html), [36T spur AXI-2328](https://www.axialadventure.com/product/spur-gear-36t-32p-v2-capra-1.9-utb/AXI-2328.html), [27/8 gears AXI332001](https://www.axialadventure.com/product/AXI332001.html)
- Product pages: [kit](https://www.axialadventure.com/product/AXI03004B.html), [RTR](https://www.axialadventure.com/product/AXI03000.html), [4WS](https://www.axialadventure.com/product/AXI03022B.html), [AXI-1543](https://www.axialadventure.com/product/AXI-1543T2.html)
