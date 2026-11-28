# Comms for DCS (beta)

**What you'll do:** add the Comms for DCS plugin, start its engine, connect it to DCS and set your push-to-talk switch, so the people on your radio answer your calls by voice.

Comms for DCS used to be called ATC for DCS. It still has the tower, which hears you and answers from start-up to shutdown. It now also has an AWACS, the tanker, your crew chief and the aircraft carrier. It follows the real radio protocol, so it expects readbacks and corrects a wrong one. It runs on your own PC. Nothing you say is sent to the internet.

> [!NOTE]
> Comms for DCS is in **beta**. It works, and we fly with it, but it will get things wrong. Tell us what it gets wrong with **Report an Issue** in the manager's sidebar. It is for DCS World only: it doesn't work with Falcon BMS yet.

## Before you begin

- Cockpit Manager **2.9.0** or newer. See [Update the Manager](update-the-manager.md).
- The DCS integration is installed. See [Set Up DCS](set-up-dcs.md).
- A microphone that Windows uses as its default recording device.
- A button to hold while you talk: a switch on your throttle or stick, or a key on the keyboard.

We have flown it in the F-16C, and at the carrier in the F/A-18C. Other aircraft are not checked yet.

If you already have ATC for DCS: update the manager, then click **CHECK FOR UPDATES** under **Settings > PLUGINS**. The plugin becomes Comms for DCS and its page is called **Comms**. Then do step 3 again: the tanker and the crew chief need a second line in DCS's files.

## Steps

### 1. Add the plugin

Open **Settings** and scroll to **PLUGINS**. Click **ADD A PLUGIN…**.

![The PLUGINS section of Settings, with the ADD A PLUGIN button](images/atc-settings-plugins.png)

The window lists the plugins on cockpitmanager.com. Click **Install** next to **Comms for DCS**.

![The ADD A PLUGIN window listing Comms for DCS with an Install button](images/atc-add-a-plugin.png)

The plugin now has a card under **PLUGINS**, and a **Comms** page shows in the sidebar.

![The Comms for DCS card under PLUGINS, marked BETA](images/atc-plugin-card.png)

> [!TIP]
> **CHECK FOR UPDATES** looks for a newer version of the plugin. **Update plugins automatically** adds a newer version without asking. It is off until you switch it on, and it never changes a plugin during a flight.

### 2. Start the engine

Open the **Comms** page. The engine is the part that listens and talks. It is a program of its own, so it can never slow your cockpit down. It comes with the manager, speech model and voices included, so there is nothing more to download.

Leave **Address** and **Port** as they are and click **Start engine**. The card changes to **Running**.

![The Comms page on first look: the engine not running, and the DCS lines not set up](images/atc-page-first-look.png)

### 3. Connect it to DCS

On the **INSIDE DCS** card, click **Install**. If the card offers **Update** instead, click that. Windows asks for administrator rights when DCS is installed under Program Files.

This adds two lines to DCS's own files, in the folder DCS is installed in:

- One line in `Scripts\MissionScripting.lua`. With it the tower can read every airfield of the map you fly from DCS itself, see the other aircraft so it can keep the runway clear for you, and quiet DCS's own ATC, which otherwise talks over it. The AWACS and the carrier use it too.
- One line in `Scripts\autoexec.lua`. With it the tanker and the crew chief can ask DCS's own tanker and ground crew to do the work.

A mission's own scripts stay as limited as they were. The manager keeps a copy of each file as it was, and **Remove** takes the lines out again.

**Start DCS again** after the first Install or an Update: DCS reads the second line when it starts. Then start a mission. The card reads **Connected to this mission**.

![The INSIDE DCS card connected to a mission on the Nevada map](images/atc-inside-dcs-ready.png)

> [!NOTE]
> A DCS update or repair takes the lines out again. The card then reads **Not set up**. Click **Install** once more.

If the card reads **DCS not found on this PC**, click **Set folder…** and choose your main DCS folder, the one that holds the `Mods` and `bin` folders.

### 4. Set your push-to-talk switch

On the **YOUR VOICE** card there is a row for each radio of the aircraft you fly: **UHF** and **VHF** in the F-16C, **COMM 1** and **COMM 2** in the F/A-18C. Click **Set a switch** on a row, then press the button on your throttle or stick that you want to hold while you talk on that radio. **Set a key** takes a keyboard key instead.

![The YOUR VOICE card with the push-to-talk rows and the hot mic row not set yet](images/atc-your-voice.png)

Only what you say while the switch is held is kept. The engine turns it into words on your own PC.

The last row is **Hot mic (intercom)**. See [Your crew chief and hot mic](#your-crew-chief-and-hot-mic).

### 5. Check the voice

Under **Tower voice**, leave **Speak the replies** on and click **Test**. You hear one line. Set **Volume** by it. The replies play on Windows' default sound device.

### 6. Fly

Tune a radio to the frequency of whoever you are calling, hold your push-to-talk switch, and make the call as you would on the radio. A tower answers within 49 nautical miles of its airfield.

The **WHAT THE TOWER SEES** card names the airfield you are at or nearest to, the frequencies its tower answers on, and whether one of your radios is on one of them.

![The WHAT THE TOWER SEES card at Nellis, with the tower's frequencies and the ATIS frequency](images/atc-what-the-tower-sees.png)

No microphone, or want to try a call first? The **RADIO** card takes typed calls, and keeps a list of everything said, with who answered and what each call was taken as.

![The RADIO card with a typed start-up and taxi at Nellis](images/atc-radio.png)

## Check it worked

Sit in the jet on the ramp, with a radio on the tower's frequency. Hold your switch and say:

> "Batumi Tower, Viper 1-1, radio check."

The tower answers "Viper 1-1, Batumi Tower, read you five." Your callsign comes from DCS; the **Your callsign** box on the page shows it, and you can type another.

## The tower

These are the tower's own words. The examples use Batumi, runway 13, with a light wind. Taxiway letters are written here as the page shows them (W) and spoken by their names (Whiskey).

### Out

| You | The tower |
|---|---|
| "Batumi Tower, Viper 1-1, radio check." | "Viper 1-1, Batumi Tower, read you five." |
| "Viper 1-1, request start up." | "Viper 1-1, start up approved. Runway 13 in use, wind 120 at 5, QFE 29.81." |
| "Start up approved, QFE 29.81, Viper 1-1." | *Nothing. A right readback needs no answer.* |
| "Viper 1-1, request taxi." | "Viper 1-1, runway 13, taxi via W." |
| "Runway 13, taxi via Whiskey, Viper 1-1." | *Nothing.* |
| "Viper 1-1, holding short runway 13, ready for departure." | "Viper 1-1, runway 13, wind 120 at 5, cleared for takeoff." |
| "Cleared for takeoff runway 13, Viper 1-1." | *Nothing.* |
| *You are airborne and clear of the airfield.* | "Viper 1-1, frequency change approved, good day." |

### Back, straight in

| You | The tower |
|---|---|
| "Batumi Tower, Viper 1-1, 20 miles north, inbound for landing." | "Viper 1-1, Batumi Tower, runway 13, wind 120 at 5, QFE 29.81, make straight in, report 5 mile final." |
| "Runway 13, QFE 29.81, straight in, will report 5 mile final, Viper 1-1." | *Nothing.* |
| "Viper 1-1, 5 mile final, gear down." | "Viper 1-1, runway 13, wind 120 at 5, cleared to land." |
| "Cleared to land runway 13, Viper 1-1." | *Nothing.* |
| *Your landing roll is over.* | "Viper 1-1, taxi to parking via D." |
| "Taxi to parking via Delta, Viper 1-1." | *Nothing.* |
| "Viper 1-1, shutting down." | "Viper 1-1, roger, good day." |

Where the plugin knows the runway's exits, the tower names the taxiway to leave the runway at, as in "turn left at C, taxi to parking via S".

### Back, the overhead break

| You | The tower |
|---|---|
| "Batumi Tower, Viper 1-1, 15 miles north, inbound for the overhead." | "Viper 1-1, Batumi Tower, runway 13, wind 120 at 5, QFE 29.81, report initial." |
| "Viper 1-1, initial." | "Viper 1-1, break approved, report base." |
| "Viper 1-1, base, gear down." | "Viper 1-1, runway 13, wind 120 at 5, cleared to land." |

### A runway on your way

Where your taxi route crosses another runway, the tower holds you short of it and clears you across when you report there. At Nellis, parked on the east side:

| You | The tower |
|---|---|
| "Viper 1-1, request taxi." | "Viper 1-1, runway 21R, taxi via G and E, hold short of runway 21L." |
| "Runway 21 right, taxi via Golf and Echo, hold short of runway 21 left, Viper 1-1." | *Nothing.* |
| "Viper 1-1, holding short runway 21 left." | "Viper 1-1, cross runway 21L at E." |

### Readbacks

Say back what the tower gives you: the runway, the taxi route, the pressure, a clearance, and above all "hold short". A right readback gets no answer. A wrong one is corrected:

| You | The tower |
|---|---|
| "Runway 31, will report 5 mile final, Viper 1-1." | "Viper 1-1, negative, runway 13." |
| "Runway 13, Viper 1-1." | *Nothing.* |

When the tower can't make out a call, it says "say again".

### QFE and altimeter

On the American maps (Nevada, Mariana Islands) the tower gives the **altimeter** setting, said as "altimeter 2997". On the other maps it gives **QFE**: with it set, your altimeter reads zero on the runway. QFE is said figure by figure, "two niner decimal eight one".

### Other calls it understands

| You | The tower |
|---|---|
| "Batumi Tower, Viper 1-1." | "Viper 1-1, Batumi Tower, go ahead." |
| "Viper 1-1, request wind check." | "Viper 1-1, runway 13 in use, wind 120 at 5, QFE 29.81." |
| "Viper 1-1, say again." | *The last thing it said, again.* |
| "Viper 1-1, request touch and go." | "Viper 1-1, runway 13, wind 120 at 5, cleared touch and go." |
| "Viper 1-1, request low approach." | "Viper 1-1, runway 13, wind 120 at 5, cleared low approach." |
| "Viper 1-1, request closed traffic." | "Viper 1-1, closed traffic approved, report base." |
| "Viper 1-1, going around." | "Viper 1-1, roger, report base." |
| "Mayday mayday mayday, Viper 1-1, engine failure." | "Viper 1-1, roger mayday, runway 13, wind 120 at 5, QFE 29.81, cleared to land." |
| "Viper 1-1, request transition through your airspace." | "Viper 1-1, Batumi Tower, transition approved, report clear." |
| "Viper 1-1, request frequency change." | "Viper 1-1, frequency change approved, good day." |

One "mayday" is enough. If you report trouble without saying mayday or emergency, the tower asks "are you declaring an emergency?".

With the mission connected (step 3), the tower sees the other aircraft. It gives you a number to land ("number 2, follow the A-10 on 3 mile final"), holds your takeoff or landing clearance while the runway is taken, and sends you around when it has to.

### Easy mode

**Easy mode** on the Comms page is for learning the calls. With it on, the tower asks for no readbacks and clears you when it sees you there. It is off until you switch it on.

## AWACS

Tune a radio to the AWACS's frequency. The mission sets it; the **Comms** page shows the AWACS it sees and its frequency. With **Silence DCS's own ATC** on, DCS's own AWACS voice is kept quiet too.

| You | The AWACS |
|---|---|
| "Overlord, Viper 1-1, radio check." | "Viper 1-1, Overlord, loud and clear." |
| "Overlord, Viper 1-1, checking in as fragged." | "Viper 1-1, Overlord, contact, alpha check bullseye 180/20." |
| "Overlord, Viper 1-1, request picture." | "Overlord, single group bullseye 360/20, 25 thousand, track south, hostile, Fulcrum." |
| "Overlord, Viper 1-1, bogey dope." | "Viper 1-1, group BRAA 360/40, 25 thousand, hot, hostile, Fulcrum." |
| "Overlord, Viper 1-1, request alpha check." | "Viper 1-1, Overlord, alpha check bullseye 180/20." |
| "Overlord, Viper 1-1, request vector to tanker." | "Viper 1-1, Texaco 1-1, BRAA 090/45, 22 thousand, track north." |
| "Overlord, Viper 1-1, request vector to home plate." | "Viper 1-1, pigeons 180/30." |

It also takes "declare" with a bullseye position. Once you have checked in, it calls a threat that closes on you without being asked.

## The tanker

DCS's own tanker still flies the boom. The plugin speaks for it, and turns what you say into the two messages DCS's tanker waits for. DCS's tanker voice and your own pilot's are kept quiet. It works with Easy Communication on or off.

Tune a radio to the tanker's frequency.

| You | The tanker |
|---|---|
| "Arco, Viper 1-1, request rejoin." | "Viper 1-1, Arco, cleared to join, cleared pre-contact, 23 thousand. 190 knots, TACAN 1 X." |
| *You are steady behind the boom.* "Viper 1-1, ready pre-contact." | "Viper 1-1, cleared contact." |
| *The boom goes in.* | "Arco, contact." |
| *You are taking fuel.* | *Nothing. The lights show it.* |
| *You drop off the boom.* | "Viper 1-1, return to pre-contact." |
| *You are full.* | "Viper 1-1, disconnect." |

Pre-contact is directly behind the tanker, a little below the boom, about 50 feet behind its tip, at the tanker's speed. Say "ready pre-contact" only when you are steady there: said from too far away, the tanker answers "return to pre-contact".

When another flight is ahead of you, the tanker answers "you are number 2, hold 1 mile in trail at 22 thousand". Ask "request rejoin" again once they have left.

The speed the tanker gives is the one to read on your own speed tape.

## Your crew chief and hot mic

On the ground, your crew chief answers on the intercom. DCS's own ground crew does the work.

| You | Your crew chief |
|---|---|
| "Chief, radio check." | "Loud and clear, sir." |
| "Ground power on." | "Copy, sir." Then "Ground power is on, sir." |
| "Chocks in." | "Copy, sir." Then "Chocks are in, sir." |
| "Chief, request rearm and refuel." | "Copy, sir." Then "Re-arming complete, sir." |
| "Am I clear to start?" | "Chocks are in, fire guard posted, clear to start, sir." |
| "Ground power off." | "Copy, sir." Then "Ground power is off, sir." |
| "Chocks out." | "Copy, sir." Then "Chocks are out, sir." |

**Hot mic** is how you talk to the crew chief with no switch held:

- In the F-16C, set the **HOT MIC** switch in the cockpit to on. While it is on, the manager listens all the time and the crew chief answers what is meant for him.
- In another aircraft, or to use a switch of your own, set a switch or a key on the **Hot mic (intercom)** row of the **YOUR VOICE** card.

Hot mic reaches the crew chief only. The tower, the AWACS, the tanker and the carrier need your push-to-talk switch.

## Aircraft carriers

Marshal, Tower and Paddles answer on the ship's frequency for a day landing in good weather (Case 1). The ship calls you by the number painted on your aircraft, so say that number where the examples say 405. If the mission gave your aircraft no number, the ship uses your callsign.

Tune a radio to the ship's frequency, as the mission sets it. In some of DCS's own missions no radio channel is on the ship's frequency: tune it by hand.

| You | The ship |
|---|---|
| "Marshal, 405, checking in, state 6.5." | Marshal: "405, Marshal, Case 1, BRC is 350, altimeter 29.92, report see me." |
| "405, see you at 10." | Marshal: "405, switch Tower." |
| "Tower, 405, overhead, angels 3, state 5.5." | Tower: "405, signal Charlie." |
| "Tower, 405, initial." | Tower: "405, roger." |
| "405, abeam, state 5.2." | Tower: "405, roger." |
| "405, Hornet ball, 4.5." | Paddles: "Roger ball." |
| "405, Clara." | Paddles tells you whether you are high or low. |
| "405, waving off." | Tower: "405, roger." |

"State" is your fuel in thousands of pounds, "angels" your height in thousands of feet, and BRC is the way the ship is heading.

After the ball call, Paddles talks by itself in the last mile and a half: "You're a little high", "Power", "Right for lineup", "Come left", "Wave off, wave off", and "Bolter, bolter, bolter" if you miss the wires.

DCS's own carrier voices are not kept quiet, so with the Supercarrier you may hear them as well.

## ATIS

DCS has no recorded airfield information on these maps, so the plugin broadcasts its own at the airfields below. It plays over and over on its own frequency, in a machine voice, to a radio that is on and tuned to it:

> "Nellis information Alpha. Wind 250 at 8. Altimeter 2997. Runway 21R in use. Advise on initial contact you have information Alpha."

The letter moves on (Bravo, Charlie) when the runway, the wind or the pressure has changed enough to matter.

| Map | Airfield | ATIS frequency |
|---|---|---|
| Nevada | Nellis | 270.100 MHz |
| Nevada | McCarran International | 132.400 MHz |
| Nevada | Laughlin | 119.825 MHz |
| Syria | Incirlik | 129.750 MHz |
| Syria | Akrotiri | 125.000 MHz |
| Syria | Beirut-Rafic Hariri | 120.600 MHz |
| South Atlantic | Mount Pleasant | 128.550 MHz |
| South Atlantic | El Calafate | 127.850 MHz |
| South Atlantic | Rio Gallegos | 127.600 MHz |
| South Atlantic | Ushuaia | 127.800 MHz |

Tell the tower which information you have, and it does not give you the wind and the pressure again:

| You | The tower |
|---|---|
| "Viper 1-1, request start up with information Alpha." | "Viper 1-1, start up approved. Runway 21R in use." |

Say no letter, or an old one, and the tower gives them to you as before. The ATIS frequency only broadcasts: nobody answers a call made on it.

## Maps and airfields

The tower answers at every airfield of the map that DCS gives a tower frequency, on your side or neutral. The other side's towers don't answer. The frequencies are DCS's own, the same ones the map's charts show, and the **WHAT THE TOWER SEES** card lists them for the airfield you are at.

We have flown it on the **Caucasus** and **Nevada** maps. The plugin has data for the **Syria**, **Persian Gulf**, **South Atlantic** and **Mariana Islands** maps as well, taken from the maps' charts and not yet flown by us.

The tower gives a taxi route by taxiway letter at the 83 airfields below. At the other airfields it clears you to the runway and leaves the way to you.

| Map | Airfields with taxiways |
|---|---|
| Caucasus | Batumi, Vaziani |
| Nevada | Creech, Henderson Executive, Laughlin, McCarran International, Nellis, North Las Vegas, Tonopah Test Range |
| Syria | Abu al-Duhur, Adana Sakirpasa, Akrotiri, Al Qusayr, Al-Dumayr, Aleppo, An Nasiriyah, Bassel Al-Assad, Beirut-Rafic Hariri, Damascus, Ercan, Eyn Shemer, Gaziantep, Gazipasa, Gecitkale, H4, Haifa, Hama, Hatay, Incirlik, Jirah, Khalkhalah, King Hussein Air College, Kiryat Shmona, Kuweires, Larnaca, Marj Ruhayyil, Megiddo, Mezzeh, Minakh, Palmyra, Paphos, Ramat David, Rayak, Rene Mouawad, Rosh Pina, Shayrat, Tabqa, Taftanaz, Tha'lah, Tiyas, Wujah Al Hajar |
| Persian Gulf | Abu Dhabi Intl, Abu Musa Island, Al Ain Intl, Al Dhafra AFB, Al Minhad AFB, Al-Bateen, Bandar Abbas Intl, Bandar Lengeh, Dubai Intl, Fujairah Intl, Havadarya, Jiroft, Kerman, Khasab, Lar, Lavan Island, Liwa AFB, Qeshm Island, Ras Al Khaimah Intl, Sas Al Nakheel, Sharjah Intl, Shiraz Intl, Sirri Island |
| South Atlantic | El Calafate, Mount Pleasant, Rio Gallegos, Ushuaia |
| Mariana Islands | Andersen AFB, Antonio B. Won Pat Intl, Rota Intl, Saipan Intl, Tinian Intl |

### Caucasus

| Airfield | The tower's name | UHF | VHF | FM | HF |
|---|---|---|---|---|---|
| Anapa-Vityazevo | Anapa Tower | 250.000 | 121.000 | 38.400 | 3.750 |
| Batumi | Batumi Tower | 260.000 | 131.000 | 40.400 | 4.250 |
| Beslan | Beslan Tower | 270.000 | 141.000 | 42.400 | 4.750 |
| Gelendzhik | Gelendzhik Tower | 255.000 | 126.000 | 39.400 | 4.000 |
| Gudauta | Gudauta Tower | 259.000 | 130.000 | 40.200 | 4.200 |
| Kobuleti | Kobuleti Tower | 262.000 | 133.000 | 40.800 | 4.350 |
| Krasnodar-Center | Krasnodar Tower | 251.000 | 122.000 | 38.600 | 3.800 |
| Krasnodar-Pashkovsky | Pashkovsky Tower | 257.000 | 128.000 | 39.800 | 4.100 |
| Krymsk | Krymsk Tower | 253.000 | 124.000 | 39.000 | 3.900 |
| Kutaisi | Kutaisi Tower | 263.000 | 134.000 | 41.000 | 4.400 |
| Maykop-Khanskaya | Khanskaya Tower | 254.000 | 125.000 | 39.200 | 3.950 |
| Mineralnye Vody | Minvody Tower | 264.000 | 135.000 | 41.200 | 4.450 |
| Mozdok | Mozdok Tower | 266.000 | 137.000 | 41.600 | 4.550 |
| Nalchik | Nalchik Tower | 265.000 | 136.000 | 41.400 | 4.500 |
| Novorossiysk | Novorossiysk Tower | 252.000 | 123.000 | 38.800 | 3.850 |
| Senaki-Kolkhi | Kolkhi Tower | 261.000 | 132.000 | 40.600 | 4.300 |
| Sochi-Adler | Sochi Tower | 256.000 | 127.000 | 39.600 | 4.050 |
| Soganlug | Soganlug Tower | 268.000 | 139.000 | 42.000 | 4.650 |
| Sukhumi-Babushara | Sukhumi Tower | 258.000 | 129.000 | 40.000 | 4.150 |
| Tbilisi-Lochini | Lochini Tower | 267.000 | 138.000 | 41.800 | 4.600 |
| Vaziani | Vaziani Tower | 269.000 | 140.000 | 42.200 | 4.700 |

No ATIS on the Caucasus map yet.

### Nevada

| Airfield | The tower's name | UHF | VHF | ATIS |
|---|---|---|---|---|
| Creech | Creech Tower | 360.600 | 118.300 | |
| Henderson Executive | Henderson Tower | | 125.100 | |
| Laughlin | Bullhead Tower | | 123.900 | 119.825 |
| McCarran International | Las Vegas Tower | 257.800 | 119.900 | 132.400 |
| Nellis | Nellis Tower | 327.000 | 132.550 | 270.100 |
| North Las Vegas | North Las Vegas Tower | 360.750 | 125.700 | |
| Tonopah Test Range | Silverbow Tower | 257.950 | 124.750 | |

DCS gives no tower frequency for the other Nevada airfields (Beatty, Boulder City, Echo Bay, Groom Lake, Jean, Lincoln County, Mesquite, Mina, Pahute Mesa and Tonopah), so no tower answers there.

All frequencies are in MHz.

## If something's wrong

When nobody answers, the **RADIO** card says why, in a line of its own.

| Problem | Fix |
|---|---|
| "Nobody answered: no radio is on a Batumi frequency" | Tune a radio to one of the tower's frequencies and switch it on. The **WHAT THE TOWER SEES** card lists them. |
| "Nobody answered: you are 101 nautical miles from Batumi" | You are out of range. A tower answers within 49 nautical miles of its airfield. |
| "Nobody answered: no radio you transmitted on is on Arco's frequency" | Tune the radio you key to the tanker's frequency. The same goes for the AWACS and the ship. |
| The tanker or the crew chief does nothing, and the page says the Comms file inside DCS has not been heard from | Do step 3, then start DCS again. DCS reads that line only when it starts. |
| The tanker keeps saying "you are number 2" | Another flight is ahead of you. Ask "request rejoin" again once they have left. If it still says so, say "abort" and then "request rejoin". |
| The tanker says "return to pre-contact" when you call ready | It does not see you behind the boom yet. Settle there and call again. |
| The tower keeps saying "say again" | Hold the switch a moment before you speak and until you have finished. Check the microphone's level in Windows' sound settings: the page says when a transmission was too quiet. Read the **RADIO** list to see what it heard. |
| DCS's own ATC talks over the tower | Do step 3, leave **Silence DCS's own ATC** on, and restart the mission. |
| The **INSIDE DCS** card reads **Not set up** again | A DCS update or repair took the lines out. Click **Install** again. |
| **Flight data from DCS** stays empty | Check **Set Up DCS** on the Home page: the export script may need its update. See [Set Up DCS](set-up-dcs.md). |
| The **YOUR VOICE** card reads **The engine can't listen** | The engine it is connected to has no speech model, so it takes typed calls only. Click **This PC**, then **Start engine**, to run the engine that came with the manager. |

---

**See also:** [Set Up DCS](set-up-dcs.md), [Settings](settings.md), [Get Support](get-support.md)
