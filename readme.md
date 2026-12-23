\# Automated Bottle Filling \& Labeling Station (TIA Portal V17)



An industrial automation project simulating a bottle filling, conveyor transport, and labeling line built with \*\*Siemens TIA Portal V17\*\*, \*\*S7-GRAPH\*\*, \*\*SCL\*\*, \*\*WinCC Runtime Advanced\*\*, and \*\*S7-PLCSIM\*\*.



!\[HMI Demo](docs/video.gif)



\## Features \& Architecture

\- \*\*Sequential Control (S7-GRAPH):\*\* 8-step sequence (`%FB1 "GRAPH\_Sequence"`, instance `%DB2`) controlling bottle positioning, filling, transport, and labeling.

\- \*\*Expiration Date Calculation (SCL):\*\* Custom `SCL\_Best\_before\_date` block computing the product expiration year dynamically using `RD\_SYS\_T`.

\- \*\*HMI Visualization (WinCC Runtime):\*\* `Production` screen displaying tank ingredients (`O`, `A`, `W`), conveyor animation, bottle counter with reset, labeling/expiration status, and a `Recipes` view for beverage parameters (`Water`, `Concentrate\_Apple\_Juice`, `Concentrate\_Orange\_Juice`).



\## Sequence Overview (`S4`–`S8`)

| Step | Name | Main Actions | Transition Condition |

|------|------|--------------|----------------------|

| \*\*S4\*\* | Transport Filling | Move bottle to filling station | `#Step.T` / sensor condition |

| \*\*S5\*\* | Filling | `Valve\_Fill\_Bottle` (`L`, `T#3S`), `Step\_Filling\_Active` (`N`), increment `GRAPH\_Count\_Bottle` | `%M10.0` (NC) \& `#Filling.T > T#3S` |

| \*\*S6\*\* | Transport | Move bottle to labeling station | `%M10.0` (NC) \& `#Transport.T > T#5S` |

| \*\*S7\*\* | Labeling | `GRAPH\_Start\_Labeling`, `Step\_Labeling\_Active` | `%M10.0` (NC) \& `#Labeling.T > T#5S` (+ bottle count check) |

| \*\*S8\*\* | Filling Complete | Cycle complete / ready for reset | Reset / `INIT\_SQ` |



\## Screenshots

| HMI Production Screen | HMI Recipes Screen |

|---|---|

| !\[HMI Production](docs/hmi-production.png) | !\[HMI Recipes](docs/recipes.png) |



| S7-GRAPH Sequence (`S1`–`S8`) | Transition Logic (`#Transport.T`) |

|---|---|

| !\[GRAPH](docs/graph.png) | !\[Transition](docs/transport\_2.png) |



| PLC Tag Table |

|---|

| !\[Tags](docs/default-tags.png) |



\## Key Debugging Lessons

\- \*\*Eliminating Single-Scan Jumps:\*\* Replaced raw normally-closed output feedback contacts (`-|\\|-`) in transitions with internal step-timer comparators (`#Filling.T > T#3S`, `#Transport.T > T#5S`, `#Labeling.T > T#5S`) so `PLCSIM` cannot skip steps during scan-cycle synchronization.

\- \*\*Clearing Uninitialized Group Fault (`%M10.0`):\*\* Used Cross-References (`Ctrl+Alt+Q`) to verify `GRAPH\_Group\_Fault` was only read across `T1`–`T9` with no writer, and reset it via a Watch Table.

\- \*\*SCL System Date Offset:\*\* Switched the expiration calculation to use `#System\_Time\_DT.YEAR` from `RD\_SYS\_T` directly instead of a hardcoded offset.



\## Tech Stack

\- Siemens TIA Portal V17

\- S7-GRAPH \& SCL

\- WinCC Runtime Advanced

\- S7-PLCSIM



\## How to Run

1\. Download the `.zap17` archive from the \*\*Releases\*\* tab on this repository.

2\. In TIA Portal V17, go to \*\*Project → Retrieve...\*\* and extract it into a clean local folder (e.g., `D:\\TIA\_Projects\\BottleStation`).

3\. Right-click `PLC\_1` → \*\*Compile → Software (rebuild all)\*\* and start \*\*S7-PLCSIM\*\*.

4\. Right-click the \*\*HMI\*\* device → \*\*Compile → Software (rebuild all)\*\* and launch \*\*WinCC Runtime\*\* simulation.

