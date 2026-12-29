# Modifications

![Build paths](images/build-paths.svg)

## Suggested order

| Step | Change | Why | Source |
|---|---|---|---|
| 1 | Thread lock the driveshaft and output screws | Free, stops the common breakdown | Axial |
| 2 | Purple springs, AXI233004 | More flex | Owner |
| 3 | Better steering servo and separate BEC | Portals and big tyres need more torque | General |
| 4 | Brass portal covers, **front first** | Low weight, better climbing | Shop |
| 5 | Softer tyres, tuned foams | More grip | General |
| 6 | Front overdrive, AXI332001 | Pulls round turns | Axial |
| 7 | Metal knuckles | After you break one | General |

**Weight adds up.** Brass all round, plus metal axles, works the motor, driveshafts and servos harder.

## Add dig

For the 2019 kit, or a 4WS model:

1. Get a micro servo. Axial used the **SPMSSX107**.
2. Take the four-wheel drive spacer out of the gearbox.
3. Fit the dig linkage from AXI232014 and the mounts from AXI232016.
4. Check 2.56 mm in four-wheel drive and 8.25 mm in dig.
5. Plug into channel 3 on a two-wheel steer Capra. On a 4WS, channel 3 is already used, so you need **four channels**.
6. Set the end points so the servo does not buzz at either end.

For an AXI-1543, use its own manual. Its gearbox is different.

## Convert to four-wheel steering

The rear axle becomes a second front axle, turned round.

| Part | Number |
|---|---|
| Front axle housing | AXI232004 |
| Universal axle set | AXI232009 |
| Steering knuckles and caps | AXI232006 |
| Steering links | AXI234005 |
| Rod ends | AXI234006 or AXI-2065 |
| Pivot balls | AXI234003, AXI234004 |
| Second steering servo and horn | To suit |
| 4WS cage, if yours rubs | AXI231044 red or AXI231045 black |

The locker, ring and pinion, portal gears and stub axles carry over.

1. Build the new axle the same way as the front.
2. **Check the ring gear side before closing it.** Turned round, a front axle can drive backwards if the gear is on the wrong side. Turn the driveshafts by hand and make sure all four wheels go the same way.
3. Fit the links, and check the driveshaft at full flex.
4. Choose how to control it:

| Control | Channels | Result |
|---|---|---|
| Y-lead with the front servo | 2 | Rear always steers. No separate trim |
| Rear on its own channel | 3 | Rear steers when you want. No dig |
| Rear and dig on their own channels | 4 | Everything |

With a Y-lead both servos draw from one plug, so use a separate BEC.

## Finish a kit

| Item | Suggestion |
|---|---|
| Motor | 540 size, 35T brushed |
| Pinion | 14T, 32 pitch |
| ESC | Crawler type with drag brake |
| Steering servo | High torque, metal gears |
| Dig servo | Micro, optional |
| Radio | 2 channels, or 3 with dig |
| Battery | 2S or 3S shorty, within 98 x 47 x 26 mm |
| Tyres | 1.9 in, about 119 mm tall |
| Paint | Polycarbonate paint, inside the clear panels |

Axial suggests seven to ten hours to build it.

## 3D printed parts

Good: battery trays, receiver mounts, light mounts, dashboard and scale parts. Use PETG or ASA. Poor: portal gears, knuckles, link ends (*General*).

## Sources

- Axial manuals: [Capra kit AXI03004](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw836bcc3b/Manuals/AXI03004-Manual-MULTI.pdf), [Capra RTR AXI03000](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw5dcc771c/Manuals/AXI03000-Manual-EN.pdf), [Capra 4WS RTR AXI03022](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dw02fed0ce/Manuals/AXI03022-Capra-4WS-Unlimited-Trail-Buggy-RTR-Manual-EN.pdf), [4WS exploded view](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dwbba25b16/Manuals/AXI03022-Capra-4WS-Unlimited-Trail-Buggy-RTR-Exploded-View.pdf), [4WS rear steer on a DX5](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dwf59bd012/Bulletins/AXI03022-Rear-Steer-DX5-Information.pdf), [UTB10 Capra AXI-1543](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dwb6b96da2/Manuals/AXI-1543_MANUAL_MULTI.pdf), [AXI-1543 radio sheet](https://www.axialadventure.com/on/demandware.static/-/Sites-horizon-master/default/dwb6921928/Manuals/AXI-1543_SLIP_SHEET_MULTI.pdf)
- [RC Car Action: Capra four-wheel steering conversion](https://www.rccaraction.com/?p=357904)
- [SSD brass portal covers](https://bigsquidrc.com/ssd-rc-brass-portal-covers-for-the-axial-capra)
