---
layout: default
title: Hayah privacy policy
---

# Hayah privacy policy

**Effective date:** 8 December 2026  
**Who is responsible:** Mohamed Oulal, the developer of Hayah ("we").  
**Contact:** mohamed.oayachi@gmail.com

## The short version

- Hayah has **no account, no cloud of ours, no ads, no analytics, no tracking and no crash reporting**. We, the
  developer, never receive your data.
- Your data is stored **on your phone**. If you set up sync, a copy is also stored on **your own Hayah server**,
  which you run and control.
- If you set up the AI coach, the parts of your data the coach needs are sent to **the AI provider you chose**, with
  your own API key, under that provider's terms.
- A few lookups go to free public services (maps, food databases) and to Google's services on your phone (address
  lookups, location, Health Connect). None of them receive your health or training history.

## 1. What Hayah stores on your phone

Everything you enter or let Hayah read is kept in a private database on your phone that other apps cannot read:

- Workouts, sets, routines, exercises, goals and personal records.
- Food you log, saved foods, meal names and nutrition targets.
- Body measurements (weight, body fat and similar), including smart-scale files you import.
- GPS routes of walks, runs and rides you record, and, if you turn them on, automatic routes and gym arrival
  (Hayah then uses your location in the background to notice when you start moving or reach your gym).
- If you turn on Ramadan & fasting mode, your approximate location, used on the
  phone to work out suhoor and iftar times. It is never sent anywhere and is left out of backups.
- Health data read from Health Connect (section 4).
- Your settings, and coach chats if you use the coach.

You can export it all as a file, and deleting the app deletes it from the phone. Android's own backup may copy app
data to your Google account if you have that turned on in your phone's settings; that is controlled by Android and
Google, not by Hayah.

## 2. What goes to your own Hayah server (optional)

Hayah works fully without a server. If you install the Hayah server (a Docker program you run on your own
computer or rented machine) and pair the app with it:

- The app sends your data to **your** server so it can sync between devices, show the web view, run the AI coach,
  answer your own AI assistant through the MCP connector, and make daily backups. Background location logs and the
  Health Connect sync bookkeeping stay on the phone.
- Your server is yours: you choose where it runs, who can reach it, and how long backups are kept. We cannot see or
  reach it, and we receive nothing from it.
- Connections should use https; the setup guide explains how. Backups the server makes are encrypted with a key
  you hold.

## 3. What goes to your AI provider (optional)

The AI coach uses an API key **you** provide, for a provider **you** choose (for example Anthropic, OpenAI, or a
model running on your own computer). You can enter the key in the app (Settings → AI coach): then the phone sends
your question, any photo you add, and the parts of your data the coach needs **straight from the phone to that
provider**. Or you can set the key on your own server: then the server sends them. Either way, the provider gets the
question plus the parts of your data the coach needs to answer: for example recent workouts, food, body
measurements, sleep and heart-rate summaries, and goals. The key you enter on the phone is stored encrypted on the
phone and is never put in backups or exports.

- That provider processes the data under **its own** privacy policy and terms, which you accepted when you made the
  key. Check whether your provider keeps or trains on API data; many do not by default.
- If you connect your own AI assistant (for example Claude) to your server's MCP connector, that assistant reads
  the data it asks for, under its own terms.
- If you use a local model, nothing leaves your network.
- Without an AI key the coach is off and nothing is sent to any AI provider.

## 4. Health Connect

Hayah uses Android's Health Connect only with your permission, which you can give or take back at any time in
Health Connect's settings; Hayah keeps working without it.

**What Hayah reads** (only the types you allow): sleep, heart rate, resting heart rate, heart-rate variability,
steps, distance, floors, active and total calories burned, basal metabolic rate, exercise sessions, weight, body
fat, lean body mass, bone mass, body water mass, respiratory rate, skin temperature and VO2 max. With your
permission it can read past data and read in the background so the numbers are current when you open the app.

**What Hayah writes** (only if you allow): your finished workouts (with distance and the route map when you
recorded one) and, only if you turn it on, daily nutrition totals, so other apps can show them.

**How Hayah uses it:** only to show your health data next to your training and food, to work out training load,
recovery and calorie estimates, and, if you set them up, to sync it to your own server and give your AI coach
context. It is never used for advertising, never sold, never used for credit or insurance decisions, and never
shared with anyone except the places you set up yourself (your server and your AI provider).

Hayah's use and transfer of information received from Health Connect to any other app will adhere to the
[Health Connect Permissions policy](https://support.google.com/googleplay/android-developer/answer/12991134),
including the Limited Use requirements.

## 5. Other services the app talks to

| Service | When | What it receives |
|---|---|---|
| OpenFreeMap map tiles (built on OpenStreetMap data) | When a map is shown | Which map area to draw, and your IP address. Not your route. |
| USDA FoodData Central | When you search foods by name | Your search words and your IP address. |
| Open Food Facts | When you scan a barcode | The barcode number and your IP address. |
| Google Play services on your phone | Address search for your gym, naming places on routes, location and movement detection | Addresses or coordinates being looked up, under Google's privacy policy. |
| Health Connect (part of Android) | See section 4 | Workouts and nutrition you choose to write. |

These services do not receive your name, account, history or health data from Hayah.

## 6. What we (the developer) collect

Nothing. Hayah has no analytics, advertising or crash-reporting code and no server of ours. If you email us or open
an issue on GitHub, we see what you send us there, and use it only to answer you.

## 7. Children

Hayah is not made for children under 13 (or the minimum age in your country) and we do not knowingly collect
anyone's data at all.

## 8. Your choices

- See, export or delete your data in the app at any time; uninstalling removes it from the phone.
- Delete data on your server by deleting it in the app (sync carries the deletion) or by removing the server's data
  folder and backups.
- Take back Health Connect, location or notification permissions in your phone's settings at any time.
- Ask your AI provider about data it received, under its own policy.

Because we hold none of your data, we cannot view, correct or delete it for you, but we are happy to explain how
to do it yourself.

## 9. Changes

If this policy changes, the new version is published at the same address with a new effective date, and the app's
release notes mention it.
