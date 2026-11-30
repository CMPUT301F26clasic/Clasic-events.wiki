# Welcome to the Clasic-events wiki!

## Project Description
**Clasic-events** is an Android application designed to facilitate campsite registration through a lottery-based system. The application aims to provide users with a fair and accessible way to register for campsites, while allowing organizers to manage those campsites and participant selection.

## Team Members

| Name | GitHub Username |
| :--- | :--- |
| Emery Theroux | [emery-collab](https://github.com/emery-collab) |
| Evan Rosenblood | [EvanRosenblood](https://github.com/EvanRosenblood) |
| Keya Modi | [Keya_M](https://github.com/KeyaModi) |
| Dhavanil Patel | [dhavanilp](https://github.com/dhavanilp) |
| Manush Patel | [Manush Patel](https://github.com/Manush10) |
| Steve Thomas | [SteveThomas3269](https://github.com/SteveThomas3269) |

## Project Documentation
The following documents outline the initial design, planning, and structure of Clasic-events.

### UI Mockups
Our UI mockups illustrate the proposed screens and interface design of the application, providing a visual representation of the intended user experience.
- [View UI Mockups (PDF)](https://github.com/CMPUT301F26clasic/Clasic-events/wiki/UI-Mockups)

### Storyboard
Our storyboard illustrates the intended user experience and navigation flow throughout the application, demonstrating how users interact with the various screens and features.
- [View Storyboard](https://github.com/CMPUT301F26clasic/Clasic-events/wiki/Storyboard)

### CRC Cards
Our CRC cards outline the primary classes in our application, including their responsibilities and collaborators. These cards helped guide our initial object-oriented design and application architecture.
- [View CRC Cards](https://github.com/CMPUT301F26clasic/Clasic-events/wiki/CRC-Cards)

### UML Diagram
The following UML class diagram illustrates the structure and architecture of the Clasic-events application. It provides a visual representation of the classes within the application, their attributes, methods, and relationships.

The diagram helps demonstrate how the different components of the application interact and how the overall system is organized.
- [View UML Diagram](https://github.com/CMPUT301F26clasic/Clasic-events/wiki/UML-Diagram)

## Team Meeting Summaries

### October 20, 2026 — Project Part 3 Planning
- **Prototype Goal:** Deliver a working prototype with roughly half of the required features implemented.
- **Code & Documentation:** Keep naming conventions consistent (`camelCase` vs. `snake_case`) and add a brief purpose header comment at the top of every source file.
- **Testing & UML:** Write unit tests for model/controller classes and at least one test per user story. Update the UML diagram as each class is completed.
- **Workflow:** Use separate GitHub branches per team member/feature, track user stories up for review before each sprint, and delegate tasks clearly ahead of the lab demo.

### October 27, 2026 — AI Usage & Citation Guidelines
- AI tools are permitted for development as long as all usage is properly cited.
- Citations must include the prompt used to generate the code or content.
- Consolidated AI references and declarations will be maintained in the repository `README` and Wiki.

### November 10, 2026 — Part 2 Feedback & Halfway Checkpoint Sprint Plan
- **Addressing Part 2 Feedback:** Reviewed TA feedback from Project Part 2 and identified updates needed for our design documents (UI mockups, storyboards, and CRC cards) alongside development.
- **Halfway Checkpoint Scope:** Selected 25 issues (approximately half of the project's user stories) to target for the Project Part 3 prototype and divided ownership across the team so everyone had clear, non-overlapping tasks.
- **Planned Issues for Part 3:**
  - **Setup:** Connect the app to Firebase Firestore ([#49](https://github.com/CMPUT301F26clasic/Clasic-events/issues/49)).
  - **Campsite Browsing & Details:** Search bar ([#1](https://github.com/CMPUT301F26clasic/Clasic-events/issues/1)), location/date/guest filtering ([#2](https://github.com/CMPUT301F26clasic/Clasic-events/issues/2)), campsite details screen ([#3](https://github.com/CMPUT301F26clasic/Clasic-events/issues/3)), join/leave lottery waitlist ([#4](https://github.com/CMPUT301F26clasic/Clasic-events/issues/4)), and rating campsites ([#16](https://github.com/CMPUT301F26clasic/Clasic-events/issues/16)).
  - **Lottery Booking & Confirmations:** View available dates for won slots ([#6](https://github.com/CMPUT301F26clasic/Clasic-events/issues/6)), select dates across multi-campsite lotteries ([#7](https://github.com/CMPUT301F26clasic/Clasic-events/issues/7)), decline won reservations ([#8](https://github.com/CMPUT301F26clasic/Clasic-events/issues/8)), and reservation confirmation via notification or CSV download ([#9](https://github.com/CMPUT301F26clasic/Clasic-events/issues/9)).
  - **Profile & Policy:** Update personal info and profile image ([#10](https://github.com/CMPUT301F26clasic/Clasic-events/issues/10)), delete profile ([#11](https://github.com/CMPUT301F26clasic/Clasic-events/issues/11)), opt out of notifications ([#13](https://github.com/CMPUT301F26clasic/Clasic-events/issues/13)), and view app policy and guidelines ([#14](https://github.com/CMPUT301F26clasic/Clasic-events/issues/14)).
  - **Owner Management:** Register campsite ([#17](https://github.com/CMPUT301F26clasic/Clasic-events/issues/17)), view/edit campsite details ([#18](https://github.com/CMPUT301F26clasic/Clasic-events/issues/18)), view registered campsites ([#20](https://github.com/CMPUT301F26clasic/Clasic-events/issues/20)), list multiple campsites in a lottery ([#21](https://github.com/CMPUT301F26clasic/Clasic-events/issues/21)), resolve lotteries and draw winners ([#24](https://github.com/CMPUT301F26clasic/Clasic-events/issues/24)), set number of winners ([#30](https://github.com/CMPUT301F26clasic/Clasic-events/issues/30)), and view waitlist entrants ([#31](https://github.com/CMPUT301F26clasic/Clasic-events/issues/31)).
  - **Admin Moderation:** Browse campsites ([#37](https://github.com/CMPUT301F26clasic/Clasic-events/issues/37)), remove campsites ([#39](https://github.com/CMPUT301F26clasic/Clasic-events/issues/39)), browse profiles ([#40](https://github.com/CMPUT301F26clasic/Clasic-events/issues/40)), and remove profiles ([#41](https://github.com/CMPUT301F26clasic/Clasic-events/issues/41)).

### November 17, 2026 — Part 3 Demo & Design Review
- **UML Alignment:** Update the UML diagram to match the actual codebase and separate larger classes for better organization.
- **Demo Action Items for Part 4:**
  - Add visibility for the lottery end and draw flow.
  - Restrict lottery views so users only see lotteries relevant to them.
  - Ensure campsite owners can view lottery entrants and full lottery lists.
  - Fix the bug preventing users from joining a lottery from the Campsite Details screen.

### November 25, 2026 — Part 3 Feedback Review & Part 4 Sprint Plan
- **KDoc & Dokka:** Add introductory purpose comments and KDoc documentation across all required source files, model classes, and public interfaces, and generate the Dokka documentation (Lab 6).
- **Test Traceability:** Label every test file and test case with its corresponding user story number so each user story is clearly covered.
- **AI Declarations:** Expand AI citations in code and tests to include the prompt and specific output/help received.
- **UML & UI Updates:** Replace descriptive boxes (such as `AdminViewModels`) with proper UML classes containing attributes and methods, fill in missing attributes/methods for `CampsiteFormViewModel` and `ProfileViewModel`, and align the final UI with the mockups/storyboards.
- **Sprint Plan & Peer Review:**
  - Sync the GitHub Kanban board with completed features (`#5`, `#16`, `#25`, `#26`, `#27`, `#28`, `#29`, `#32`, `#35`, `#69`, `#70`, `#71`) and close duplicate `#68`.
  - Complete remaining features (`#24` lottery draw persistence, `#33`/`#34` owner waitlist notifications, `#39` admin campsite removal, `#15`/`#19` QR codes, `#23` lottery capacity, `#36`/`#67`/`#47`/`#45` messaging/logs, and `#66` written reviews) by Friday so Saturday is dedicated to UI polish, UML/CRC updates, and final review.
  - All team members must submit the mandatory Part 4 peer review form.

### November 28, 2026 — Final Feature Check-In & Task Delegation
- **Pull Requests & Code Status:**
  - Dhavanil completed his assigned user stories (`#69` shared lottery and `#71` admin review removal) and prepared PRs for merging.
  - Audited `project-part-4` against the GitHub Kanban board to sync completed code (`#5`, `#16`, `#25`, `#26`, `#27`, `#28`, `#29`, `#32`, `#35`, `#69`, `#70`, `#71`) to *Done* and close duplicate issue `#68`.
- **Remaining Task Delegation:**
  - **Messaging (`#36`, `#67`, `#47`):** Keya confirmed taking on owner-to-entrant messaging (`#36`) alongside the messaging stories.
  - **QR Codes (`#15`, `#19`):** Emery confirmed he will implement QR code scanning and generation next.
  - **Color Blind Mode:** Evan completed his current commits and will finalize the color-blind-friendly palette once the final UI colors are set.
  - **Other Open Stories:** Identified remaining items to finish or wrap up (`#23` lottery capacity, `#24` saving drawn winners, `#33`/`#34` owner waitlist notifications, `#39` admin campsite removal, `#45` notification logs, and `#66` written reviews).
- **Pre-Submission Quality & Documentation Checklist:**
  - **KDoc Documentation:** Dhavanil updated KDoc headers and comments across source files to address Part 3 feedback; team members to review remaining files.
  - **Test Traceability:** Standardized labeling tests with their corresponding user story numbers (deciding between `#XX` vs. `US XX.XX.XX`).
  - **Sprint Notes & Final Review:** Compile lab and meeting notes into the repository/Wiki, aim to finish all user stories by end of day Friday, dedicate Saturday to UI polish and CRC/UML updates, and hold one final team check-in before submission.

## Project Wiki
For additional information about the project, design decisions, implementation details, and development documentation, visit our [GitHub Wiki](https://github.com/CMPUT301F26clasic/Clasic-events/wiki).

# AI Usage Log

## AI tools used

| AI model | Used for | Used by |
|---|---|---|
| Gemini | Refining code, planning | Dhavanil |
| Claude | Refined Kotlin code, error checks, pre-marking against the rubric, documentation, Git troubleshooting | Keya, Manush, Dhavanil, Steve, Evan, Emery |
| Copilot | Tiny errors, adding imports | Keya, Manush, Dhavanil, Steve, Evan, Emery |

## Claude usage

| # | Date | Prompt / subject | User story / issue | What was produced / used | Main files |
|---|---|---|---|---|---|
| 1 | n/a | "Here's the code I have, why am I unable to see the alerts" | Alerts bug | Debugging help | `Notifications.kt`, `DatabaseController.kt` |
| 2 | n/a | "This is the original UML diagram, can you help refine it and add more to the database controller" / "Does this UML diagram match everything on the GitHub repo" | Documentation | Refined UML, checked against repo | UML diagram |
| 3 | n/a | "Refine the mockups so it becomes simpler to work with the UI, not requiring too much time" | UI | Simplified mockups | Mockups |
| 4 | n/a | "Okay wait, I'm confused, everything works on the project part 4 branch but doesn't work on my branch" | Git | Git troubleshooting | Git errors |
| 5 | n/a | "Explain the search bar code to me and give me comments" | Browse | Explanation and comments | `CampsiteListScreen.kt` |
| 6 | n/a | "Make the theme colours match with the mockups" | UI | Theme colours | `Theme.kt` |
| 7 | n/a | "Make this all in the same format so I can put it on a Google Doc" | Documentation | Formatted AI-use log | n/a |
| 8 | 2026-11-03 | "Show a lottery winner the dates they can reserve" | US 01.04.01 | Help refining the available-dates logic and screen, and drafting early lottery unit tests | `AvailableDatesScreen.kt`, `Lottery.kt`, `DatabaseController.kt`, `LotteryTest.kt` |
| 9 | 2026-11-06 | "Let a winner of a multi-campsite lottery choose a campsite and dates and reserve them" | US 01.04.02 (#7) | Help refining campsite and date picking and saving the reservation, plus test suggestions | `AvailableDatesScreen.kt`, `Reservation.kt`, `BookingTest.kt`, `ReservationTest.kt` |
| 10 | 2026-11-06 | "Let a winner decline their reservation" | US 01.04.03 (#8) | Help refining the decline button and how the decline is saved, plus test suggestions | `AvailableDatesScreen.kt`, `Lottery.kt`, `BookingTest.kt` |
| 11 | 2026-11-06 | "Write UI tests for joining a lottery and fix the admin profile tests" | #4, admin tests | Help refining instrumented tests and debugging test failures | `JoinLotteryTest.kt`, `AdminProfilesScreenTest.kt` |
| 12 | 2026-11-24 | "Show a user their active and past reservations" | US 01.06.01, 01.06.02 (#27) | Help refining the My Trips lists and active/past rules, plus test suggestions | `CampsiteReservationScreen.kt`, `Reservation.kt`, `MyReservationsTest.kt` |
| 13 | 2026-11-24 | "Let a user cancel a reservation" | US 01.07.01 (#28) | Help refining the cancel button, confirm dialog and Firestore update, plus test suggestions | `CampsiteReservationScreen.kt`, `DatabaseController.kt`, `ReservationTest.kt` |
| 14 | 2026-11-24 | "Confirm a cancellation by notification and CSV" | US 01.07.02 (#29) | Help refining the cancellation message and CSV download, plus test suggestions | `CampsiteReservationScreen.kt`, `Reservation.kt`, `MyReservationsTest.kt` |
| 15 | 2026-11-24 | Campsite photo and map location: asked Claude to help finish #17 by adding a promotional photo and a map location to the register campsite form, with step-by-step code to type in myself | #17 | Help refining the photo picker (image resizing), the "Find from location" button and the coordinate checks, plus test suggestions. Owners can add or remove a photo and set a map location when registering or editing a campsite. All tests passed. | `CampsiteForm.kt`, `CampsiteFormViewModel.kt`, `CampsiteFormScreen.kt`, `Campsite.kt`, `DatabaseController.kt`, `CampsiteFormTest.kt`, `OwnerCampsiteScreenTest.kt` |
| 16 | 2026-11-25 | "Make entrants accept the campsite rules before reserving" | US 02.11.01 (#35) | Help refining the rules checkbox/dialog required before Reserve, plus test suggestions | `AvailableDatesScreen.kt`, `Reservation.kt`, `BookingTest.kt` |
| 17 | 2026-11-25 | Admin roles and View as: asked Claude to help add admin roles (admins set by a boolean in Firebase) so admin buttons on Home only show for admins, plus a Profile dropdown to view the app as a regular user; asked for pastable code and git commands | US 03.11.01 | Help refining the `AdminAccess` check (device ID and admin flag in Firestore), the in-memory "View as" setting, the "Admins only" message, and intent tests. Only admins see admin buttons and can switch to viewing as a user. All tests passed. | `AdminAccess.kt`, `HomeScreen.kt`, `ProfileScreen.kt`, `ProfileViewModel.kt`, `User.kt`, `AdminAccessTest.kt` |
| 18 | 2026-11-26 | Removing owners and admin images: asked Claude to help make removing an owner's profile also remove their campsites, and to build an admin screen to browse every uploaded image and remove one after confirming | US 03.07.01, 03.06.01, 03.03.01 | Help refining the function that deletes an owner's campsites, the admin images screen and ViewModel, the confirm dialog, and intent tests. All tests passed. | `AdminProfilesViewModel.kt`, `DatabaseController.kt`, `AdminImagesScreen.kt`, `AdminImagesViewModel.kt`, `HomeScreen.kt`, `clasiCampsiteApp.kt`, `AdminProfilesScreenTest.kt`, `AdminImagesScreenTest.kt` |
| 19 | 2026-11-27 | "Let an owner reject a reservation with a reason" | US 02.08.01 (#32) | Help refining the reject sheet, Firestore update and camper notification, plus test suggestions | `OwnerCampsiteScheduleScreen.kt`, `DatabaseController.kt`, `OwnerRejectReservationTest.kt` |
| 20 | 2026-11-27 | "Let an owner see the notifications they have sent" | US 02.10.02 (#34) | Help refining the Sent Notifications screen, view model and grouping model, plus test suggestions | `SentNotificationsScreen.kt`, `SentNotificationsViewModel.kt`, `SentNotice.kt`, `SentNoticeTest.kt`, `SentNotificationsScreenTest.kt` |
| 21 | 2026-11-27 | "Fix the browse list and lottery flow, add missing KDoc and user-story labels to tests, and fix merge conflicts" | Part 3 feedback | Bug fixes, KDoc, US test labels, merge-conflict fixes | Many files (commits `5dd2986`, `61a4df8`) |
| 22 | 2026-11-27 | Owner notifies the waitlist: asked Claude to help with US 02.10.01, where an owner sends a notification to everyone on their campsite's lottery waitlist, with step-by-step code to type myself | US 02.10.01 | Help refining the notify waitlist screen and the sending logic (skips anyone with notifications off), plus test suggestions. Entrants see it in Alerts. All tests passed. | `WaitlistNotice.kt`, `NotifyWaitlistViewModel.kt`, `NotifyWaitlistScreen.kt`, `CampsiteFormScreen.kt`, `NotificationScreen.kt`, `DatabaseController.kt`, `clasiCampsiteApp.kt`, `WaitlistNoticeTest.kt`, `NotifyWaitlistScreenTest.kt` |
| 23 | 2026-11-27 | Colour blind mode (WOW factor): asked Claude to help add a Profile dropdown with Regular and the 3 types, change the app's colours for each, and save the choice | WOW factor | Help refining the `ColorBlindMode` object, the protanopia/deuteranopia/tritanopia palettes, saving and loading the chosen mode, test suggestions, and user story text for the board. All tests passed. | `ColorBlindMode.kt`, `Theme.kt`, `MainActivity.kt`, `User.kt`, `ProfileScreen.kt`, `ProfileViewModel.kt`, `ColorBlindModeTest.kt` |
| 24 | 2026-11-28 | "Fix the leftover merge errors and add the Campsite UI theme" | UI | Merge error fixes, plus help refining the colour theme, shapes, type, shared components and icons | `ui/theme/` files, `CampsiteComponents.kt`, `res/drawable/ic_` icon XML files |
| 25 | 2026-11-29 | "Add an in-app QR scanner and a lottery start date, and write tests for reviews, messaging and logs" | US 01.12.01, 02.02.01, 02.04.03; tests for 01.13.02, 01.14.01, 02.12.01, 03.08.01, 03.12.01 | Help refining the QR scanner and QR code helpers and the registration start date, plus test suggestions | `QRScanner.kt`, `QRCode.kt`, `QRCodeTest.kt`, `ReviewsMessagesAndLogsTest.kt`, `LotteryPeriodTest.kt` |
| 26 | 2026-11-29 | "Finish the remaining user stories: admin ratings/reviews/photos, shared lotteries with other owners, campsite rules, map and calendar" | US 03.03.01, 03.06.01, 03.09.01, 03.10.01, 02.04.08, 02.01.02, 02.06.01 | Help refining the admin images and reviews screens, shared lottery with other owners, map button and availability calendar, plus test suggestions | `AdminImagesScreen.kt`, `AdminReviewsScreen.kt`, `SharedLotteryScreen.kt`, `ViewOnMapButton.kt`, `SharedLotteryTest.kt` |
| 27 | 2026-11-29 | "Fix the failing instrumented tests" | All tests (PR #100) | Help debugging scrolling and tap issues so tests pass on small screens | 11 test files, `LotteryManagementScreen.kt` |
| 28 | 2026-11-29 | "Make every screen match the full-design mockups" | UI (all screens) | Help refining the Home, Browse, Campsite details, Alerts, My trips, Profile, My Campsites, Bookings, Admin Profiles, Reservation confirmation and Sent notifications screens to match the mockups, plus the nav bar, icons and campsite scenes; tests updated to match | 13 screen/component files, 10 icons, 9 test files (commit `c73c14b`) |
| 29 | 2026-11-29 | Cartoon campsite pictures: showed Claude our UI mockups and asked for cartoon campsite pictures like the ones in them; later asked it to make the Alpine Meadow and Misty Forest scenes look nicer | UI | Help drafting 4 vector scenes (Sunset Lake, Alpine Meadow, Misty Forest, Night Sky). Each campsite always gets the same scene, picked from its ID, shown whenever it has no photo. Two scenes were redrawn after our feedback. | `scene_sunset_lake.xml`, `scene_alpine_meadow.xml`, `scene_misty_forest.xml`, `scene_night_sky.xml`, `CampsiteComponents.kt`, `CampsiteSceneTest.kt`, plus one line each in `HomeScreen.kt`, `CampsiteListScreen.kt`, `CampsiteDetailScreen.kt`, `MyCampsitesScreen.kt`, `AdminCampsitesScreen.kt`, `AvailableDatesScreen.kt`, `CampsiteReservationScreen.kt`, `ReservationConfirmationScreen.kt` |
| 30 | 2026-11-29 | Profile and admin screen redesign: asked Claude to help redesign Profile to match page 7 of the mockups using the shared components, with colour blind mode as a dropdown row; then to redesign Admin images, App policy and "Admins only" screens without changing test tags | UI | Help refining the Profile layout (header, details card, settings card, Edit photo menu), the trip count in the ViewModel, and the admin/policy screens using shared components; image scaling adjusted so the whole picture shows; tests updated. All tests passed. | `ProfileScreen.kt`, `ProfileViewModel.kt`, `ColorBlindMode.kt`, `AdminImagesScreen.kt`, `PolicyScreen.kt`, `AdminAccess.kt`, `ProfileScreenTest.kt`, `ColorBlindModeTest.kt`, `AdminAccessTest.kt`, `AdminProfilesScreenTest.kt` |
| 31 | 2026-11-30 | "Add the missing KDoc to all functions, properties and tests" | Documentation | `@param`/`@return` tags and property KDoc (comments only, no code changes) | 48 files |
| 32 | 2026-11-30 | "Add ability for admin to review owner-to-entrant message logs" | #47 | Help refining the admin screen listing owner-to-entrant message logs, the database query, and test suggestions | `AdminNotificationLogscreen.kt`, `Notificationlog.kt`, `DatabaseController.kt`, `clasiCampsiteApp.kt`, `ReviewsMessagesAndLogsTest.kt` |
| 33 | 2026-11-30 | "Fix unresolved references in the theme and CampsiteTheme colours" | UI / Theme | Fixed the default colour schemes in `Theme.kt`, hooked the custom colours object into the theme, added the `highlight` and `onHighlight` colours | `Theme.kt`, `Color.kt`, `CampsiteColors.kt` |
| 34 | 2026-11-30 | Manage Lottery redesign: told Claude the Manage Lottery page didn't match our theme and asked it to help make it shorter and easier to read | UI | Help refining the layout: Maximum winners, Maximum entrants and Registration period in one compact card, calendar date pickers, entrant list as small name chips, "Message the waitlist" button, changed CSV button text. Page is shorter and matches the theme. All tests passed. | `LotteryManagementScreen.kt`, `ReservationConfirmationScreen.kt`, `CampsiteReservationScreen.kt` |
| 35 | 2026-11-30 | Alerts: Mark all read and Decline: asked Claude to help add a "Mark all read" button and a "Decline" button on lottery win alerts, based on the mockups | UI / Alerts | Help refining "Mark all read" (clears the "New" tags and the bell dot) and the "Pick dates" and "Decline" buttons on win alerts (Decline asks for confirmation), plus 2 intent tests. Alerts page matches mockup page 6. | `NotificationScreen.kt`, `HomeScreen.kt`, `DatabaseController.kt`, `LotteryManagementScreen.kt`, `AlertsScreenTest.kt` |
| 36 | 2026-11-30 | Campsite form redesign: asked Claude to group the campsite form into cards to match the app's design | UI | Help regrouping the register/edit campsite form into cards | `CampsiteFormScreen.kt` |
| 37 | 2026-11-30 | Shared lottery redesign: asked Claude to restyle the shared lottery screen to match the app's design | UI | Help restyling the shared lottery screen | `SharedLotteryScreen.kt` |
| 38 | 2026-11-03 | Prompt not recorded: help writing tests for registering and editing a campsite | US 02.01.01 to 02.01.04 | Help drafting parts of the campsite form unit tests and owner campsite intent tests | `CampsiteFormTest.kt`, `OwnerCampsiteScreenTest.kt` |

## ChatGPT usage

| # | Date | Prompt / subject | User story / issue | What was produced / used | Main files |
|---|---|---|---|---|---|
| 1 | 2026-11-28 | Asked ChatGPT to help implement campsite QR codes that link to campsite details, and to integrate the generated QR code into the app | US 02.02.01 | QR code generation using campsite information, integration with campsite screens and navigation, and test-case assistance. The QR codes work when scanned on another device with the app installed. | `QRCode.kt`, `CampsiteDetailScreen.kt`, `MyCampsitesScreen.kt`, `clasiCampsiteApp.kt`, `QRCodeTest.kt` |
| 2 | 2026-11-28 | Asked ChatGPT to help owners update their campsite lottery listing and optionally set a maximum waitlist capacity, including help with tests | US 02.04.06, US 02.04.07 | Assistance with campsite data and Firestore logic for listing updates and optional capacity, plus tests for updating lottery information, setting/removing capacity, and validating capacity against current entrants. Helped debug test setup and Compose testing issues. | `Campsite.kt`, `DatabaseController.kt`, `LotteryManagementScreen.kt`, `LotteryCapacityTest.kt` |
| 3 | 2026-11-06 | "Write me test cases for campsites in my database" | US 02.01.01 | Draft test cases for saving and loading campsites in Firestore | `CampsiteDatabaseTest.kt` |
| 4 | 2026-11-06 | "Write me test cases for my lottery management" | US 02.04.05, US 02.09.01 | Draft intent tests for the lottery management screen | `LotteryManagementScreenTest.kt` |
| 5 | 2026-11-06 | "Provide a layout for my lotterymanagementscreen" | US 02.09.01 | UI and function layout for the lottery management screen | `LotteryManagementScreen.kt` |

## Google Gemini usage

**Estimated comprehensiveness:** Moderate for Part 4 user stories, bug fixes, tests, and meeting summary formatting. All generated code was reviewed, integrated, and tested by the team before committing.

| Date | Prompt / subject | Output used |
|---|---|---|
| 2026-11-30 | "I want to add notifications when campsite is won or lost (#5), owner booked dates (#25), and owner past/active/cancelled reservations (#26)" | Generated `OwnerCampsiteScheduleScreen.kt`, `NotificationScreen.kt` UI updates, `DatabaseController.kt` notification helpers, and `LotteryManagementScreen.kt` draw/notify button. |