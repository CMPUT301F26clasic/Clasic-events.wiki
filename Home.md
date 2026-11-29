# Welcome to the Clasic-events wiki!

## Project Description
**Clasic-events** is an Android application designed to facilitate event registration through a lottery-based system. The application aims to provide users with a fair and accessible way to register for events, while allowing organizers to manage events and participant selection.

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

## Project Wiki
For additional information about the project, design decisions, implementation details, and development documentation, visit our [GitHub Wiki](https://github.com/CMPUT301F26clasic/Clasic-events/wiki).

## AI Usage
Our team used AI tools to help with parts of this project. All AI-assisted code was reviewed, tested, and edited by the team member responsible for it. Files with AI help include a citation comment at the top, for example:

`// Parts of this file were written with help from Claude (Anthropic), 2026-11-03`

| Tool | How it was used |
| :--- | :--- |
| Claude (Anthropic) | Help writing Compose screens, view models, and tests; resolving Git merge conflicts; explaining Firestore usage |
| ChatGPT (OpenAI) | Suggested UI and function layouts for some screens (e.g. Register Campsite screen) |
| GitHub Copilot | Code autocompletion in Android Studio |
| Gemini (Google) | Debugging build and Gradle errors |
```[cite: 280, 281]