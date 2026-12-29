# Haileab Shimels

**Full-stack software engineer based in Ethiopia** · Digital health, mobile apps and learning tools

I build web and mobile applications for teams in Ethiopia, the United States and Canada. I’m especially interested in what happens when a phone loses its connection, a device clock is wrong or a user needs information in another language.

## Public projects

| Project | What to explore |
| --- | --- |
| [Leave Management System](https://github.com/haile-pro/-Leave-Management-System) | Follow a leave request through four role-specific dashboards. The README includes [screenshots](https://github.com/haile-pro/-Leave-Management-System#dashboard-screenshots), API routes and setup instructions. |
| [Clearance Management System](https://github.com/haile-pro/Clearance-Management) | Explore how a React and TypeScript dashboard handles approvals, file uploads and real-time updates through a Node.js API and Socket.IO. |
| [Ask Evangadi](https://github.com/haile-pro/Aske_Evangadi) | See the client and API for a JavaScript forum where learners ask questions and share answers. |

## Engineering decisions

**Offline trip updates.** In a Flutter app for medical transport, I saved a pending update on the device and reused its request ID when connectivity returned. The app flags conflicts for review and stops automatic retries after 24 hours.

**GPS updates under load.** I limited trip history requests to give live location updates priority. In paired local stress tests, the peak number of requests waiting for a database connection fell from 1,668 to 39.

**Bilingual hospital announcements.** I built a Next.js API that uses Gemini text-to-speech to announce ticket numbers and rooms in Amharic and English. I combined simultaneous requests for the same announcement and cached the audio for replay.

**Telehealth on Android.** I built APIs with NestJS and PostgreSQL, tested booking and video calls with doctor and patient accounts, and released an Android update on Google Play. I traced login failures to incorrect device clocks and added diagnostic codes that users could share with support.

**Exam preparation.** I built a React and TypeScript app that generates quizzes from course objectives and shows learners their completed courses and average scores.

## Tools I use

- **Mobile** · Flutter, Dart, Kotlin, Android
- **Web and APIs** · TypeScript, React, Next.js, Node.js, NestJS, PostgreSQL
- **Testing and delivery** · GitHub Actions, Docker, Google Cloud Run, unit testing, integration testing and load testing

[LinkedIn](https://www.linkedin.com/in/haileab-shimels/) · [Portfolio](https://haileabdev.vercel.app/) · [Upwork](https://www.upwork.com/freelancers/~0195108ee8bd07e2f2)
