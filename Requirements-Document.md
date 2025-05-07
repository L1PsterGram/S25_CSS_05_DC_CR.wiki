## 2.1. Requirements Document (Requirements-Document.md)

This section outlines the defined scope, target vulnerabilities, and desired features for the Vulnerability Scanning & Reporting Tool, as established during Milestone 1.

### Functional Requirements
* FR1: The system shall allow a user to specify a target (conceptually, for future scanning).
* FR2: The system shall be designed to eventually identify common web application vulnerabilities like SQL Injection and Cross-Site Scripting.
* FR3: The system shall be designed to eventually generate reports detailing found vulnerabilities; for now, it displays output from shell functions.
* FR4: The system shall provide a Terminal User Interface (TUI) for navigating options and viewing information from predefined functions.
* FR5: The TUI shall display welcome messages, help information, a user manual, and job status by calling respective shell functions.
* FR6: The TUI shall allow the user to exit the interface and start a Bash shell within the container.
* FR7: The TUI shall allow the user to exit the container.

### Non-Functional Requirements
* NFR1: The scanning process (when fully implemented) should be efficient.
* NFR2: The Terminal User Interface shall be intuitive and easy to navigate using keyboard inputs.
* NFR3: The tool (when scanner is implemented) should aim for reliability, minimizing false positives and false negatives.
* NFR4: The codebase for the TUI and supporting scripts shall be modular and well-documented.
* NFR5: The tool shall be deployable within a Docker container for portability.
* NFR6: The TUI should be responsive and usable in standard terminal window sizes.

### Stakeholder Interviews & Literature Review Summary
Requirements were defined based on the project proposal for a "Vulnerability Scanning & Reporting Tool," analysis of common cybersecurity needs for web applications, and review of existing vulnerability scanning tool features for context. Key stakeholders are considered to be developers and security professionals who would use such a tool, and for this academic project, the course instructor evaluating the fulfillment of project deliverables.
