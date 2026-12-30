# Mission: test Cargo Empire as a real new player

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real Android emulator where the app is
already installed and open.

## About the app
Cargo Empire is a logistics management game. The player founds a transport
company, picks a headquarters city on a world map, buys vehicles (trucks, barges,
planes, ships), hires drivers and manages cargo delivery routes. It has a map with
moving vehicles, contracts, a market, a bank, businesses, achievements and more.
The app supports 6 languages: ES, EN, FR, DE, IT, PT.

## Tools (only these)
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time until you get through.
- Budget: about 30 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check (adapt to your persona)
1. First launch: does the map load? Can you see cities and roads?
2. Tutorial/onboarding: pick a headquarters city, buy your first vehicle, assign a job.
3. Complete a delivery and verify money was added.
4. Explore: contracts panel, fleet panel, market, bank, businesses.
5. Layout on THIS device: cut text, buttons hidden by the keyboard, notch or home bar,
   large text sizes, dark mode contrast.
6. Language: does the app display in the persona's language? Are there untranslated strings?
7. Map interaction: zoom, pan, tap on cities, tap on vehicles.
8. Error and empty states: empty lists, missing data.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Map", "screens": ["05", "06"]}]}`
