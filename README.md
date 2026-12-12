# PingGarage

Plain-English check engine alerts for drivers and repair shops.
The first tool is **CodeCheck**, a Python prototype that explains a check engine code for a specific car.

## The problem
A trouble code says what the car's computer noticed, but not the likely cause, how urgent it is or what it might cost.

## What works today (CodeCheck)
- Takes a Toyota model, year and trouble code
- Covers 20 common codes and four models (2015-2024)
- Pulls complaints, recalls and crash ratings from NHTSA
- Ranks likely causes, flags urgency, and shows a typical cost range and next steps

## Sample: 2019 Toyota Camry, code P0301
Urgency: **HIGH**. Typical repair cost: **$100 - $600**.

| Likely cause | Ranking score |
| --- | --- |
| Bad ignition coil | 42.1% |
| Worn spark plug | 21.1% |
| Low compression | 21.1% |
| Clogged fuel injector | 15.8% |

The scores rank causes against each other. They are not failure probabilities.

## Next steps (not built yet)
- Read codes from a Bluetooth OBD-II adapter
- Text or email the driver and their repair shop
- Test with independent shops

Built by Rohan Puri, Purdue University. CodeCheck started as an ENGR 13300 individual project. Source code is not posted here.
