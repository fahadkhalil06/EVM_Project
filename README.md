<div align="center">

<!-- Animated title: hosted SVG animation; no separate image/assets file is required. -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&pause=1100&color=18A999&center=true&vCenter=true&width=850&lines=Electronic+Voting+Machine;Cast+Votes+%7C+View+Results+%7C+Reset+Election;Arduino+UNO+%2B+Digital+Logic+Design" alt="Animated Electronic Voting Machine title" />

<p>
  <strong>A simple Arduino-based voting machine prototype built for the Digital Logic Design Lab.</strong>
</p>

<img src="https://img.shields.io/badge/Platform-Arduino%20UNO-00979D?style=for-the-badge&logo=arduino&logoColor=white" alt="Arduino UNO badge" />
<img src="https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++ badge" />
<img src="https://img.shields.io/badge/Project-Digital%20Logic%20Design-6C63FF?style=for-the-badge" alt="Digital Logic Design badge" />

</div>

---

## About the Project

The **Electronic Voting Machine (EVM)** is an educational hardware project developed for the **Digital Logic Design (DLD) Lab**. It uses an Arduino UNO and five push buttons to let users cast votes for three sample political parties, view the vote percentages and leading party through the Arduino Serial Monitor, and reset the voting session.

The project demonstrates how digital input states, conditional logic, counters, and basic embedded programming can be combined to model a simple voting workflow.

> **Note:** This is a classroom prototype for learning and demonstration. It is not a production-ready or election-certified voting system.

## Features

- **Three voting options:** PTI, PMLN, and PPP (sample choices used in the project).
- **Button-based input:** A separate push button registers a vote for each option.
- **Live feedback:** The Serial Monitor confirms when a vote is registered.
- **Results calculation:** Displays total votes, the leading party, and each party's vote percentage.
- **Reset control:** A dedicated button clears all vote counters and restarts the session.
- **Button debouncing:** Uses a 200 ms software debounce interval to reduce accidental multiple registrations caused by button bounce.
- **No external pull-up resistors required for the inputs:** The sketch configures the Arduino pins with `INPUT_PULLUP`.

## How It Works

1. The Arduino starts and prints the voting instructions to the Serial Monitor.
2. A voter presses one of the three party buttons.
3. The corresponding counter increases and a confirmation message is printed.
4. The results button calculates the total votes and percentage share for each party.
5. The reset button sets all three counters back to zero.

### Voting Workflow

```mermaid
flowchart TD
    A([Start / Power on]) --> B[Initialize five button inputs]
    B --> C[Show voting instructions in Serial Monitor]
    C --> D{Which button is pressed?}
    D -->|Button 1| E[Increment PTI counter]
    D -->|Button 2| F[Increment PMLN counter]
    D -->|Button 3| G[Increment PPP counter]
    D -->|Button 4| H[Calculate totals and percentages]
    D -->|Button 5| I[Reset all counters to zero]
    E --> J[Print vote confirmation]
    F --> J
    G --> J
    H --> K[Display winner and party percentages]
    I --> C
    J --> C
    K --> C
```

## Hardware Components

| Component | Purpose |
|---|---|
| Arduino UNO | Reads button inputs and runs the voting program |
| 5 push buttons | Three voting inputs, one results button, and one reset button |
| Breadboard | Holds the push buttons and wiring |
| Jumper wires | Connect the buttons to the Arduino and ground |
| USB cable / computer | Uploads the sketch and displays output through the Serial Monitor |

## Button Pin Configuration

The pin assignments below match the supplied Arduino code.

| Function | Button | Arduino Digital Pin |
|---|---:|---:|
| Vote for PTI | 1 | D3 |
| Vote for PMLN | 2 | D4 |
| Vote for PPP | 3 | D5 |
| Show results | 4 | D6 |
| Reset votes | 5 | D7 |

Each button is wired between its assigned digital input and GND. The sketch uses `INPUT_PULLUP`, so an unpressed button reads `HIGH` and a pressed button reads `LOW`.

## Software and Concepts

| Area | Tools / Concepts |
|---|---|
| Microcontroller | Arduino UNO |
| IDE | Arduino IDE |
| Programming language | Arduino C++ |
| Input handling | `digitalRead()`, `pinMode()`, `INPUT_PULLUP` |
| Timing | `millis()` |
| Logic | `if` statements, Boolean states, comparisons |
| Vote counting | Integer counters |
| Output | Serial communication at 9600 baud |
| Reliability improvement | Software button debouncing |

## Running the Project

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Connect the Arduino UNO to your computer using a USB cable.
3. Wire the five push buttons according to the pin configuration above.
4. Open the supplied `.ino` sketch in Arduino IDE. If the code is saved as a `.txt` file, copy it into a new Arduino sketch and save it as `EVM.ino`.
5. Select **Arduino UNO** under **Tools → Board** and choose the correct port under **Tools → Port**.
6. Upload the sketch to the board.
7. Open **Tools → Serial Monitor** and set the baud rate to **9600**.
8. Press the buttons to cast votes, show the results, or reset the counters.

### Serial Monitor Output

At startup, the program displays instructions similar to:

```text
Voting Machine Ready!
Press button 1 to vote for PTI
Press button 2 to vote for PMLN
Press button 3 to vote for PPP
Press button 4 to show results
Press button 5 to reset votes
```

After a vote, it prints a confirmation message. When the results button is pressed, it displays the leading party and the percentage share for PTI, PMLN, and PPP.

## What I Learned

Through this project, I gained practical experience with:

- Connecting physical input devices to Arduino digital pins.
- Understanding `HIGH` and `LOW` states and active-low button inputs.
- Using `INPUT_PULLUP` to configure button inputs.
- Tracking button state changes and applying a debounce interval.
- Using counters and conditional logic to process votes.
- Calculating vote totals and percentage results.
- Sending program output to the Arduino Serial Monitor.
- Testing and debugging a basic embedded system.

## Current Scope and Limitations

This implementation is intentionally simple and intended for lab learning. The supplied code:

- Keeps vote counts in program memory (RAM); counts are cleared when the board restarts or the reset button is pressed.
- Does not identify or authenticate individual voters, so it cannot enforce one vote per person.
- Does not save a permanent audit record of votes.
- Displays results through the Serial Monitor; it does not implement an LCD or wireless result display.
- Uses software debouncing, not a complete election-security mechanism.

These limitations are useful directions for future development and should be considered before using a voting system in any real election.

## Possible Future Improvements

- Add voter authentication and eligibility checks.
- Add persistent storage and a verifiable audit trail.
- Add an LCD for standalone result display.
- Add an audible confirmation indicator.
- Define explicit tie handling for equal vote counts.
- Improve physical protection and independent verification of recorded results.

## Team

**Course:** Digital Logic Design (DLD) Lab  
**Institution:** Shaheed Zulfikar Ali Bhutto Institute of Science & Technology (SZABIST)  
**Project:** Electronic Voting Machine

**Team Members:**
- Muneeb Jan
- Khadija Jabbar
- Umar Saeed
- Fahad Khalil
- Ayesha Tariq
- M. Samiullah

---

<div align="center">

**Built as a university learning project to explore digital logic through a practical Arduino prototype.**

</div>
