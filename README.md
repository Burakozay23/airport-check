![Island Airport Security](images/cover.png)

# Island Airport Security

English | [Türkçe](README.tr.md)

A mobile game about running security at a small, run-down island airport. Look through the X-ray, search bags, check passports and turn the old hall into a proper airport.

> The game is still in development and is being tested on Android. "Island Airport Security" is a working title. The store link will be here when it is released.

| | | |
|:-:|:-:|:-:|
| <img src="images/xray.png" width="250" alt="A suitcase on the X-ray belt"> | <img src="images/gate.png" width="250" alt="Searching a passenger with a hand scanner"> | <img src="images/bag-search.png" width="250" alt="A passenger offers an envelope during a bag search"> |
| <img src="images/ticket.png" width="250" alt="Checking an ID card and a boarding pass"> | <img src="images/xray-colour.png" width="250" alt="The colour X-ray upgrade"> | <img src="images/catalogue.png" width="250" alt="The equipment catalogue"> |

## A day at the airport

1. **X-ray.** Bags roll by. Stop the belt and tag the ones that look wrong.
2. **Gate.** The detector beeps. Find out what is in their pockets.
3. **Bag search.** Open the tagged bags, take out what is banned today and let the rest go.
4. **Ticket desk.** Compare the photo, name, date and destination. Then stamp it.
5. **End of the day.** Get paid, pay the bills and pick something from the catalogue.

## What is in the game

- 30 days in 6 chapters, then endless weeks with a new theme each time
- Banned items change from day to day, so check the rule book
- 100 passengers, each with their own face, clothes and temper
- Passengers with something to hide may offer you an envelope. Taking it has a price
- 61 upgrade steps: better machines, a tea stand, an aquarium, a cat on the X-ray machine
- English and Turkish

All countries, cities and airlines in the game are made up.

## How it is made

| Part | Tools |
|---|---|
| Game | Unity, C#, URP |
| 3D models and sound effects | Generated with Python scripts written for the game |
| Days, rules, items, texts | JSON files, separate from the code |

- **Fair passengers.** Passengers and bags are generated, but each one must have a single correct answer. Automated tests check thousands of passengers for every day.
- **Balanced money.** Different kinds of players are simulated over the 30 days to see who goes broke and who gets rich too fast.

## Status

- [x] X-ray, gate, bag search and ticket desk
- [x] Money, upgrades and saving
- [x] 30 days and endless weeks
- [ ] Playtesting on phones
- [ ] Google Play
- [ ] App Store

The source code is not public. © 2026 Burak Özay. All rights reserved.
