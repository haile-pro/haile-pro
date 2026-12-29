# Haileab Shimels

**Full-stack software engineer based in Ethiopia** · Web APIs, mobile apps and digital health

I build web and mobile applications for teams in Ethiopia, the United States and Canada. My work includes medical transport, telehealth and digital learning.

## Featured project · FuelRoute

[**Try the live demo**](https://fuelroute-two.vercel.app/) · [Source code](https://github.com/haile-pro/fuelroute) · [API guide](https://github.com/haile-pro/fuelroute/blob/main/docs/API.md) · [Automated checks](https://github.com/haile-pro/fuelroute/actions/workflows/checks.yml)

[![FuelRoute compares two stops with one on a simulated Chicago to Dallas drive. The extra stop saves $40.82 at the example prices.](assets/fuelroute.png)](https://fuelroute-two.vercel.app/)

I built FuelRoute to show how fuel prices change where a driver should stop. Change the tank range, fuel efficiency or starting fuel, then compare the two plans on the map. Each stop has an itemized receipt.

The [Python planner](https://github.com/haile-pro/fuelroute/blob/main/planner/fuel.py) scans ordered offers in **O(n)** time using a monotonic stack. I checked it against an independent solver on 200 small cases and compared both strategies with the offline JavaScript version across [375 configurations](https://github.com/haile-pro/fuelroute/blob/main/scripts/parity.py).

## Engineering decisions

**Offline trip updates.** In a Flutter app for medical transport, I saved a pending update on the device and reused its request ID when connectivity returned. The app flags conflicts for review and stops automatic retries after 24 hours.

**GPS updates under load.** I limited trip history requests to give live location updates priority. In paired local stress tests, the peak number of requests waiting for a database connection fell from 1,668 to 39.

**Bilingual hospital announcements.** I built a Next.js API that uses Gemini text-to-speech to announce ticket numbers and rooms in Amharic and English. I combined simultaneous requests for the same announcement and cached the audio for replay.

**Telehealth on Android.** I built APIs with NestJS and PostgreSQL, tested booking and video calls with doctor and patient accounts, and released an Android update on Google Play. I traced login failures to incorrect device clocks and added diagnostic codes that users could share with support.

**Exam preparation.** I built a React and TypeScript app that generates quizzes from course objectives and shows learners their completed courses and average scores.

## Tools I use

- **Mobile** · Flutter, Dart, Kotlin, Android
- **Web and APIs** · Python, Django REST Framework, TypeScript, React, Next.js, Node.js, NestJS, PostgreSQL
- **Testing and delivery** · GitHub Actions, Docker, Google Cloud Run, unit testing, integration testing and load testing

**Earlier projects** · [Leave management](https://github.com/haile-pro/-Leave-Management-System) · [Clearance workflows](https://github.com/haile-pro/Clearance-Management) · [Ask Evangadi](https://github.com/haile-pro/Aske_Evangadi)

[LinkedIn](https://www.linkedin.com/in/haileab-shimels/) · [Portfolio](https://haileabdev.vercel.app/) · [Upwork](https://www.upwork.com/freelancers/~0195108ee8bd07e2f2)
