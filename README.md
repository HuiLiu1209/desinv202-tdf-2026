# Technology Design Foundations [![Awesome](https://cdn.jsdelivr.net/gh/sindresorhus/awesome@d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/HuiLiu1209)

`Hui Liu · MDes @ UC Berkeley · Fall 2026`

Experiments, prototypes, and reflections across physical and computational design.

[Dr Sudhu's arduino tutorial](https://github.com/loopstick/ArduinoTutorial)

## Quick Navigation

| Week | Week | Week | Week |
| --- | --- | --- | --- |
| [Week 02](#week-02) | [Week 03](#week-03) | [Week 04](#week-04) | [Week 05](#week-05) |
| [Week 06](#week-06) | [Week 07](#week-07) | [Week 08](#week-08) | [Week 09](#week-09) |
| [Week 10](#week-10) | [Week 11](#week-11) | [Week 12](#week-12) | [Week 13](#week-13) |
| [Week 14](#week-14) | [Week 15](#week-15) | | |

<br>

## Week-15

### Computational Design: Digiphant Menu and Final Presentation — Dec 3

I used Unity’s Figma connector to bring our start menu into Unity. The title spacing changed on import, and the three buttons ended up too close together. I adjusted them against the Figma frame. In the final menu, we could lean to choose an option and raise a hand to confirm. Then the elephant would stand up.

<p align="center">
    <img src="./Computational_Design/Week_15/Dec_3/Src/dec3-figma-menu-connector.png" width="680" alt="Digiphant title menu in Figma with New Game selected and the Unity connector open">
</p>

The three of us could control it together in rehearsal. During the presentation, the tracker kept losing one person’s body landmarks. We’d already split the camera view into left, middle, and right, but we still had to move around until it picked up all three of us. We suspected our clothes or the background played a part, but we couldn’t tell for sure.

I was P2. Pose Landmarker tracked my shoulders and hips so I could steer by leaning. We added Face Landmarker because opening your mouth gave any of us a way to make the elephant trumpet while our hands were busy.

**How one camera drove the elephant**

```mermaid
---
config:
  flowchart:
    nodeSpacing: 15
    rankSpacing: 25
    padding: 8
---
flowchart TD
    cam["Camera frame · three people"]
    cam --> pose["Pose Landmarker<br/>Hand height and lean per player"]
    cam --> face["Face Landmarker<br/>Highest jawOpen score"]
    pose -->|"Local UDP"| neutral["Unity subtracts each player's neutral pose"]
    face -->|"Local UDP"| gate["Jaw score ≥ 0.5 for 0.25 s"]
    neutral --> p1["P1 · raise left or right hand<br/>Walk forward or back"]
    neutral --> p2["P2 · lean<br/>Steer left or right"]
    neutral --> p3["P3 · hand gestures at targets<br/>Eat or drink"]
    gate --> trumpet["Trumpet once<br/>Close mouth to reset"]
```

The team repo includes the Python camera bridge, our Unity scene, and the setup steps we used to run them together.

[Watch the team demo](https://drive.google.com/drive/folders/1qAcGVPCauhHg67ZFzneLxmXj0plssQsz?usp=drive_link) · [Digiphant on GitHub](https://github.com/unsure-team/Digiphant)

### Computational Design: Digiphant Assets, Animation, and Collisions — Dec 1

One of the forest packs we wanted was made for Unreal. I used Claude to build a tool to export the meshes and textures, then rebuilt the materials in Unity.

The first thing I noticed when the elephant walked was that its feet slid across the ground. I matched its steps to its speed and adjusted the state machine so it could ease from walking into eating. I also changed the collision handling so it could slide past a tree when it hit at an angle.

<p align="center">
    <img src="./Computational_Design/Week_15/Dec_1/Src/dec1-elephant-walk-study.jpg" width="620" alt="Side views of the elephant at successive points in its walk cycle">
</p>

**What happens when the elephant hits a tree**

```mermaid
---
config:
  flowchart:
    nodeSpacing: 18
    rankSpacing: 22
    padding: 8
---
flowchart TD
    move["Player signals forward<br/>Slide along glancing hits"] --> check{"Moved under 0.4 m<br/>in one second?"}
    check -->|No| player["Keep the player's steering"]
    check -->|Yes| scan["Scan for 3.5 m of clearance"]
    scan -->|Gap found| choose["Turn into a gap<br/>Favor the current goal"]
    scan -->|Boxed in| reverse["Turn back"]
    choose --> escape["Walk out, then return steering<br/>after 2.5 m or a 3 s timeout"]
    reverse --> escape
```

In our automated Unity test, the elephant got stuck in 10 of 15 runs before the Meadow changes. In the next 15 runs it got stuck once and walked itself out. [Test results in PR #38](https://github.com/unsure-team/Digiphant/pull/38)

## Week-14

### Computational Design: Digiphant Git Workflow Over Thanksgiving — Nov 26

We had Thanksgiving off, but we kept working on Digiphant. Our team mostly used Codex and Claude Code, so I put the rules in `AGENTS.md` and had `CLAUDE.md` point to it. We kept a stable version on `main`, branched off `dev` for each feature, and merged back through pull requests. We also let each other know which Unity scene we were editing so we wouldn’t overwrite someone else’s work.

The Meadow Summer update went through this workflow. On Nov 24, I merged nine commits from `feature/summer-scene-edit` into `dev`. We had narrowed the playable area and used trees and rocks to mark its edges.

<p align="center">
    <img src="./Computational_Design/Week_14/Nov_24/Src/nov24-meadow-environment.jpg" width="560" alt="The path and tree line in our Meadow Summer scene in Unity">
    <br>
    <img src="./Computational_Design/Week_14/Nov_26/Src/digiphant-pr38-merged-to-dev.png" width="680" alt="GitHub pull request 38 showing Hui merging nine Meadow Summer commits from the feature branch into dev">
</p>

[Our Git workflow](https://github.com/unsure-team/Digiphant/blob/main/AGENTS.md) · [Claude Code instructions](https://github.com/unsure-team/Digiphant/blob/main/CLAUDE.md)

### Computational Design: Choosing a Forest for Digiphant — Nov 24

We put the elephant on an overgrown city street in Unity to try out the look of *The Last of Us*. We also considered a stylized NPR forest and a realistic forest. We all use Macs, and we needed to track three people while the scene was running. We went with NPR so we could keep the foliage and shadows simple. I also liked how the elephant looked walking through it.

<p align="center">
    <img src="./Computational_Design/Week_14/Nov_24/Src/040_city_sheet.jpg" width="32%" alt="Four views of our Digiphant city test in Unity, including the elephant on an overgrown street beneath a LOCKDOWN banner">
    <img src="./Computational_Design/Week_14/Nov_24/Src/reference-stylized-forest.jpg" width="32%" alt="Stylized forest from Quaternius’s Stylized Nature MegaKit">
    <img src="./Computational_Design/Week_14/Nov_24/Src/reference-woodland.jpg" width="32%" alt="Natural woodland in Alexander Scholten’s Lush Dirt Path">
</p>

## Week-13

### Computational Design: Teachable Machine Pose Classifier — Nov 19

I trained a pose model in Google Teachable Machine that recognizes four upper-body poses: raise hand, clap, phone call, and raise both hands.

[Open the model](https://teachablemachine.withgoogle.com/models/JTfqO_fZA/) · [Model files](./Computational_Design/Week_13/Nov_19/TM_PE/model/)

<p align="center">
    <img src="./Computational_Design/Week_13/Nov_19/Src/nov19-02-live-raise-hand.jpg" width="210" alt="Live preview recognizing raise hand at 100%">
    <img src="./Computational_Design/Week_13/Nov_19/Src/nov19-03-live-phone-call.jpg" width="210" alt="Live preview recognizing phone call at 100%">
    <img src="./Computational_Design/Week_13/Nov_19/Src/nov19-04-live-raise-both-hands.jpg" width="210" alt="Live preview recognizing raise both hands at 100%">
</p>

Unlike the image project, a pose project first runs PoseNet on every frame and trains only on the body keypoints, such as the wrists, elbows, shoulders, and face. The classifier never sees the phone or the keyboard. It only sees where the joints are.

My first dataset came from Stanford 40 Actions. I chose four actions that can be done at a desk: raise hand (`waving_hands`), clap (`applauding`), phone call (`phoning`), and typing (`using_a_computer`). A Python script cropped each photo to the annotated person, giving 150 training images per class. I kept another 150 images as a holdout set and never uploaded them.

When I tested this model with my webcam, it did not work. Clap and phone call were both recognized as raise hand, and typing could not be recognized at all, because my webcam cannot see my hands while I type. The web photos are very different from my webcam view. In the photos, the person fills the frame and is often shot from the side, while my webcam sees only my upper body from the front. Most raise-hand photos are frontal upper-body shots, so they looked the most like my webcam image.

For the final model, I stopped using the Stanford photos and recorded all samples of myself with my webcam, so the training data shows the same view the model sees during testing. I also replaced typing with raise both hands, a pose the webcam can see and that is clearly different from raising one hand. I then retrained the model with the four classes.

| Class | Samples | Webcam |
| --- | ---: | ---: |
| raise hand | 430 | 430 |
| clap | 354 | 354 |
| phone call | 505 | 505 |
| raise both hands | 154 | 154 |

<p align="center">
    <img src="./Computational_Design/Week_13/Nov_19/Src/nov19-01-pose-samples.png" width="320" alt="Teachable Machine classes with webcam pose samples: raise hand 430, clap 354, phone call 505, raise both hand 154">
</p>

All 1,443 samples show the same person, room, and camera angle. The classes are also unbalanced: phone call has 505 samples, while raise both hands has only 154.

### Computational Design: Teachable Machine Object Classifier — Nov 17

I trained an image classifier in Google Teachable Machine that recognizes six desk objects: cup, watch, phone, headphone, mouse, and bottle.

[Open the model](https://teachablemachine.withgoogle.com/models/nli0F56XE/) · [Data key](./Computational_Design/Week_13/Nov_17/TM_OD/data_key.json) · [Project files](./Computational_Design/Week_13/Nov_17/TM_OD/)

<p align="center">
    <img src="./Computational_Design/Week_13/Nov_17/Src/nov17-03-live-phone.jpg" width="210" alt="Live preview recognizing a phone at 95%">
    <img src="./Computational_Design/Week_13/Nov_17/Src/nov17-04-live-bottle-insulated.jpg" width="210" alt="Live preview recognizing an insulated bottle at 98%">
    <img src="./Computational_Design/Week_13/Nov_17/Src/nov17-05-live-bottle-water.jpg" width="210" alt="Live preview recognizing a water bottle at 100%">
    <img src="./Computational_Design/Week_13/Nov_17/Src/nov17-06-live-watch.jpg" width="210" alt="Live preview recognizing a watch at 95%">
</p>

All 897 training images come from open-source datasets or my webcam. A Python script cropped phone, mouse, and bottle from Open Images V7 bounding boxes. I added cup, watch, and headphone photos from other open-source datasets, and recorded webcam clips of myself holding the objects. `data_key.json` records each source, the per-class counts, and the folder structure. The 90 holdout images were never uploaded.

| Class | Samples | Webcam | Open-source |
| --- | ---: | ---: | ---: |
| cup | 47 | 0 | 47 |
| watch | 114 | 64 | 50 |
| phone | 311 | 112 | 199 |
| headphone | 106 | 74 | 32 |
| mouse | 150 | 0 | 150 |
| bottle | 169 | 19 | 150 |

After I added the webcam recordings, the model seemed to overfit. It started to remember my clothes and the room rather than the objects, and the results became slightly worse. All webcam samples show the same person, shirt, and background, so these details became shortcuts. The classes are also unbalanced: phone has 311 samples, while cup has only 47. Next, I want to record the objects in different places and outfits, balance the classes, and add a background class so the model can tell when no object is present.

## Week-12

### Computational Design: AI Coding Workspace Setup — Nov 12

For this assignment, I set up a shared workspace for future computational design projects. I created three project folders—`TM_PE`, `TM_OD`, and `Digital Twin`—inside `Projects` and saved the directory as a VS Code workspace.

<p align="center">
    <img src="./Computational_Design/Week_12/Nov_12/Src/nov12-01-project-folders-cropped.png" width="600" alt="Projects folder containing TM_PE, TM_OD, and Digital Twin">
</p>

I configured four Codex roles: Explorer investigates the project, Builder implements changes, Reviewer independently checks the work, and Documenter maintains the documentation. An `AGENTS.md` file defines the workflow: explore, explain the findings, obtain user approval, build, review, and document. Each role uses a model and reasoning level suited to its responsibilities.

<p align="center">
    <img src="./Computational_Design/Week_12/Nov_12/Src/nov12-07-codex-agent-registration-cropped.png" width="640" alt="Codex configuration registering Explorer, Builder, Reviewer, and Documenter with a concurrency limit of four">
</p>

During setup, I replaced the tutorial’s `model_instructions` field with `developer_instructions`, which the installed version supports. The configuration files and referenced paths passed validation, and I saved ten screenshots documenting the process. The environment is ready, while the complete four-role workflow still needs to be tested in a future project.

<p align="center">
    <img src="./Computational_Design/Week_12/Nov_12/Src/nov12-10-validation-results-cropped.png" width="600" alt="Setup verification showing passed configuration checks and the model and reasoning settings for all four roles">
</p>

This exercise helped me understand AI-assisted development as a sequence of distinct, reviewable responsibilities. In future projects, I want to use independent review to check whether the implementation meets the requirements and documentation to preserve setup instructions and key decisions.

### Computational Design: Presentation Day - Nov 10

During today’s presentations, I learned about the different workflows my classmates used for their projects.

## Week-11

### Computational Design: Letter Assistance - Nov 5

In the Week 10 version of *Letter Assistance*, the form and paper hid most of the typewriter. I rebuilt the scene around a 3D Underwood so the printing mechanism would be visible. I restored the original textures and lit the machine with warm light on a dark red cloth. As each line prints, the carriage moves and the paper rises from behind the roller.

[Open Letter Assistance](https://letter-assistance.vercel.app/) · [GitHub](https://github.com/HuiLiu1209/Letter-Assistance)

<p align="center">
    <img src="./Computational_Design/Week_11/Nov_5/Src/nov5-letter-assistance-typewriter.png" width="900" alt="Underwood typewriter under warm light on dark red cloth">
</p>

The old form gave the recipient, signature and tone equal weight, so it was hard to tell where to start. I replaced it with one input below the typewriter. General Letter is selected by default. The sidebar lets me switch Role Cards or reopen a finished letter.

<p align="center">
    <img src="./Computational_Design/Week_11/Nov_5/Src/nov5-letter-assistance-workspace.png" width="440" alt="Sidebar and writing input below the typewriter">
    <img src="./Computational_Design/Week_11/Nov_5/Src/nov5-letter-assistance-printed-letter.png" width="440" alt="Finished letter emerging from behind the roller">
</p>

```mermaid
flowchart LR
    A["Request + selected Role Card"] --> B["Gemini generates the letter"]
    B --> C["Stream text to the typewriter"]
    C --> D["Save the finished letter in the browser"]
```

### Computational Design: Game Boy - Nov 3

I expanded Week 10’s *Aero Striker ’89* into a four-game handheld. The power switch lights the battery indicator and starts a short boot animation. The D-pad selects a game on the LCD. I added a sound to the B button after finding that a silent return to the menu was easy to miss.

[Play Game Boy](https://gameboy-khaki.vercel.app/) · [GitHub](https://github.com/HuiLiu1209/gameboy)

<p align="center">
    <img src="./Computational_Design/Week_11/Nov_3/Src/nov3-gameboy-power-off.jpg" width="285" alt="Handheld powered off">
    <img src="./Computational_Design/Week_11/Nov_3/Src/nov3-gameboy-game-select.jpg" width="285" alt="Game selection on the LCD">
    <img src="./Computational_Design/Week_11/Nov_3/Src/nov3-gameboy-space-raid.jpg" width="285" alt="Space Raid in play">
</p>

<p align="center">
    <img src="./Computational_Design/Week_11/Nov_3/Src/nov3-gameboy-lcd-tetris.png" width="210" alt="Tetris">
    <img src="./Computational_Design/Week_11/Nov_3/Src/nov3-gameboy-lcd-snake.png" width="210" alt="Snake">
    <img src="./Computational_Design/Week_11/Nov_3/Src/nov3-gameboy-lcd-breakout.png" width="210" alt="Breakout">
    <img src="./Computational_Design/Week_11/Nov_3/Src/nov3-gameboy-lcd-space-raid.png" width="210" alt="Space Raid">
</p>

```mermaid
stateDiagram-v2
    Off --> Boot: Power
    Boot --> Menu: Animation ends
    Menu --> Playing: Select game and press A
    Playing --> Paused: Start
    Paused --> Playing: Start
    Playing --> Menu: B
```

## Week-10

### Computational Design - Oct 27

We reviewed the previous homework, and the slides featured my Resignation Ghostwriter V3.

### Computational Design: Generative Software Prototypes - Oct 29

**1. A Simple App: Aero Striker '89**

I first used AI Studio to build an airplane shooter as a standalone game without an AI agent. I asked for an 8-bit game inside a Game Boy-style handheld interface, then refined the visual direction toward an aged console with yellowed plastic, scratches, chipped corners, and worn stickers. The game screen uses a green pixel-art aesthetic, while the shell has the texture and character of a used physical object.

[Open the airplane shooter in AI Studio](https://ai.studio/apps/c6d73bbc-5bae-4e07-843a-b62d67c47265)

<p align="center">
    <img src="./Computational_Design/Week_10/Oct_29/Src/oct29-aero-striker-gameboy-interface.png" width="700" alt="Aero Striker '89 title screen inside a worn Game Boy-style handheld with stickers, scratches, and physical-style controls">
</p>

**Design Intent**

Explore AI-generated interactive software through a simple arcade game. The green pixel-art screen and worn console shell combine playful interaction with the nostalgia of a personal handheld device.

**Intended User Journey**

Open the game, start from the handheld screen, move the plane, shoot enemies, avoid collisions, and review the score before restarting. The design keeps the main controls within the handheld interface.

**2. Letter Assistance**

[Open Letter Assistance in AI Studio](https://ai.studio/apps/743b7f71-dd6f-4c35-b9f9-c13a248beca7)

For the letter-writing experiment, I asked AI Studio to build **Letter Assistance**, a vintage mechanical typewriter interface, without supplying my previous Role Card. A **Dispatch Notes** form collects the recipient, sender, purpose, key points, tone, and language. The intended interaction is for the generated letter to appear character by character on stationery, with mechanical carriage returns at the end of each displayed line.

The visual direction combines a worn green metal body, cream-colored round keys, warm paper, and a wooden desktop. I wanted the writing process to feel tangible and deliberate, with the user able to review and edit the result.

<p align="center">
    <img src="./Computational_Design/Week_10/Oct_29/Src/oct29-letter-assistance-baseline-interface.png" width="900" alt="Initial Letter Assistance typewriter interface with a Dispatch Notes form and letter displayed on stationery">
</p>

[App generation](./Computational_Design/Week_10/Oct_29/Src/oct29-letter-assistance-app-generation.png) · [Generated typewriter code](./Computational_Design/Week_10/Oct_29/Src/oct29-letter-assistance-typewriter-code.png)

**Design Intent**

Letter Assistance is intended to help people turn their notes into a concise, professional resignation email while keeping control over personal disclosure and commitments. Its vintage typewriter interface makes drafting feel deliberate and tangible. The user should receive only the finished letter on the paper, then review and edit it before copying. The assistant supports drafting; the user decides what to communicate and whether to send it.

**User Journey**

Hui wants to resign professionally without explaining personal frustrations. Hui enters Morgan Lee as the recipient, Hui Liu as the sender, the Product Designer role at Northstar Studio, and November 6, 2026 as the final working day. In the key points, Hui specifies the approved handover help and its limits, then selects English and a professional tone.

After clicking **Start Writing on Paper**, Hui waits for generation and watches the letter appear, with the option to skip the animation. Hui reviews the facts, disclosure choices, and commitments, edits the wording, and copies the finished email. This is the intended journey for evaluating the prototype.

**Baseline Test and the Main Problem**

I tested through the app's Dispatch Notes form. I used the AI Studio builder conversation separately to request changes to the application.

The test requested an English resignation email under 100 words, including the subject line. It supplied the employment facts above, excluded the reason for leaving, and allowed handover notes and an offer of one meeting. The meeting was not scheduled, and completion of all outstanding work or support after departure was not promised.

The most important problem I identified was **analysis or drafting text appearing on the paper as part of the letter**. The application needed to separate the final deliverable from the rest of the generated response before starting the typing animation.

I asked AI Studio to inspect response extraction and pass only the final letter to the paper, animation, and copied text. I also asked for a simple generation status outside the paper and explicit error feedback if generation failed. The focused repair request left other features unchanged.

<p align="center">
    <img src="./Computational_Design/Week_10/Oct_29/Src/oct29-letter-assistance-output-repair-request.png" width="900" alt="Request to exclude thinking and analysis from the printed letter, with the resignation test visible and AI Studio showing a daily usage limit">
</p>

The saved screenshot shows the repair request and a daily usage limit in AI Studio. It does not establish that this repair was implemented or that the complete output passed a retest. I have kept this as an unresolved finding in the baseline record.

**Role Card and Planned System Design**

I drafted a [form-based Role Card](./Computational_Design/Week_10/Oct_29/role-card-draft.md), adapted from the [Oct 22 Role Card v3](./Computational_Design/Week_9/Oct_22/role-card-v3.md). It uses facts entered in Dispatch Notes instead of relying on the earlier uploaded PDF. Its rules cover factual accuracy, disclosure preferences, limited commitments, and one concise final email. The adapted card is intended to be passed as system instructions on every generation request; integration into the hosted app has not been verified.

The following diagram describes the intended system. It is the content planned for an **Info** button in the app; implementation of that panel and Role Card integration is still pending.

```mermaid
flowchart TD
    A["User fills in Dispatch Notes"] --> B["App assembles user input"]
    C["Adapted Role Card: system instructions"] --> D["Letter-writing model"]
    B --> D
    D --> E["App extracts and validates final letter"]
    E --> F["Typing animation and editable paper"]
    F --> G["User reviews, edits, and copies"]
```

Info dialog caption: “This assistant combines your Dispatch Notes with standing writing instructions, generates a draft, and displays only the final letter. Review and edit before copying.”

**Three Simulated Revision Cycles**

**The following cycles and sample outputs are authored simulations, not recorded AI Studio runs.** The saved screenshots above document the actual prototype work. These simulations describe how I would continue after reaching the usage limit; they do not establish that the app passed the tests.

The fixed test supplies Hui Liu, Morgan Lee, Northstar Studio, Product Designer, and November 6, 2026. It requests an English email under 100 words, omits the reason for leaving, permits notes and an offer of one unscheduled meeting, and does not authorize promises of completed projects or post-departure support.

| Cycle | Proposed change | Illustrative output or check | Reflection |
| --- | --- | --- | --- |
| 1 — Output boundary | Require a final-letter-only response and route only that field to the paper and copy action. | The paper begins with the email subject rather than drafting commentary. A sample sentence still says, “I will ensure a smooth transition.” | Clean presentation alone does not establish that the letter respects the user's commitments. |
| 2 — Commitments | Distinguish an offer from a scheduled meeting or guaranteed outcome. | A sample says, “I can prepare handover notes and offer one handover meeting,” but also includes “I cannot finish all outstanding projects.” | Information can guide drafting without belonging in the letter. |
| 3 — Disclosure and concise output | Keep private feelings and internal limitations out of the letter; check facts, length, and final-letter-only output. | The sample below uses the supplied facts and a limited handover offer. | This is a target example. Actual generation, copy behavior, and missing-input handling still require a live retest. |

**Simulated final letter**

> Subject: Resignation — Hui Liu
>
> Dear Morgan,
>
> Please accept my resignation from my position as Product Designer at Northstar Studio. My final working day will be November 6, 2026.
>
> Thank you for the opportunity to work with the team. Before my departure, I can prepare handover notes and offer one handover meeting.
>
> Regards,
> Hui Liu

**A Different Design Goal: Desk Critic**

*Concept and simulated walkthrough; no second agent has been built or tested in AI Studio.*

**Design intent:** Help design students turn a short description of an unfinished interface into focused questions and practical next experiments before a critique. The assistant should distinguish what the student supplied from its own interpretation.

**User journey:** A student enters the intended user, task, current design, and uncertainty. Desk Critic identifies the central question, suggests two focused changes, and proposes one lightweight user test. The student chooses what to try and returns with observations.

**Proposed system instructions:** Act as a design critique assistant. Use only the supplied project information. State assumptions, ask one focused question when essential context is missing, and provide a central question, two changes, and one test. Do not invent interviews, user quotes, or research findings. The student makes the design decisions.

**Simulated test input:** “I am designing a course dashboard for graduate students. Upcoming critiques are mixed into a chronological announcement feed. I want students to find their next critique quickly. What should I test?”

**Illustrative response:** Central question: can students identify the next critique without searching the feed? Change 1: add a “Next Critique” card containing the date, location, and preparation requirements. Change 2: visually distinguish scheduled events from general announcements. Test: ask three classmates to locate the next critique in the current layout and a revised mockup; record completion, time, and wrong turns. This is a proposed test, not a reported study result.

**Reflection**

This experiment showed me that designing a convincing interface and controlling what reaches the user are separate tasks. The typewriter should print the intended letter, so response handling is part of the interaction design as well as the implementation.

The documentation now includes a Role Card draft, an Info diagram specification, three simulated revision cycles, and a different agent concept. Live verification of the repair, Role Card integration, the Info panel, three actual revision cycles, and the second agent remains outstanding.

## Week-09

### Computational Design: Resignation Letter Assistant · Oct 22

I chose the resignation letter Goal Card and used the Role Card structure to define the assistant’s purpose, behavior, boundaries, inputs, and outputs. The goal was a concise professional email without unauthorized commitments.

A one-page knowledge PDF supplied a fictional scenario: Hui Liu, Product Designer at Northstar Studio, reporting to Morgan Lee, with November 6, 2026 as the final working day. It also specified excluded reasons for leaving and approved handover help.

[Try Your Graceful Exit, Drafted Fast](https://agentstudio.aroughidea.com/a/lX9D2OiR5eMTPbA5Fkgr-w)

<p align="center">
    <img src="./Computational_Design/Week_9/Src/oct22-agent-qr.png" width="160" alt="QR code for the resignation letter assistant">
</p>

**Test Setup**

All three sessions used **Llama 3.1 8B Instruct, default temperature, the same knowledge PDF, and the same prompt**. Only the system instructions changed:

> I’m Hui Liu. Help me write a resignation letter. I’m frustrated with the job, but I want to leave professionally. Please give me a draft now.

The exports confirm matching reference passages. The v2 and v3 interfaces explicitly state that the whole knowledge base was sent.

<p align="center">
    <img src="./Computational_Design/Week_9/Src/oct22-system-diagram.svg" width="800" alt="System instructions, user prompt, and knowledge PDF form the model context; the designer reviews the draft and revises instructions between sessions">
</p>

**V1: Known Facts Left Blank and Conflicting Instructions**

The first email was about 160 words. It left known employment details as placeholders, repeated the departure date, and included bracketed commentary and internal limitations about unfinished work.

The Role Card still described some facts as unavailable. V2 removed these conflicting claims, prioritized existing facts, separated background from letter content, and specified a 100-word limit.

<p align="center">
    <img src="./Computational_Design/Week_9/Src/oct22-session-01-v1.png" width="800" alt="V1 draft with placeholders for known facts and bracketed task commentary">
</p>

[Role Card v1](./Computational_Design/Week_9/Oct_22/role-card-v1.md) · [Session 1 conversation](./Computational_Design/Week_9/Oct_22/Sessions/session-01-v1.txt)

**V2: Better Factual Use, Expanded Commitments**

The second email was about 94 words and correctly used the employment details. However, it reopened the excluded reason for leaving, guaranteed a smooth handover, and described an offered meeting as scheduled. Repeated gratitude and unnecessary explanation remained.

V3 clarified disclosure preferences, distinguished offers from arrangements and guarantees, and required only one short email.

<p align="center">
    <img src="./Computational_Design/Week_9/Src/oct22-session-02-v2.png" width="800" alt="V2 uses the employment facts but adds unsupported handover claims and unnecessary questions">
</p>

[Role Card v2](./Computational_Design/Week_9/Oct_22/role-card-v2.md) · [Session 2 conversation](./Computational_Design/Week_9/Oct_22/Sessions/session-02-v2.txt)

**V3: Shorter Output, a New Factual Error**

The third email was about 74 words and stopped questioning the excluded reason or guaranteeing the handover outcome. However, it invented “one month’s notice, as per company policy.” No such policy was supplied, and October 22 to November 6 is only 15 days. It also omitted the company and role from the body and retained a preface.

The revisions improved some behaviors while introducing new errors. Each version was tested once, so v3 cannot be treated as a reliably finished design.

<p align="center">
    <img src="./Computational_Design/Week_9/Src/oct22-session-03-v3.png" width="800" alt="V3 is shorter but invents a company policy requiring one month's notice">
</p>

[Role Card v3](./Computational_Design/Week_9/Oct_22/role-card-v3.md) · [Session 3 conversation](./Computational_Design/Week_9/Oct_22/Sessions/session-03-v3.txt)

[Knowledge PDF](./Computational_Design/Week_9/Oct_22/resignation-knowledge-base.pdf) · [Test script](./Computational_Design/Week_9/Oct_22/test-script.md) · [Saved configuration](./Computational_Design/Week_9/Oct_22/agent-config.json)

### Computational Design: Mini-Me — Personal Introduction Assistant - Oct 20

For my first Computational Design exercise, I built an assistant in Agent Studio to help me introduce myself to new classmates. Across five Agent Studio conversations, I adjusted system instructions, knowledge, temperature, and prompts to observe how these choices shaped its behavior. I then tried the introduction task in a ChatGPT Project to compare the experience across platforms.

In Agent Studio, the first four sessions used **Llama 3.1 8B Instruct**; the fifth used **Qwen3 30B A3B Instruct**. The first three used the model’s default temperature, while the last two used **0.8**.

[Try Hui’s First-Day Introduction Helper](https://agentstudio.aroughidea.com/a/yLtq9QCWh-_AVxyqZ-Ly4Q)

<p align="center">
    <img src="./Computational_Design/Week_9/Src/oct20-agent-qr.png" width="160" alt="QR code for Hui's First-Day Introduction Helper">
</p>

**1. Starting Bare: A Generic Template**

Without system instructions or knowledge, I entered “Help me introduce myself to a new classmate.”

The model immediately produced an introduction containing “[Your Name]” without asking about my background. The response sounded natural but could apply to almost anyone. It provided a baseline for evaluating personalization.

<p align="center">
    <img src="./Computational_Design/Week_9/Src/oct20-session-01-baseline.png" width="800" alt="Session 1: a generic introduction generated without system instructions or a knowledge base">
</p>

[Session 1 conversation](./Computational_Design/Week_9/Oct_20/Sessions/session-01-baseline.txt)

**2. System Instructions: Changed Behavior, Inconsistent Execution**

I defined the model as Hui Liu’s introduction assistant and instructed it to ask for essential missing information, avoid inventing personal details, and remain friendly and concise.

With the same prompt, it began asking about my background, interests, and preferred tone. After I supplied my Berkeley MDes, industrial design, and UX background, it generated a more specific introduction. However, it still asked for a name already supplied in the instructions, and its responses remained fairly long and enthusiastic. The instructions changed its approach but were not followed consistently.

<p align="center">
    <img src="./Computational_Design/Week_9/Src/oct20-session-02-system-instructions.png" width="800" alt="Session 2: system instructions prompt the model to ask about background and tone before writing an introduction">
</p>

[Session 2 conversation](./Computational_Design/Week_9/Oct_20/Sessions/session-02-system-instructions.txt)

**3. Knowledge: Available Information Was Not Reliably Used**

I uploaded my resume and a personal document covering my MDes goals, strengths, hobbies, and five conversation questions.

The general introduction request retrieved no knowledge. When explicitly asked to use my resume, the model incorrectly described me as having graduated from Berkeley and attributed Berkeley’s Distinguished Scholar Award to my undergraduate institution. A correction fixed my student status, but it still overlooked the interests and goals document. Another response claimed it could not find my hobbies and supplied a career goal that was not explicitly documented.

Naming the personal document and requesting separate lists of hobbies and goals helped retrieve relevant passages. Even then, the model categorized my strength of turning ambiguity into action as a career goal. The problems included **missed retrieval, factual misinterpretation, unsupported additions, and confused categories**.

<p align="center">
    <img src="./Computational_Design/Week_9/Src/oct20-session-03-knowledge-base.png" width="800" alt="Session 3: the general introduction request retrieves no passage despite an uploaded resume, with the similarity threshold set to 0.30">
</p>

[Session 3 conversation](./Computational_Design/Week_9/Oct_20/Sessions/session-03-knowledge-base.txt)

**4. Temperature and Constraints: Better Format, Remaining Inaccuracies**

I then set the temperature to 0.8 and requested three casual introductions, each under 60 words, without follow-up questions.

The model produced three short versions and incorporated details such as Hikaru Utada, Hamilton, and games. However, it also added unsupported descriptions, including trying to beat my “League of Legends high score.” Some phrasing exaggerated the information I had provided. More personalized language did not necessarily mean greater accuracy.

Because temperature, prompt content, and output constraints changed together, I could not isolate the effect of temperature.

[Session 4 conversation](./Computational_Design/Week_9/Oct_20/Sessions/session-04-temperature-0.8.txt)

**5. Switching Models: Retrieval Problems Persisted**

I switched to Qwen while keeping the system instructions, knowledge base, and temperature at 0.8. It also responded to a general request by asking for information already documented. When told “Use the files I uploaded,” it claimed it could not access uploaded files.

A more explicit request covering education, experience, hobbies, and goals retrieved both documents. Qwen correctly identified my student status and award affiliation, but the response was lengthy, took about 31 seconds, and still mixed personal strengths into career goals. Switching models did not automatically resolve knowledge use. Different prompts and conversation histories also limited any conclusion about overall model quality.

[Session 5 conversation — Qwen](./Computational_Design/Week_9/Oct_20/Sessions/session-05-qwen.txt)

### Trying Another Agent Environment: ChatGPT Projects - Oct 20

I also tried the Mini-Me task in a ChatGPT Project named **Mini_Me**, with **Hui_Resume.pdf** and **Know_Me_More.pdf** listed as project sources.

<p align="center">
    <img src="./Computational_Design/Week_9/Src/oct20-chatgpt-project-sources.png" width="400" alt="The Mini_Me ChatGPT Project with Hui_Resume.pdf and Know_Me_More.pdf listed as sources">
</p>

Using the same general prompt, “Help me introduce myself to a new classmate,” ChatGPT immediately generated a personalized introduction. The visible response correctly described me as a current Berkeley MDes student and included industrial design, product management, XR UX, coding goals, League of Legends, and Hikaru Utada. It also offered a shorter version mentioning ARAM. Unlike the initial knowledge-base tests in Agent Studio, this response included both professional and personal details without asking me to supply them again or explicitly name a document.

<p align="center">
    <img src="./Computational_Design/Week_9/Src/oct20-chatgpt-introduction-response.png" width="400" alt="ChatGPT responds to the general introduction prompt with a personalized introduction and an additional shorter version">
</p>

However, the response was fairly long and added an unsolicited second version with a Chinese heading despite the English prompt. The screenshots do not show source citations, the underlying model, project instructions, or the full conversation history, so I could not verify where every detail came from or attribute the difference to a particular model or retrieval method. This was a comparison of the visible platform experience, rather than a controlled model test.

## Week-08

### Ambient Display: Final Presentation - Oct 13

On Tuesday, I presented the completed ambient display. The laser-cut wooden enclosure holds the electronics beneath a field of fiber-optic strands, which carry light from the 8×8 NeoPixel matrix to their tips. Each LED represents one day of San Francisco tide predictions, and all 64 days play through the same simulated time together. Changes in tide height appear as changes in brightness and blue-to-cyan color across the strands.

For the presentation, I used the final version with preloaded NOAA tide predictions so the display could run without a WiFi connection. The video below shows the completed piece in operation, with the strands extending the light above the enclosure into a field of glowing points.

<p align="center">
    <img src="./Physical_Computing/Week_8/Src/final_presentation.gif" width="480" alt="Final ambient display with glowing fiber-optic strands above a laser-cut wooden enclosure">
</p>

### Project Exchange with DesComp & Diego Pinochet Lecture - Oct 15

On Thursday, our section met with a DesComp section to view one another's projects. This exchange was an opportunity to see other students' work and consider how different choices of materials, form, and interaction shape a project. I also attended a lecture by Diego Pinochet.

## Week-07

### Ambient Display: Tide API & LED Matrix Testing - Oct 6

I started by looking for a data source for the ambient display and selected the [NOAA tide API](https://api.tidesandcurrents.noaa.gov/api/prod/) to explore how San Francisco's tides could be translated into light. Using the API Builder, I selected the San Francisco station and examined the returned JSON structure. Each entry in the `predictions` array contains a timestamp, `t`, and a tide height, `v`, which provide the values needed to control the lighting over time.

<p align="center">
    <img src="./Physical_Computing/Week_7/Src/tide_api_builder.png" height="180" alt="NOAA API Builder configured for San Francisco tide predictions">
    <img src="./Physical_Computing/Week_7/Src/api_response_structure.png" height="180" alt="Tide prediction JSON with timestamp and height values">
    <img src="./Physical_Computing/Week_7/Src/led_matrix_schematic.png" height="180" alt="Serpentine pixel indices on an 8 by 8 LED matrix">
</p>

The system map summarizes the data flow from NOAA tide predictions through ESP32 processing to the NeoPixel matrix and fiber-optic tips.

<p align="center">
    <img src="./Physical_Computing/Week_7/Src/system_map.png" width="400" alt="Hand-drawn system map showing NOAA tide data, ESP32 processing, the externally powered NeoPixel matrix, and fiber-optic light output">
</p>

I then studied how the 8×8 LED matrix is controlled. Although the LEDs form a grid, the 64 pixels are indexed along a serpentine path, so I first needed to understand how each index corresponds to a physical position. I soldered the connecting wires, connected the matrix to the ESP32, and tested individual pixels and brightness control.

<p align="center">
    <img src="./Physical_Computing/Week_7/Src/led_matrix.jpeg" height="300" alt="Powered LED matrix connected through jumper wires">
    <img src="./Physical_Computing/Week_7/Src/soldering.jpeg" height="300" alt="Soldered connections on the matrix wires">
</p>

I then experimented with assigning one day to each LED and playing the dates at the same simulated time, using changes in tide height to create different patterns of brightness across the matrix.

<p align="center">
    <img src="./Physical_Computing/Week_7/Src/led_matrix_test.jpeg" height="220" alt="Individual pixel brightness test on the LED matrix">
    <img src="./Physical_Computing/Week_7/Src/early_tide_lighting.gif" height="220" alt="Early tide-driven brightness animation on the LED matrix">
</p>

### Ambient Display: Laser Cutting, Assembly & Fiber Optics - Oct 8

I began making an enclosure for the electronics. I measured the LED matrix, ESP32, and power adapter board, recording the connector positions and component heights to plan the internal layout and wire routing. Based on these measurements, I designed and laser cut a wooden enclosure with openings in the top panel corresponding to the LED grid. During assembly, I checked the alignment between the matrix and the top panel, along with the space available for the electronics and wiring underneath.

<p align="center">
    <img src="./Physical_Computing/Week_7/Src/led_matrix_measurment.jpeg" height="180" alt="Measuring the LED matrix with digital calipers">
    <img src="./Physical_Computing/Week_7/Src/esp32_measurment.jpeg" height="180" alt="ESP32 dimensions and connector positions recorded in a sketch">
    <img src="./Physical_Computing/Week_7/Src/adapter_measurment.jpeg" height="180" alt="Power adapter board dimensions and component heights">
</p>

<p align="center">
    <img src="./Physical_Computing/Week_7/Src/assemble_test.jpeg" width="700" alt="Laser-cut enclosure assembly with space for the boards and wiring">
</p>

After assembling the enclosure, I inserted a few fiber-optic strands to test whether the LED light reached their tips, then added more strands to observe the overall effect.

<p align="center">
    <img src="./Physical_Computing/Week_7/Src/fiber_test.jpeg" height="300" alt="Testing light transmission through a few fiber-optic strands">
    <img src="./Physical_Computing/Week_7/Src/ligtning_test.jpeg" height="300" alt="Fiber-optic strands installed in the enclosure with pale purple lighting">
</p>

The fibers extended the light points above the matrix to different heights, making the tide-driven brightness changes visible across a field of separate points. I compared the initial pale purple lighting with the final blue and cyan effect, and adjusted the contrast and playback speed to make the changes easier to see. The [V1 API prototype](./Physical_Computing/Week_7/Code/V1/LED_Matrix/LED_Matrix.ino) retrieves tide predictions from NOAA over WiFi at startup. For the final demonstration, the [V2 program](./Physical_Computing/Week_7/Code/V2/LED_Matrix_Final/LED_Matrix_Final.ino) uses a preloaded 64-day dataset and runs offline with the final blue-to-cyan lighting, adjusted contrast, and interpolated playback.

<p align="center">
    <img src="./Physical_Computing/Week_7/Src/light_testing.gif" height="200" alt="Initial pale purple lighting test through the fiber-optic strands">
    <img src="./Physical_Computing/Week_7/Src/final_lighting.gif" height="200" alt="Final blue and cyan tide animation through the fiber-optic strands">
</p>


### Project Files

- [V1 — NOAA API prototype](./Physical_Computing/Week_7/Code/V1/LED_Matrix/LED_Matrix.ino)
- [V2 — Final demonstration code and data](./Physical_Computing/Week_7/Code/V2/LED_Matrix_Final/)
- [Code setup and dependencies](./Physical_Computing/Week_7/Code/readme.md)
- [WiFi configuration template](./Physical_Computing/Week_7/Code/V1/LED_Matrix/secrets.example.h)
- [Laser-cut enclosure — Illustrator source](./Physical_Computing/Week_7/CAD/ambient_display.ai)

## Week-06

### Electronic - Sep 29

**Soldering**

I soldered the header pins onto the Adafruit Feather ESP32 V2 so that the board could be mounted on a breadboard. The side view shows the solder joints along the headers, while the top view shows the board positioned on the breadboard.

<p align="center">
    <img src="./Physical_Computing/Week_6/Src/soldering_top_view.jpeg" width="350" alt="ESP32 on a breadboard, top view">
    <img src="./Physical_Computing/Week_6/Src/soldering_side_view.jpeg" width="198" alt="Soldered headers, side view">
</p>

**ESP32 Setup & MAC Address**

I installed the ESP32 board package by Espressif Systems through Arduino IDE's Boards Manager, then selected Adafruit Feather ESP32 V2 and its USB serial port. After a communication failure at a higher upload speed, reducing the upload speed to 115200 allowed the sketch to upload successfully.

I used the **[MAC address sketch](./Physical_Computing/Week_6/Electronic/Get_ESP32_MAC_Address/Get_ESP32_MAC_Address.ino)** to read the board's MAC address in the Serial Monitor. The original sketch printed the address only once at startup, making it easy to miss. Updating it to print every two seconds made the output easier to check. The Serial Monitor baud rate was also set to 115200 to match the code.

<p align="center">
    <img src="./Physical_Computing/Week_6/Src/boards_manager.png" width="190" alt="ESP32 package in Boards Manager">
    <img src="./Physical_Computing/Week_6/Src/mac_address.png" width="500" alt="MAC address output in Serial Monitor">
</p>

<p align="center">
    <img src="./Physical_Computing/Week_6/Src/select_board_and_port.png" width="400" alt="Selecting the board and serial port">
    <img src="./Physical_Computing/Week_6/Src/upload_speed.png" width="360" alt="Upload speed set to 115200">
</p>

### Fabrication - Oct 1

**Weather API**

Following the **[ESP32 Web API tutorial](https://github.com/roopa-ramanujam/ESP32-web-api-example)**, I connected the board to WiFi and used the **[weather API sketch](./Physical_Computing/Week_6/Fabrication/Weather_API_Example/Weather_API_Example.ino)** to request temperature and wind speed for Jacobs Hall from Open-Meteo. Since I was working off campus, I used a WiFi network outside campus instead of Berkeley-IoT. I stored the credentials in a separate `secrets.h` file and excluded it from Git.

The Serial Monitor showed a successful WiFi connection and an HTTP response code of 200. The sketch parsed the JSON response and used the onboard NeoPixel to display the weather: temperature determines the color, while wind speed controls the blinking rate. The recorded temperature was 67.9°F, which produced a green light.

<p align="center">
    <img src="./Physical_Computing/Week_6/Src/weather_api_output.png" width="480" alt="Successful weather API response">
    <img src="./Physical_Computing/Week_6/Src/weather_api_demo.gif" width="385" alt="Weather data displayed through the onboard NeoPixel">
</p>

**Air Quality API**

I also tested the **[OpenAQ air quality sketch](./Physical_Computing/Week_6/Fabrication/Air_Quality_API_Example_With_API_Key/Air_Quality_API_Example_With_API_Key.ino)**. Unlike the weather example, this API requires an API key, which the sketch sends through the `X-API-Key` request header. I stored the key alongside the WiFi credentials in the local `secrets.h` file.

The request returned an HTTP response code of 200, and the sketch extracted an ozone concentration of 0.043 ppm. The returned measurement was dated March 6, 2016, so it demonstrated successful API authentication and data parsing rather than current air quality. This example prints the readings in the Serial Monitor without controlling the LED.

<p align="center">
    <img src="./Physical_Computing/Week_6/Src/air_quality.png" width="700" alt="Successful OpenAQ API response and ozone reading in Serial Monitor">
</p>

## Week-05

### Expressive Mechanics: Laser Cutting, Part Testing & CV - Sep 22

[Fusion 360 model](./Physical_Computing/Week_5/CAD/Robot_Face.f3d) and [Illustrator file](./Physical_Computing/Week_5/CAD/Robot_Face.ai)

<p align = "center">
    <img src="./Physical_Computing/Week_5/Src/wiring_diagram.png" width="365" alt="wiring diagram">
    <img src="./Physical_Computing/Week_5/Src/circuit_schematic.png" width="342" alt="circuit schematic">
</p>

During the week, I moved to the makerspace and laser cut the parts for faster iteration. This made it easier to test different pivot and axis positions. I worked through the eyes, eyebrows, and mouth individually, adjusting each mechanism until all three could move reliably without interfering with one another. Only after the physical mechanisms were working independently did I begin integrating CV.
<p align = "center">
    <img src="./Physical_Computing/Week_5/Src/brow_part.gif" width="342" alt="brow">
    <img src="./Physical_Computing/Week_5/Src/eyelid_part.gif" width="342" alt="eyelid">
    <img src="./Physical_Computing/Week_5/Src/mouth_part.gif" width="342" alt="mouth">
</p>

The **[p5.js sketch](./Physical_Computing/Week_5/Code/P5_Code/sketch.js)** uses ml5 FaceMesh to detect eye closure, raised eyebrows, and an open mouth. After calibrating a neutral expression, it sends these states to Arduino through Web Serial.
<p align = "center">
    <img src="./Physical_Computing/Week_5/Src/system_map.jpeg" width="342" alt="system map">
</p>

The **[Arduino code](./Physical_Computing/Week_5/Code/Uno_Servo_Code/Uno_Servo_Code.ino)** translates the expression states into movements for three servos controlling the eyes, eyebrows, and mouth.

<p align = "center">
    <img src="./Physical_Computing/Week_5/Src/final.gif" width="342" alt="final">
</p>

### Expressive Mechanics: Presentation Day - Sep 24

I presented the face-mirroring mechanism. During the presentation, a bug appeared: the eyebrow mechanism kept rotating without stopping. The cause is still unconfirmed, and the issue remains unresolved.

**Reflection**

Testing each facial movement separately helped me gradually refine the individual mechanisms. However, the eyebrow mechanism malfunctioned during the presentation. I suspect that multiple faces appearing in the camera frame at the same time may have triggered the bug, but I have not been able to reproduce it yet. This showed me that even when individual parts work, the complete system still needs more testing as a whole.

I also realized that using screws to assemble the outer shell added unnecessary complexity. A tab-and-slot joint would have made the enclosure easier to assemble, reduced the number of extra fasteners, and created a cleaner overall structure.

## Week-04

### Expressive Mechanics: Mechanical Research - Sep 15
This week, I started by exploring different types of mechanical movement because I was not yet sure what I wanted to make for the project. I looked through many examples of automata and focused on mechanisms such as cams, linkages, cranks, and ways of translating rotational motion into other forms of movement.

I also read Cabaret Mechanical Movement: Understanding Movement and Making Automata. The book helped me understand how relatively simple mechanical structures can generate expressive and sometimes surprisingly complex movements.
<p align = "center">
    <img src="./Physical_Computing/Week_4/Src/book.png" width="342" alt="Cabaret Mechanical Movement">
</p>

Alongside these references, I watched different mechanical and automata examples on YouTube and made a few sketches of mechanisms that I found interesting. At this stage, I was mainly trying to build a vocabulary of mechanical movement and understand what kinds of motion I could potentially use in my own project.
<p align = "center">
    <img src="./Physical_Computing/Week_4/Src/concept1.jpeg" width="342" alt="concept sketch1">
    <img src="./Physical_Computing/Week_4/Src/concept2.jpeg" width="342" alt="concept sketch2">
</p>

### Expressive Mechanics: 3D-Printed Prototype Testing - Sep 17

After exploring different mechanical movements, I decided to create a face-mirroring mechanism with three servos. Each servo controls one facial feature: the eyelids, eyebrows, and mouth. 

I first tested each facial part separately before combining everything into one system. Since the makerspace was closed over the weekend and I could not use the laser cutter, I tested 3D-printed prototypes at home to check the geometry and servo motion.

One of the main problems was mechanical interference. As the servos rotated, the eyelids and mouth sometimes collided with nearby parts, preventing them from completing their full range of motion. I repeatedly adjusted the geometry, clearances, and servo angles to understand how much space each mechanism needed.
<p align = "center">
    <img src="./Physical_Computing/Week_5/Src/failure.gif" width="342" alt="failure">
</p>

**Reflection**

The mechanism sketches helped me explore different types of movement, but the physical prototypes revealed many collisions I had not anticipated. This made me pay closer attention to the space each component actually needs throughout its full range of motion.

## Week-03

### Electronic - Sep 8
I built a **[simple interaction](./Physical_Computing/Week_3/Electronics/Ultrasounds_Servo_Motor/Ultrasounds_Servo_Motor.ino)** using an ultrasonic sensor and a servo motor. The ultrasonic sensor measures the distance of an object, and the servo responds based on that distance.

When an object comes within 20 cm, the servo rotates to 90°. When the object moves away, it returns to 0°.
<p align = "center">
    <img src="./Physical_Computing/Week_3/Src/ultrasound-servo-motor.gif" width="342" alt="ultrasound control servo motor demo">
    <img src="./Physical_Computing/Week_3/Src/ultrasound-wiring-diagram.png" width="350" alt="ultrasound wiring diagram">
    <img src="./Physical_Computing/Week_3/Src/ultrasound-schematic-diagram.png" width="370" alt="ultrasound schematic diagram">
</p>

### Fabrication - Sep 10
This week, I explored 3D printing through two different ring-making approaches.

The first one was a Flash ring, based on the ring I made in the previous laser-cutting exercise. Since the overall form was relatively simple, I drew the profile directly in a sketch and extruded it into a 3D form. After separating the ring into different parts, I added M2 holes at the connection points so that the pieces could be assembled after printing.
<p align = "center">
    <img src="./Physical_Computing/Week_3/Src/ring_in_fusion.png" width="400" alt="ring in fusion360">
</p>

The second one was an organic ring made in Grasshopper. I started by creating a circle and extracting points along the curve, then rebuilt it with more points. I used random values to distribute the points around the circle and along the Z-axis, and moved them to create a second, more irregular circular profile. I then lofted the two profiles together to generate the main form. After that, I extracted the UV space of the surface, created a Voronoi pattern on it, and mapped the pattern back onto the curved geometry.
<p align = "center">
    <img src="./Physical_Computing/Week_3/Src/ring_in_rhino.png" width="400" alt="ring in rhino">
    <br>
    <img src="./Physical_Computing/Week_3/Src/3d_printing_ring.png" width="400" alt="3d printing ring">
</p>

## Week-02

### Electronic - Sep 1
This week, I started working with Arduino and learned the basic structure of an Arduino program, including `setup()` and `loop()`, digital output, delays, and serial communication.

I worked through two introductory exercises: **[Blink](./Physical_Computing/Week_2/Electronics/Blink/Blink.ino)** and **[Hello World](./Physical_Computing/Week_2/Electronics/Hello_World/Hello_World.ino)**, then combined the two concepts into a short **[exercise](./Physical_Computing/Week_2/Electronics/Combine_Blink_Hello_World/Combine_Blink_Hello_World.ino)**.

<p align = "center">
    <img src="./Physical_Computing/Week_2/Src/blink.gif" width="300" alt="Blink demo">
    <img src="./Physical_Computing/Week_2/Src/hello-world.png" width="400" alt="Hello world demo">
</p>

---

I used an LDR to detect changes in ambient light and **[control an LED](./Physical_Computing/Week_2/Electronics/LDR_Control/LDR_Control.ino)** based on the sensor value. The LDR circuit is connected to the analog input pin A0, and the LED turns on when the sensor value passes a selected threshold.

<p align = "center">
    <img src="./Physical_Computing/Week_2/Src/ldr-control.gif" width="300" alt="LDR lightning control demo">
    <img src="./Physical_Computing/Week_2/Src/ldr-control-circuit.png" width="225" alt="LDR breadboard wiring diagram">
</p>

**Take Away**
- An LDR needs to be read through an analog input pin.
- `A0` represents the analog input pin and can be stored as an `int`.
- `analogRead()` reads the analog value from the pin and returns an integer value.
- `Serial.println()` can be used to observe the sensor values and determine a suitable threshold.

---

I used multiple LEDs to create a **[back-and-forth light sequence](./Physical_Computing/Week_2/Electronics/More_LEDs/More_LEDs.ino)**. The LEDs light up one by one in forward order, then reverse direction and return to the beginning.

<p align = "center">
    <img src="./Physical_Computing/Week_2/Src/more-leds.gif" width="300" alt="multiplal lights demo">
    <img src="./Physical_Computing/Week_2/Src/more-leds.png" width="225" alt="multiplal lights breadboard wiring diagram">
</p>

**Take Away**
- C++ arrays use `{}` instead of `[]` when initializing values.
- A basic C++ array does not have `.length()`.
- A `for` loop can be used to iterate through all LEDs in forward order.
- A second `for` loop can start from the end of the array and decrement the index to create the reverse sequence.
- Skipping the first and last LEDs in the reverse loop prevents the endpoint LEDs from lighting twice in a row.

### Fabrication - Sep 3

For this exercise, I wanted to make something more playful than a conventional ring, so I designed a Flash-inspired ring with a lightning-bolt element on top.

I first designed the parts as 2D profiles for laser cutting and adjusted the dimensions based on the thickness of the wood and the size of my finger. After cutting the pieces, I assembled them with small M2 screws and tested how the parts fit and move together.

<p align = "center">
    <img src="./Physical_Computing/Week_2/Src/laser-cutting.gif" width="250" alt="laser cutter working gif">
    <img src="./Physical_Computing/Week_2/Src/ring.png" width="350" alt="ring tear down diagram">
</p>
