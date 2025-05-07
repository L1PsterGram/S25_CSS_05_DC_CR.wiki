## 6. Testing Strategy and Results (Milestone 5) (Testing-Strategy-and-Results.md)

### 6.1. Testing Plan
Our testing strategy for the TUI application focused primarily on **manual testing** due to the interactive nature of the interface and the project's scope. This involved:
1.  **Functional Testing:** Verifying that each TUI menu option performs its intended action correctly (e.g., displays the correct information, launches bash, exits).
2.  **UI/UX Testing:** Assessing the TUI for ease of navigation, clarity of information, and responsiveness in a typical terminal environment.
3.  **Integration Testing (Python-Shell):** Ensuring the Python TUI correctly calls functions in `shell_functions.sh` and displays their output.
4.  **Container Testing:** Verifying the Docker image builds correctly and the TUI application runs as expected within the container.
No formal automated unit or integration test suites (e.g., using `pytest`) were developed for this iteration, though Python code was iteratively tested during development.

### 6.2. Test Environments
* **Primary Development & Testing OS:** Windows with Docker Desktop (using WSL2 backend for Linux containers).
* **Docker Container:**
    * Base Image: `ubuntu:22.04`
    * Key Software: Python 3.10, `prompt_toolkit`, Bash.
* **Terminal Emulators Used for Testing:** Windows Terminal (with PowerShell and Ubuntu WSL profiles).
* **Vulnerable Web Applications (for conceptual validation of future scanner integration):**
    * DVWA (Damn Vulnerable Web Application)
    * OWASP Juice Shop
    * OWASP WebGoat
    (These were not actively scanned by the current TUI but were considered as targets for the functions the TUI would eventually trigger).

### 6.3. Test Cases & Scenarios

**Example Test Cases:**

* **TC001: TUI - Display Welcome Message**
    * **Steps:** 1. Launch the Docker container. 2. Wait for TUI to load. 3. Navigate to and select option "1. Welcome & Features".
    * **Expected Result:** The ASCII art logo, project credits, and welcome message content (from `shell_functions.sh - display_welcome`) are displayed correctly in the TUI's output panel.
    * **Actual Result:** Passed. Content displayed as expected.
    * **Status:** Pass

* **TC002: TUI - Launch Bash Shell**
    * **Steps:** 1. Launch TUI. 2. Select option "5. Start Bash Shell".
    * **Expected Result:** The TUI application exits, and a Bash prompt (`pentester@hostname:~$`) is displayed, allowing user interaction with the container's shell.
    * **Actual Result:** Passed. Bash shell launched successfully.
    * **Status:** Pass

* **TC003: TUI - Exit Container**
    * **Steps:** 1. Launch TUI. 2. Select option "0. Exit Container".
    * **Expected Result:** The TUI application exits, and the Docker container stops (and is removed if run with `--rm`).
    * **Actual Result:** Passed. Container exited cleanly.
    * **Status:** Pass

* **TC004: TUI - Layout Responsiveness (Informal)**
    * **Steps:** 1. Launch TUI. 2. Resize terminal window (if possible).
    * **Expected Result:** TUI elements (frames, buttons) attempt to adjust, though significant resizing might cause display issues. No critical crashes.
    * **Actual Result:** Passed. TUI remained functional with minor resizing; extreme resizing could cause "window too small" for certain elements before layout adjustments. Vertical button stacking improved this.
    * **Status:** Pass (with observations)

* **TC005: Integration - Call `display_help` function**
    * **Steps:** 1. Launch TUI. 2. Select option "3. Help / Usage".
    * **Expected Result:** The help text defined in `shell_functions.sh` (within the `display_help` function) is correctly fetched and displayed in the TUI output panel.
    * **Actual Result:** Passed. Help content displayed.
    * **Status:** Pass

### 6.4. Summary of Test Results
Manual testing confirmed that all primary TUI functionalities are working as designed:
* Menu navigation is functional.
* Actions tied to menu buttons (displaying welcome, help, manual, job status) correctly call the respective functions in `shell_functions.sh` and display their output in the TUI.
* The "Start Bash Shell" option successfully transitions to an interactive Bash shell within the container.
* The "Exit Container" option cleanly terminates the application and container.
* The layout adjustments (vertical buttons, adjusted logo height, wider menu panel) have improved usability and resolved previous "window too small" issues for the menu itself.
* Error handling for missing `shell_functions.sh` at startup is in place.
* Debug logging to `/tmp/tui_debug.log` was instrumental in diagnosing issues during development.

**Known Issues/Observations from Testing:**
* The output from shell functions is plain text; complex formatting within these shell functions might not render perfectly in the TUI's `TextArea` without further processing.
* The TUI's robustness to extreme terminal resizing is limited, which is typical for many TUI applications.
* Active scanning functionality is not part of this TUI deliverable and thus was not tested.

Overall, the TUI meets the requirements for providing a user-friendly interface to the defined set of informational functions and container operations.

### 6.5. User Feedback Integration (Milestone 5)
As an academic project by a two-person team, formal "user feedback" from a broader audience was not part of the process. Instead, feedback and refinement occurred through:
* **Self-Testing:** Both team members acted as users, testing functionalities and identifying usability issues.
* **Iterative Development:** Issues identified during self-testing (e.g., layout problems, output display issues, `ExpatError`) were addressed in subsequent iterations of the TUI code.
* **Peer Collaboration:** Discussion between team members on design choices, functionality, and bug resolution served as an internal feedback loop.
* **Instructor Guidance (Implicit):** Project requirements and feedback on the proposal guided the overall direction.

This iterative self-correction and team collaboration approach allowed for refinement of the TUI to its current state.
