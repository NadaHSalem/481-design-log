# 481 - Design Log Team #46

A chronological record of the team's design research, meetings, and decisions.

> **How to read this log:** Each entry lists its type, an objective, the findings or discussion, and (where applicable) open questions and action items. Every action item has an **Owner**, listed by first name.

---

## September 17, 2026: Swipe-to-Type Software Approach

**Type:** Research
**Author:** Nada Salem
**Objective:** Identify a software approach for swipe-to-type and define the supporting development tooling.

### Approach
Swipe-to-type is the main software problem for this project. Developing it from scratch would be too expensive, so the team will build on open-source implementations instead. Both classical and neural implementations exist, and the pros and cons of each will be weighed.

| Implementation | Type | Approach | Notes |
|---|---|---|---|
| [CleverKeys](https://github.com/tribixbite/CleverKeys) | Neural | ONNX-based neural model to decipher gestures | — |
| [FlorisBoard](https://github.com/florisboard/florisboard) | Classical | Its own statistical gesture classifier | Popular, but still in beta |
| [AnySoftKeyboard](https://github.com/AnySoftKeyboard/AnySoftKeyboard) | Classical | Geometric path-matching algorithm | — |

### Required Adaptations
- Most candidates are Android keyboard apps. Only the gesture-decoding algorithm is needed, so the rest of each app must be stripped away.
- Licensing must be checked: open source does not mean unrestricted. GPL-3.0, for example, has a copyleft requirement, while Apache-2.0 does not.
- The algorithms are complex and numerous, which makes selection difficult and costly to get wrong. An approach should be chosen only once the underlying algorithm is well understood, reusing existing work wherever possible.

### Debugging GUI
- A GUI for testing and debugging is needed as development progresses, and a good process should be established early.
- Proposed: a simple Python application built with PyQt. Nada has prior Qt experience.
- Requirements are still to be defined. Visual representation of data will help, especially for firmware tasks that may be disjointed from software development.

### Symposium Website
Low priority, but recorded here so it is not forgotten as a software task.

### Action Items

| # | Action | Owner | Status |
|---|---|---|---|
| 9/17-1 | Understand the underlying swipe-to-type algorithms, then choose an approach | Nada | Closed |
| 9/17-2 | Review licensing (e.g. GPL-3.0 copyleft vs. Apache-2.0) for each candidate repo | Nada | Closed |
| 9/17-3 | Strip the gesture-decoding algorithm out of the Android keyboard apps | Nada | Closed |
| 9/17-4 | Define requirements for the debugging setup | Nada | Open |
| 9/17-5 | Build a simple PyQt debugging GUI | Nada | Closed |
| 9/17-7 | Symposium website (low priority, later) | Nada | Open |

---

## September 17, 2026: Sensing Architecture Options

**Type:** Research
**Author:** Ryan Scomazzon
**Objective:** Compare candidate sensing architectures for the ring and wristband form factors, and survey other form factors.

### Ring

| Architecture | Pros | Cons | Risk level | Links |
|---|---|---|---|---|
| Optical flow + time-of-flight (TOF) + IMU | • Redundant data points for data fusion | • Does not detect small movements of the distal finger joint<br>• Off-the-shelf optical flow sensors are not designed for close range, so a custom lens is required<br>• Difficult to detect when the finger is raised from the surface<br>• Only works on surfaces with a lot of detail | TBD | — |
| IMU + flex detection | • Accurate representation of distal movement | • High drift expected when using only the IMU for yaw<br>• No muscles are in the finger, so ECG cannot be used for flex<br>• A force-sensor approach would have a lot of noise from other movements | TBD | — |
| Thumb ring camera | • Absolute reference point minimizes drift<br>• Versatile | • Computer vision (CV) requires external compute and introduces latency from bandwidth limitations | TBD | — |

### Wristband

| Architecture | Pros | Cons | Risk level | Links |
|---|---|---|---|---|
| Ultrasonic/TOF triangulation + IMU for tap detection | • Self-contained<br>• Likely accurate position | • Signal may reflect off the skin or detect too high a point on the finger<br>• Cannot detect release in the same spot as a tap | TBD | — |
| Mouse sensor on skin to detect deformation directly under the wristband | • Self-contained<br>• Can detect finger release if the finger has moved | • Likely difficult to differentiate strong close and near-far movements (possibly acceptable)<br>• Cannot detect release in the same spot as a tap | TBD | — |
| AC phase shift detection | • Very accurate | • Needs a ring<br>• May be difficult to implement | TBD | [Demo video](https://www.youtube.com/watch?v=9hu8MNuvCHE) |
| Camera facing the wrist | • Self-contained<br>• High accuracy<br>• Versatile | • Excess compute needed for CV<br>• Bandwidth limitations introduce latency for offboard compute | TBD | — |
| Neural band detecting pitch and yaw of the index finger with ECG | • As intuitive as a ring | • Less direct sensors, so reading the data may be difficult | TBD | — |

### AC Phase Shift: Reference Paper
The approach is based on [SkinTrack](https://modernmobile.cs.washington.edu/docs/skintrack.pdf).
- The authors achieved an average error of about 7 mm. Even reaching within 50% of that (about 10 mm error) would not be good enough for our purposes.
- They used the AD8302 phase comparator.
- Issues they noted:
  - Accuracy changes throughout the day.
  - Pushing harder registers as motion.
  - An ML model was used to get positions, though fairly reliable classical relations were also found.
- Phase shift finger detection experiments are planned; results will be documented.

### Other Form Factors
- **Tablet in pocket:** interaction through fabric.
- **Inside-out glasses tracking:** finger contact detection would be very difficult, and line-of-sight issues are likely.
- **Gaze-based eye tracking:** not discreet; users would look very odd.

### Open Questions
- Can skin deformation, sensed optically, be used for pitch detection?

---

## September 20, 2026: IMU Research

**Type:** Research
**Author:** Akshaya
**Objective:** Shortlist candidate IMUs for the ring.

### Candidate Parts

| Part | Axes | Key features | Price | Link |
|---|---|---|---|---|
| Bosch BMI270 | 6-axis (accelerometer + gyroscope, capturing acceleration and rotation) | • Small<br>• Power efficient | $6.61 | [DigiKey](https://www.digikey.ca/en/products/detail/bosch-sensortec/BMI270/9974486) |
| STMicroelectronics LSM6DSV16X | 6-axis (accelerometer + gyroscope) | • Embedded machine-learning core runs motion recognition and event detection inside the IMU, cutting host processing and power<br>• Basic tap or motion detection runs on the chip without waking the main microcontroller | $8.98 | [DigiKey](https://www.digikey.ca/en/product-highlight/s/stmicroelectronics/lsm6dsv16x-inemo-3-axis-accelerometer-and-gyroscope) |

### Open Questions
- Is on-chip tap and motion detection (without waking the main microcontroller) something the design needs?

---

## September 22, 2026: Weekly Meeting

**Type:** Meeting
**Objective:** Settle IP handling and housekeeping, and narrow down how to detect touch and fingertip position for the ring.

### IP
- Groups have patented after the symposium before. However, a project that is publicly disclosed before a patent is filed creates a legal loophole risk.

### Housekeeping
- A separate private GitHub repo will hold private code.
- WARG is running a sensor fusion event series on September 22 at 8 pm (E7 5343).

### Touch Detection
- The IMU can pick up vibrations, but it is unclear how to detect the finger leaving the skin surface.
- Candidate ways to determine whether a touch registered:
  - Wristband-to-ring AC implementation
  - A software check for whether a word is completed
  - Muscle actuation and blood flow changes in the finger during touch
- Optical flow sensors are mostly designed for 8 cm or more, so the lens would have to be replaced.

### Fingertip Sensing Modes
- Infrared to detect the fingertip.
- Ultrasonic to detect the fingertip.

### Software
- Look into what bigger companies are using.
- Implement on a trackpad as a proof of concept.

### Action Items

| # | Action | Owner | Status |
|---|---|---|---|
| 9/22-1 | Set up a separate private GitHub repo for private code | Nada | Closed |
| 9/22-2 | Investigate muscle actuation and blood flow changes during touch | Ben | Closed |
| 9/22-3 | Look into what bigger companies are using for software | Unassigned | Open |
| 9/22-4 | Implement on a trackpad as a proof of concept | Nada | Closed |
| 9/22-5 | Think of DOEs to test what is viable for the ring | Ryan | Closed |
| 9/22-6 | Trial the FIGlab implementation | Ryan | Open |
| 9/22-7 | Test with a drawing tablet | Shruthi | Closed |

---

## September 24, 2026: Finger Biomechanics Research

**Type:** Research
**Author:** Ben Ngo
**Objective:** Evaluate whether finger anatomy supports blood-flow-based tap detection, and identify alternative ways to track contact.

### Hand Anatomy
Each finger has distal, middle, and proximal phalanges.

### Blood Flow Tracking for Finger Tap
Blood flow tracking is unlikely to work, for two reasons:
1. Blood flow changes are mostly contained in the distal capillaries, so a change in the proximal phalanx is unlikely.
2. People will likely tap with the tip of the finger, which means contact at the nail as well.

### Alternative Contact Tracking
- Capacitive touch on the side of the ring for a "writing mode".
- Capacitive touch on the side of the ring (similar to wireless earbud controls) could also provide backspace, undo, and other commands.
- The input may not need to be tapping a surface at all. Touching the index finger and thumb together could serve as the input.

---

## September 24, 2026: Tracking Finger Position in 3D Space

**Type:** Research
**Author:** Ben Ngo
**Objective:** Outline how to track the general position of the fingertip in 3D space.

### Approach
- An IMU provides the general position tracking.
- Candidate methods for tracking the fingertip relative to the ring:
  - Optical flow
  - TOF
  - Ultrasonic

### Open Questions
- How should fingertip position be mapped to an algorithm that detects handwriting?
- How should the system calibrate to a surface used as a keyboard, especially one that is not flat (e.g. the hand)?

### Timeline
- 2D tracking of the fingertip in a larger form factor by EOT.

---

## September 29, 2026: Weekly Meeting

**Type:** Meeting
**Objective:** Prepare the requirements presentation, compare battery options, and review finger tracking and IMU choices.

### Presentation
- Open question: is there a minimum displacement criterion?
- Criteria and constraints need to be separated and cleaned up.
- **Criteria:**
  - Accuracy vs. precision on the keyboard
  - Resolution, tuned down to 0.5 mm, with the usable range cleaned up
- The presentation is on September 30 at 4 pm.

### Software
- Test the feel of a drawing tablet for swipe-to-type.

### Battery
- Candidate: a 3.7 V, 20 mAh special-shaped cell (UFine UFX0947-13; datasheet on ufinebattery.com).
- Other suppliers to consider: LiPol (smart ring LiPo), UFine (curved batteries), lipobattery.us.
- Grepow can go down to a minimum order quantity (MOQ) of 5, but shipping is expensive.

### Finger Tracking
The preferred stack will be chosen at the next weekly meeting.

| Approach | Notes |
|---|---|
| Strain sensors on the phalanges | Sideways motion could also trigger the strain sensor. Possibly manageable with sensor fusion plus a pressure sensor. |
| Force myography (FMG) and pressure sensing | To investigate |
| Optical sensor tracking the skin surface | A mouse is needed for prototyping, but there is no compatible dongle |
| Acoustics | Reference: Ring-a-Pose (ACM, 10.1145/3699741) |
| Light sensor to the fingertip | To investigate |

### IMU
- Two candidate parts. Size and power efficiency should be about the same for both.
- The STM part has embedded AI, with basic tap and motion detection and state machine logic on the chip.
- A 9-axis IMU lets the magnetometer correct for drift.
- Open questions: what sampling rate is targeted, and what is the power efficiency?

### Action Items

| # | Action | Owner | Status |
|---|---|---|---|
| 9/29-1 | Test the feel of a drawing tablet for swipe-to-type | Nada | Closed |
| 9/29-2 | Clean up criteria vs. constraints | All | Closed |
| 9/29-4 | Add a slide on the main approaches | Ben | Closed |
| 9/29-5 | Revisit finger tracking and choose a preferred stack | All | Open |
| 9/29-6 | Find out what the STM embedded AI does and whether it saves compute power | All | Open |
| 9/29-7 | Keep investigating the IMU: power efficiency, sampling rate, 9-axis | All | Open |

---

## October 8, 2026: Weekly Meeting

**Type:** Meeting
**Objective:** Rework the requirements and assign sections of the PDP.

### Terminology
- **Objective:** what is ideal (want).
- **Constraint:** whether a solution is viable (need).
- **Criteria:** which option is better (compare, via the decision matrix).

### Open Questions on Requirements
- Do constraints have to be quantifiable? Is safety a constraint?
- Can a parameter be an objective, with a stricter value of the same parameter as a constraint? For example, a 0.5 cm resolution objective vs. a 1 cm resolution constraint. An example should be added to clarify.
- Should the PDP restate the motivation and background? Probably yes.
- Why not put all objectives in the criteria? So far only the most important ones were included.
- How should requirements be defined across form factors?
  - A high-level decision matrix for the general solution (ring vs. watch vs. eye tracking) looks very different from one for the technology within a solution (sensing types).
  - Precision and accuracy depend heavily on the solution and input scheme chosen.
  - Are we expected to compare general solutions or implementations, and which is requested for the ring?

### IMU Progress
- An Arduino and IMU were picked up. Lockers are available in E2 (rent from EngSoc, $10 deposit).
- The IMU cannot distinguish a moving finger from a rotating body.
- Option: use an IMU with an onboard processor that performs sensor fusion and noise filtering. Its power consumption is still being checked.

### Action Items

| # | Action | Owner | Status |
|---|---|---|---|
| 10/8-1 | Write PDP: Introduction & Need Identification (incorporate feedback) | Ryan | Closed |
| 10/8-2 | Write PDP: Problem Definition, Objectives, Constraints, and Criteria | Ryan | Closed |
| 10/8-3 | Write PDP: Alternate Design Solutions and Design Selection Matrix | All | Closed |
| 10/8-4 | Write PDP: Patent Review | Nada, Shruthi, Ryan | Closed |
| 10/8-5 | Write PDP: Project Timeline | Ben | Closed |
| 10/8-6 | Prepare PDP: Quality of Presentation | All | Closed |
| 10/8-7 | Check the power consumption of the IMU with an onboard processor | Akshaya, Shruthi | Closed |

## October 14, 2026: Weekly Meeting

**Type:** Meeting  
**Objective:** Review sensor and battery procurement, clarify PDP requirements and design selection expectations, and finalize presentation responsibilities.

### Sensor Research and Procurement

An Instagram creator's finger-tracking project was identified as a useful reference for the team to review. She initially experimented with an IMU but appears to have abandoned that approach. Reverse-searching her resources led to an optical flow sensor.

Current sensor procurement plans:

- **Optical flow:** Purchase a sensor from AliExpress.
- **TOF:** Borrow a time-of-flight sensor from MES rather than purchasing one. The sensor was already signed out, so availability needs to be checked in person. Infrared and ultrasonic alternatives are also available.
- **IMU:** Continue using the IMU already obtained from MES. Although its chip is end-of-life (EOL), purchasing a replacement is not yet necessary.

Additional sensor purchases can be deferred while the team evaluates the components available through MES.

### Battery Research

- **AliExpress:** The closest suitable battery found has a capacity of 15 mAh.
- **Specialty supplier:** Minimum order quantity (MOQ) is 5 units, with a fixed shipping cost.
- **Group purchasing:** Mahir's group may also be interested in small batteries, potentially allowing the teams to share shipping costs.

### PDP Requirements Clarifications

**Objectives, Constraints, and Criteria**

- Constraints do not all need to be quantifiable. Qualitative constraints, such as ergonomics and material safety, should still be included.
- Avoid defining the same parameter as both an objective and a constraint using different thresholds (e.g., 1-hour battery life as an objective and 5-hour battery life as a constraint).
- Such parameters should instead be placed under constraints or used as evaluation criteria.
- Objectives may also be included as criteria in the design selection matrix.

**Design Selection Matrix**

- At least three alternative design solutions must be considered in the PDP.
- The comparison can remain at a high level; detailed technical decisions about individual sensors are not required.
- A high-level comparison may limit the ability to evaluate technical requirements, since different form factors (e.g., ring vs. wristband) may have different requirements.
- Evaluation criteria should be measurable where possible. Examples include:
  - Ease of use, approximated by the number of components.
  - Bill of materials (BOM) cost.

**Presentation**

- Slides from previous presentations may be reused.
- The Introduction and Need Identification section can build on previous work, incorporating feedback and reducing unnecessary detail.
- Strong evidence supporting the need for the project should be retained.

### PDP Responsibilities

| Section | Weight | Owner |
|---|---|---|
| Introduction & Need Identification | 20% | Ryan |
| Problem Definition, Objectives, Constraints, and Criteria | 20% | Akshaya |
| Alternate Design Solutions and Design Selection Matrix | 20% | Ben, Akshaya |
| Patent Review | 20% | Nada, Shruthi, Ryan |
| Project Timeline | 5% | Ben |
| Quality of Presentation | 15% | All |

### Action Items

| # | Action | Owner | Status |
|---|---|---|---|
| 10/14-1 | Review the Instagram creator's finger-tracking project and resources | All | Closed |
| 10/14-2 | Purchase an optical flow sensor from AliExpress | Ryan | Closed |
| 10/14-3 | Visit MES to check TOF sensor availability and investigate infrared/ultrasonic alternatives | Shruthi | Open |
| 10/14-4 | Prepare PDP: Introduction & Need Identification, incorporating previous feedback | Ryan | Closed |
| 10/14-5 | Prepare PDP: Problem Definition, Objectives, Constraints, and Criteria | Akshaya | Closed |
| 10/14-6 | Prepare PDP: Alternate Design Solutions and Design Selection Matrix | Ben, Akshaya | Closed |
| 10/14-7 | Prepare PDP: Patent Review | Nada, Shruthi, Ryan | Closed |
| 10/14-8 | Prepare PDP: Project Timeline | Ben | Closed |
| 10/14-9 | Finalize PDP presentation slides and review presentation quality | All | Closed |

## October 21, 2026: Weekly Meeting
**Type:** Meeting  
**Objective:** Prepare for PDP presentation.

Not much to report here, besides rehersal for PDP on the 22nd. Await feedback from instructors and peers to move forward.

---

## November 3, 2026: Weekly Meeting

**Type:** Meeting  
**Objective:** Down-select the microcontroller, decide the demo approach, review sensor progress, and assign component orders and advisor meeting prep.

### Microcontroller

- A microcontroller is needed regardless, so the team will buy the dev board for it.
- **ESP:** Ruled out. It has Wi-Fi and is a significant power draw.
- **Nordic:** Current down-select.

### Software and Demo

There is no way to push notifications from a phone to the glasses, so the demo needs a workaround. Options considered:

- Screen mirror from the phone.
- **Build an app that emulates a conversation, with an AI chatbot to respond.**
- Figure out a way to push notifications from the phone to the glasses (hardest).
- Use Raven glasses instead, which supports push notifications natively.

**Conclusion:** Continue developing for Snap Spectacles with the AI chatbot app.

### Sensors

**Time-of-flight (TOF)**

- The TOF sensor works.
- Close range currently reads as invalid.
- A better alternative should be investigated.

**Optical flow**

- Not yet initiated.

**IMU (Shruthi)**

- Tap detection is plausible.
- X/Y detection is difficult without another sensor to correct drift. Only the gyro was used, so results were fairly inaccurate.

**IMU (Ryan)**

- The IMU on the dev board is obsolete.
- An OTS IMU was picked instead (about $9 per component):
  - Low-power mode that allows a tap-detection interrupt
  - Built-in capacitive touch processor
  - Onboard processor for AI
  - Not very power hungry
  - Capable, but the datasheet is complicated

### Electrical Architecture

- **Module:** nRF chip.
- **Bus:** I2C. It uses fewer wires, and higher speed is probably not needed.
- **External charger:** Ben owns it.

### Charging Mating

- Option: power on the outside, ground on the inside.
- Exact charging location and architecture still need to be determined, including the pad location on the FPC.

### Battery

- Open question: is a fuel gauge chip needed to detect battery charge and capacity?

### Flashing

- The ring's FPC will have exposed ZIF fingers.
- An interface is needed from the FPC to the dev board.
- Akshaya owns the flashing jumper. Candidate parts:
  - [Nordic nRF54L15-DK](https://www.digikey.ca/en/products/detail/nordic-semiconductor-asa/NRF54L15-DK/25601516)
  - [Tag-Connect TC2050-IDC-NL](https://www.digikey.ca/en/products/detail/tag-connect-llc/TC2050-IDC-NL/2605367)
  - [AliExpress listing 1](https://www.aliexpress.com/item/1005006070515937.html)
  - [AliExpress listing 2](https://www.aliexpress.com/item/1005006970596333.html)

### Purchasing

| Item                    | Details                                                | Owner | Timing                            |
|-------------------------|--------------------------------------------------------|-------|-----------------------------------|
| SOC dev board           | ~$70 each, order 2                                     | Ryan  | Now                               |
| SOC modules             | ~$4.70 each; marketplace product; order ~10 eventually | n/a   | Hold off for now                  |
| IMU and IMU dev board   | n/a                                                    | Ryan  | Now                               |
| Batteries               | n/a                                                    | Ben   | Order today                       |
| TOF dev board           | Maybe                                                  | n/a   | Not needed right now              |

### Budget

- Ben will itemize costs in an Excel budget.
- Rough per-unit assumptions: $120 for fabrication, plus component costs (~$50 per board), plus shipping.
- Factor in attrition.

### Open Questions

- Is a fuel gauge chip needed for battery capacity detection?
- Can the TOF sensor be made to work at close range, or is a different sensor needed?
- How can the glasses receive phone notifications beyond the demo workaround?

### Action Items

| #       | Action                                                                                                   | Owner   | Status |
|---------|----------------------------------------------------------------------------------------------------------|---------|--------|
<<<<<<< HEAD
| 11/3-1 | Follow up with Raven (ask about realistic timeline, early units, background apps, and a texting app)     | Ryan    | Open   |
| 11/3-2 | Email VPG again to see if the team can borrow a Vision Pro                                               | Ben     | Open   |
| 11/3-3 | Document IMU testing                                                                                     | Shruthi | Open   |
| 11/3-4 | Look into TOF libraries for close-range detection                                                        | Akshaya | Open   |
| 11/3-5 | Look for a better TOF board                                                                              | Ryan    | Open   |
| 11/3-6 | Bring up optical flow ASAP (target: CP Thursday)                                                         | Akshaya | Open   |
| 11/3-7 | Order battery today                                                                                      | Ben     | Open   |
| 11/3-8 | Claim space for electrical components: rough component placement and FPC sizing                          | Ben     | Open   |
| 11/3-9 | Determine exact charging location and architecture, and identify the pad location on the FPC             | Ben     | Open   |
| 11/3-10 | Own the external charger                                                                                | Ben     | Open   |
| 11/3-11 | Look into a flashing adapter for the dev board and own the flashing jumper                              | Akshaya | Open   |
| 11/3-12 | Rent lockers from E2 and ask Paul about E7 lockers                                                      | Shruthi | Open   |
| 11/3-13 | Itemize costs in an Excel budget (fabrication, components, shipping, attrition)                         | Ben     | Open   |
| 11/3-14 | Fit for different fingers: build a rough finger data set; get Ryan MCO by end of Saturday.             | Ben     | Open   |
| 11/3-15 | Order 2 SOC dev boards                                                                                  | Ryan    | Open   |
| 11/3-16 | Order IMU and IMU dev board                                                                             | Ryan    | Open   |

---

## November 17, 2026: Weekly Meeting

**Type:** Meeting
**Objective:** Review IMU/electrode, software, ToF, electrical and mechanical progress, and set the FPC critical path and priorities ahead of Thursday's checkpoint.

### IMU + Electrodes (Shruthi)
- The nRF SDK setup takes a very long time.
- Accelerometer and gyroscope data can be read.
- Tap detection register: it could read something, but sensitivity is off. Next step is to try different tap detection configurations.
- Will try reading electrode voltage tonight, and visualize electrode change vs. finger change.

### Software (Nada)
- Architecture diagram is complete ([diagram](https://drive.google.com/file/d/1rasPFIwLTYAvb3Ati4-BSTqSw8Frlvqo/view?usp=sharing)).
- Look for potential implementation and edge cases from open-source architectures.
- Additional implementation idea: use context and next-word prediction as weighting for "candidate extraction" in the Spectacles app.
- The FDP requires the team to show calculations. Nada will prepare for Thursday. Open question: should a PPT be created to formalize this?
- The implementation is based on AnySoftKeyboard, which has no copyright restrictions.
- Triage might be best done on the ring if the ML core can be enabled. The IMU ML core appears to allow training and then uploading weights.

### ToF (Akshaya)
- A new ToF sensor is being bought.
- Resolution at close range is still not very precise, but good enough to detect the delta for lifts and jolts in a tap.
- ToF is needed so optical flow can correct angular measurements. Optical flow is effectively a camera looking at an angle, and the ToF converts angular distance to linear distance.
- Potentially use 2 optical flow sensors, though this might not work.

### Software Checkpoint (CP)
- Ring sensing architecture CP (master): 11/19.
  - Fuse sensors into x, y positions.
  - Determine how to sense tap, swipe, and lift.
- Priority order:
  1. Electrodes
  2. Prof meeting
  3. Software architecture

### Electrical
- Board rev 1 is done, with initial dimensions.
- Changes to make: component-to-component tolerances.
- The SoC region might have to increase.

### Mechanical
- Initial fitting of FPC rev 1 into the ring: some changes are needed. The flex is a little too long at the moment, but a compromise is probably possible.
- Open question: how do solder mask and bump height affect the final FPC height?
- CP for Thursday.
- FEA for the flex and bends.
- Mounting of the IMU and optical flow for development.
- To do before shipping the electrical design:
  - Exposed pads opening
  - Mounting solutions
- Increase the ring size, see how that works, and print a prototype.
- Send new bend regions between rigids to Ryan.
- Potential solution to reduce the size of the debug connector: 0.1 stiffener + 0.2 board folded over for flashing.

### FPC Critical Path
- Ryan to pitch new stiffener outlines; Ben to report back on how much space is needed between each module.
- Ben to pitch new ring sizes with the current FPC. By Thursday the team can see whether it is satisfied. If not:
  1. Move the IMU placement.
  2. Remove the LED and change the mezzanine connector to a ZIF, folded (potentially on the side).
- Ben to analyze room for folding pads and thicknesses (potentially 0.1 + 0.2).
- Ben to check mounting solutions, the connection to the electrodes, and charging contacts.
- Shruthi to test electrode and IMU alignment.
- Ben to help finish the outline by Tuesday 11/24; Ryan to aim to finish routing by 11/29.

### FDP / Prof Meetings
Numbers and calculations are needed for:
- Tap detection: frequency and sampling time
- Error and drift

### Open Questions
- How do solder mask and bump height affect the final FPC height?
- Can the IMU ML core be enabled so triage runs on the ring?

### Action Items

| # | Action | Owner | Status |
|---|---|---|---|
| 11/17-1 | Try reading and visualize electrode readings tonight | Shruthi | Open |
| 11/17-2 | Characterize the IMU | Shruthi | Open |
| 11/17-3 | Characterize optical flow and ToF | Akshaya | Open |
| 11/17-4 | Get expertise for sensors by 11/19 | Shruthi, Akshaya | Open |
| 11/17-5 | Prepare calculations for the FDP (Thursday) | Nada | Open |
| 11/17-6 | Discuss and send initial FPC changes to Ryan | Ben | Open |
| 11/17-7 | Pitch new stiffener outlines | Ryan | Open |
| 11/17-8 | Report back on how much space is needed between each module | Ben | Open |
| 11/17-9 | Pitch new ring sizes with the current FPC (by Thursday) | Ben | Open |
| 11/17-10 | Analyze room for folding pads and thicknesses (potentially 0.1 + 0.2) | Ben | Open |
| 11/17-11 | Check mounting solutions | Ben | Open |
| 11/17-12 | Design the connection to the electrodes | Ben | Open |
| 11/17-13 | Design the charging contacts | Ben | Open |
| 11/17-14 | Test electrode and IMU alignment | Shruthi | Open |
| 11/17-15 | Help finish the FPC outline by 11/24 | Ben | Open |
| 11/17-16 | Finish FPC routing by 11/29 | Ryan | Open |

---

## November 18, 2026: Ring Hardware Component Sizing and Clearances

**Type:** Research
**Author:** Ryan Scomazzon
**Objective:** Estimate component sizes and clearances for the ring hardware, as the first step in the hardware design. Builds on the current electrical architecture ([Elec](https://www.notion.so/Elec-3e2121da43ca80bdaf99ff8ec58bd10a?pvs=21)).

### General Flex Dimensions
- Width: 8 mm.
- 2-3 layer flex:

| Stackup | Total thickness | Breakdown |
|---|---|---|
| 2L estimate | 104 µm | 55 µm CVL, 24 µm Cu, 25 µm PI |
| 3L estimate | 166 µm | 27.5 µm CVL, 12 µm Cu, 25 µm PI |

### Main Modules

| Module | Part | Footprint | Space to account for | Main concerns | Links |
|---|---|---|---|---|---|
| IMU | LSM6DSV16X | 2.5 × 3 × 0.83 mm | 4.6 × 4.9 mm around the IMU. Requires two 0201 or 0402 caps along one edge, and no vias or traces below the package. | • Must be securely mounted to prevent added noise in measurements<br>• Must be mounted on the side of the ring to accommodate the interface for capacitive tap detection; the enclosure must also support it | [Datasheet](https://www.st.com/resource/en/datasheet/lsm6dsv16x.pdf) |
| Optical flow | PAT9125EL | 3.5 × 3.2 × 1.0 mm | 4.8 × 6.7 mm. Requires 5 caps; the 10 µF caps are most likely 0402. | • Should face exactly downwards, since any shifting could cause warping<br>• Needs an optical window, fixed relative to the outer shell | [Datasheet](https://www.epsglobal.com/Media-Library/EPSGlobal/Products/files/pixart/PAT9125EL-TKITPAT9125EL-TKMT.pdf?ext=.pdf) |
| ToF | VL53L4CD | 4.4 × 2.4 × 1 mm | 7.1 × 4.0 mm | • Cannot face straight down, since that direction is occupied by the optical flow sensor. Not ideal, but the angle can be derived. It should still point as far down as possible, at an easily derivable angle<br>• Needs an optical window | [Datasheet](https://www.lcsc.com/datasheet/C3178291.pdf), [Cover window dimensions](https://www.st.com/en/imaging-and-photonics-solutions/vl53l4cd.html#cad-resources) |
| SoC module | HJ-N54_SIP-L15 (chip: nRF54L15) | 4.5 × 4.5 × 1.1 mm | Keepout: 7.5 × 6.6 mm. Requires a Pi filter for antenna tuning (three 0201 parts). Antenna keepout on the pin 1 corner of the chip. | • Antenna: no copper, ground pour, battery, magnets or metal beyond it<br>• Programming access: account for it with a ZIF finger<br>• Stiffeners cannot be SUS; use FR4 or alternatives | [HJ-SIP datasheet](https://resource.hjsip.com.cn/en/HJ-N54L_SIP_(Based%20on%20NRF54L15)%20build-in%20or%20external%20antenna%20BLE6.0%20wireless%20transmission%20module_20260104173739A322.pdf), [LCSC datasheet](https://www.lcsc.com/datasheet/C54021748.pdf) |

### ToF Cover Glass Guidelines
Source: [ST AN5231, Cover Glass Guidelines for the Single-Zone Time-of-Flight Sensor](https://www.st.com/resource/en/application_note/an5231-cover-glass-guidelines-for-the-singlezone-timeofflight-sensor-stmicroelectronics.pdf).
- To prevent crosstalk, the ToF module should be as close to the cover glass as possible.
- The sensor has two holes, one Tx and one Rx for the laser. Each needs an optical window, with a blocking window in between.
- Tilt between the sensor and the window must be under 5 degrees.

### Charging
- Charger pads are placed on the "inner ring", to avoid exposed pads on the outside. Sealing the pads against sweat must be considered.
- Chip: BQ25155YFPT (ball chip).
  - Package: 2.0 × 1.6 × 0.5 mm.
  - Implementation: 6.8 × 4.6 mm including passives. Via-in-pad is required.
  - Height: caps can go above the 0.5 mm package height; assume 0.8 mm to be safe.

### Ring Width Budget
Notes are still in progress.
- Battery thickness: 1.65 mm (1.5 mm battery × 1.1 for battery size increase over its lifetime).
- FPC: 1.2 + 0.2 (calculation incomplete).
- ToF and optical flow module: 3.5 × 7.7 mm, with 2 mm modules on either side.

### Open Questions
- How far can the charging tabs be from the charging network, and where do the caps go?
- If a flap is wanted for exposed charging pads, should it be at the opposite end from the battery tabs?

---

## November 18, 2026: Ring Sizing and Fit Adjustments

**Type:** Research
**Author:** Ben Ngo
**Objective:** Determine the range of finger sizes the ring must fit, and compare ways to adjust the ring to different users.

### Background
Wearables should be able to adjust to fit a wide range of users. With a ring, the small form factor leaves very little extra room for customization.

### Dimensions
- The ring sits on the proximal phalanx, but it has to slide over the PIP joint (the knuckle). The knuckle is usually wider, so the ring's inner diameter (ID) should be decided by the knuckle.
- Disadvantage: the ring will rotate as a result, so some thought is needed on what can stop it from rotating.
- No collected datasets show knuckle circumference for the general population; datasets exist only for certain specialized groups.
- The most representative data is existing smart ring dimensions. From Oura and Galaxy ring sizes, the range that industry leaders aim to fit gives a starting range:

| Smallest ID | Largest ID | Span |
|---|---|---|
| 15.8 mm | 23 mm | 7.2 mm |

- Overnight swelling and daily swings can change measurements as well; this is not reflected in the numbers above.

### Sizing Adjustments
Considerations for each option:
- Cost and time needed to create a ring with different sizing
- Wiggle room for the ring / retention
- Handling of fluctuations
- Complexity of mechanism
- Room for the mechanism and electrical component placement
- Discreetness

#### Option 1: Multiple Sizes (Industry Standard)
Make multiple rings of different sizes.

| Pros | Cons |
|---|---|
| • Slimmest: users get the smallest version of the ring that fits their finger<br>• Sensor stability should be a low concern, though there will be wiggle room for rotation<br>• No extra design needed to enable size switching | • Does not handle fluctuating finger sizes well<br>• Electronics must fit the smallest ID<br>• Electronics: component relative positions will (1) differ per size, (2) require multiple sizes of flexes to be built, or (3) require flexibility built into the flex<br>• Parts: many sizes will have to be made for eventual demos, increasing cost and variability in demos |

#### Option 2: One Shell + Swappable Inserts
One rigid shell holds the electronics, with a swappable TPU/silicone flexible sleeve insert inside.

| Pros | Cons |
|---|---|
| • One electronics build; cheap to fit multiple sizes<br>• Insert could be made of a grippy flexible material to mitigate rotation and shifts<br>• Handles fluctuating size well | • Adds extra thickness to the ring for people with small fingers (less discreet)<br>• Components that touch the skin will need a window in the insert<br>• Insert retention mechanism will be small |

#### Option 3: Open (C-Shaped) Ring
The band can flex with a gap.

| Pros | Cons |
|---|---|
| • One electronics build; cheap to fit multiple sizes<br>• Handles fluctuating size well<br>• No extra mechanical parts for retention | • Might still need a different sizing for drastically different finger sizes<br>• Gap can snag or pinch<br>• Constant stretching and closing might put stress on the electronics inside<br>• No full loop, so there is less space for component placement |

#### Option 4: Open (C-Shaped) Ring with Slider
Another option is to seal the gap by filling it with a slider that still holds electronics. Two concerns:
1. The electronics in the slider will have to be designed to move with it.
2. How to prevent ingress.

---

> **Note on the entries below:** Added December 8, 2026 from the Final Design Report. Their dates are estimates, not recorded dates, and authors are inferred from team responsibilities.

---

## November 19, 2026: Sensing Architecture and Sensor Selection

**Type:** Research
**Author:** Ryan Scomazzon
**Objective:** Select the sensor stack for finger pose and contact detection.

### Findings
- The problem splits into finger pose detection and surface contact detection, using only sensors at the base of the finger.
- Computer vision was ruled out because of compute, battery size and latency.
- Magnetic tracking (AuraRing) was rejected for form factor; acoustic sensing was rejected because reliability across surfaces is out of scope.
- EMG and force sensing are poorly suited: the relevant muscles are in the forearm, and neighbouring fingers would disturb force sensors.

### Decisions
| Sensor | Primary purpose | Secondary purpose |
|---|---|---|
| Optical flow | Lateral movement | None |
| IMU | Contact start and release | Movement sensing improvement |
| ToF | Optical flow scaling | Contact release fusion |
| Electrostatic (research, removable) | Finger curl | Contact sensing |

---

## November 23, 2026: Spectacles Lens and Swipe Decoding

**Type:** Research
**Author:** Nada Salem
**Objective:** Define the host application and gesture-decoding pipeline.

### Design
- Platform: Snap Spectacles (2024 Developer Edition). Platform-independent decoding is kept separate from the UI.
- Chat is emulated with a Gemini Live chatbot through the Remote Service Gateway.
- The ring sends `OnFingerDown`, `OnFingerLift` and `OnRingSwipe`.
- Path conditioning: exponential moving average, Ramer-Douglas-Peucker, resampling, then corner extraction (angle under 170°).
- Decoding: filter about 40,000 words by start and end keys, score shape and direction, add start/end penalties and a frequency bonus, and keep the best three.
- UI: hover, touch and swipe-trail indicators, editable text field and prediction bar.

---

## November 25, 2026: Firmware, Position Estimation and BLE Protocol

**Type:** Research
**Author:** Akshaya Thavakumar, Shruthi Kaushik, Nada Salem
**Objective:** Define sensor processing, event detection and the ring-to-Spectacles packet.

### Design
- Sensors connect to the nRF54L15 over I2C. Invalid ToF and low-quality optical flow readings are excluded, and samples are time-aligned.
- Dead reckoning: scale optical flow by height, compensate for rotation, rotate into the reference frame using the SFLP quaternion, then accumulate x and y.
- Event priority: on-ring swipe (Qvar), then contact (valid ToF within 5 mm above contact distance for two samples, plus a recent tap), then lift (pitch threshold).
- BLE: 10-byte notification with sequence, event type (`0x10` down, `0x20` lift, `0x30` ring swipe), length, x, y and elapsed time.

### Future Work
- Kalman filter for the second prototype.
- Train the IMU ML core to recognize lifted and surface-down positions.

---

## November 26, 2026: ToF and Optical Flow Characterization

**Type:** Testing
**Author:** Akshaya Thavakumar
**Objective:** Bring up and calibrate the ToF and optical flow sensors.

### ToF (VL53L4CD)
- Tested from 0 to 300 mm; the 50 to 300 mm points were used for the linear fit.
- `d_cal = 1.07225 × d_meas − 26.762`
- MAE improved from 13.17 to 3.41 mm and RMSE from 14.84 to 3.71 mm on the calibration data.

### Optical Flow (PAT9125EL)
- 10 manual trials per axis over a nominal 150 mm.
- X: 2.7933 counts/mm (0.3580 mm/count). Y: 3.0793 counts/mm (0.3247 mm/count).

### Open Questions
- Does accuracy hold with a controlled fixture, at shorter distances and with sensor fusion?

---

## November 26, 2026: IMU and Qvar Characterization

**Type:** Testing
**Author:** Shruthi Kaushik
**Objective:** Characterize IMU noise, bias and drift, and test gesture signals.

### Results
- Z acceleration: mean about 10.03 m/s², noise about ±0.01 m/s², no measurable drift.
- Gyroscope angle random walk (as reported): about 3 (X, Y) and 1.5 (Z) deg/s/√s.
- Pitch plateaus repeatable to about ±1°. Stationary roll and pitch drift under 0.02°/min.
- Finger down reads about −4.5° to −5.5° and lifted about +1° to +3°; threshold −4°.
- Qvar swipes: front-to-back peaks 280 to 365 mV (threshold +200 mV); back-to-front −370 to −400 mV (threshold −350 mV).
- Remove baseline offsets in firmware at startup.

---

## November 27, 2026: Power and Thermal Analysis

**Type:** Analysis
**Author:** Ryan Scomazzon
**Objective:** Check battery life and skin temperature against requirements.

### Results
- Current: 0.03765 mA idle and 10.35475 mA active (ToF at 10 Hz).
- Battery life on 20 mAh: 531 h idle and 1.93 h active.
- Maximum power 43.5 mW; estimated temperature rise 1.8 °C.

---

## November 30, 2026: Schematic and FPC Layout

**Type:** Design
**Author:** Ryan Scomazzon
**Objective:** Complete the schematic and preliminary FPC layout.

### Decisions
- 4-layer, 0.2 mm FPC with 0.6 mm FR4 stiffeners; middle layers are ground and power.
- Preliminary layout is 7 × 40 mm (earlier width estimate was 8 mm).
- 0402 passives. Bulk capacitors raised from 2.2 to 4.7 µF and from 4.7 to 10 µF for DC bias derating.
- Antenna keep-out on all layers, with an unpopulated pi matching network.
- Mezzanine connector for flashing and debug charging; ESD protection only on the electrodes.

---

## December 2, 2026: Ring Sizing, Mounting and Enclosure

**Type:** Design
**Author:** Ben Ngo
**Objective:** Choose sizing, mounting, sealing, window and material approaches.

### Decisions
- Target US sizes 4 to 15: hardware in US 7, 9 and 11, with a TPU liner for other sizes at demos.
- Minimum bend radius 4.8 mm (24 × 0.2 mm).
- Initial mounting by friction fit and minimal micro screws; sealing deprioritized.
- Laser-cut acrylic optical windows; SLA resin shells.
- Pogo pins to charging pads, keyed to prevent reversed polarity.
- Rotation control: correct fit, orientation mark and a flat in the bore.

---

## December 3, 2026: FEA and Electrode Testing

**Type:** Testing
**Author:** Ben Ngo
**Objective:** Check structural strength and compare electrode locations.

### Results
- 35 N press: 9 MPa peak in both stainless steel and ABS.
- 1000 N top-down: 435 MPa (steel) and 423 MPa (ABS), above assumed yield; treated as an abuse case.
- 1000 N sideways: 53 MPa (steel) and 52 MPa (ABS); the ABS value exceeds its assumed 30 MPa yield.
- 1.5 m drop: 926 MPa (steel) and 41 MPa (ABS), both above assumed yield.
- Hand-calculated yield loads: 118 N (Tough 2000), 88 N (ABS), 629 N (304 stainless).
- Add fillets or local thickening at thin-wall corners.
- Copper-tape rigs show clear Qvar spikes; electrode placement is still under study.
=======
| [M/D]-1 | Follow up with Raven (ask about realistic timeline, early units, background apps, and a texting app)     | Ryan    | Open   |
| [M/D]-2 | Email VPG again to see if the team can borrow a Vision Pro                                               | Ben     | Open   |
| [M/D]-3 | Document IMU testing                                                                                     | Shruthi | Open   |
| [M/D]-4 | Look into TOF libraries for close-range detection                                                        | Akshaya | Open   |
| [M/D]-5 | Look for a better TOF board                                                                              | Ryan    | Open   |
| [M/D]-6 | Bring up optical flow ASAP (target: CP Thursday)                                                         | Akshaya | Open   |
| [M/D]-7 | Order battery today                                                                                      | Ben     | Open   |
| [M/D]-8 | Claim space for electrical components: rough component placement and FPC sizing                          | Ben     | Open   |
| [M/D]-9 | Determine exact charging location and architecture, and identify the pad location on the FPC             | Ben     | Open   |
| [M/D]-10 | Own the external charger                                                                                | Ben     | Open   |
| [M/D]-11 | Look into a flashing adapter for the dev board and own the flashing jumper                              | Akshaya | Open   |
| [M/D]-12 | Rent lockers from E2 and ask Paul about E7 lockers                                                      | Shruthi | Open   |
| [M/D]-13 | Itemize costs in an Excel budget (fabrication, components, shipping, attrition)                         | Ben     | Open   |
| [M/D]-14 | Fit for different fingers: build a rough finger data set; get Ryan MCO by end of Saturday.             | Ben     | Open   |
| [M/D]-15 | Order 2 SOC dev boards                                                                                  | Ryan    | Open   |
| [M/D]-16 | Order IMU and IMU dev board                                                                             | Ryan    | Open   |
>>>>>>> parent of 575edf1 (Mid November logs check-in.)
