# College FAQ Helper – Requirements

## 1. Functional Requirements

| ID | Requirement | Pass Test |
|---|---|---|
| R1 | A student can type a question on a web page. | Empty input shows a message. |
| R2 | Questions longer than 300 characters are refused. | 301 characters show an error message. |
| R3 | A covered question is answered using the approved college FAQ. | "What are the library timings?" shows the correct answer. |
| R4 | The FAQ section name used for the answer is displayed. | The library question displays "Library Timings". |
| R5 | An unavailable question gets an "I don't know" response and suggests contacting the college office. | "Who won the cricket match?" gets the fallback response. |
| R6 | The API key must never be exposed in source code or GitHub. | Check the repository to confirm no real API key is present. |
| R7 | A health page shows that the application is running. | `/health` returns status `ok`. |

## 2. User Stories

- As a student, I want quick answers so that I do not need to visit the office for every question.
- As college staff, I want answers only from the approved FAQ so that incorrect college rules are not shared.
- As a student, I want to see the FAQ section so that I can trust the answer.

## 3. Non-Functional Requirements

- The application should respond within 10 seconds.
- The application should use free tools.
- The application should not collect or store personal data.
- The application should work through a web browser.
- The application should answer only from the approved college FAQ.

## 4. Approval

Approved by: Shanmugapriya M  
Date: 28/12/2026