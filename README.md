# Phishing Awareness and Reporting System

A web-based cybersecurity awareness prototype designed for small educational institutions. The system helps users recognize phishing risks, submit suspicious-email reports, and track reports through an administrator dashboard.

## Project Overview

Educational institutions often face phishing and social-engineering threats without consistent awareness training or clear reporting procedures. This project provides a simple, centralized system that combines phishing education with structured incident reporting and administrative review.

## Core Features

- Phishing-awareness guidance for users
- Suspicious-email reporting form
- Input validation for required fields and email addresses
- Secure administrator login
- Administrative dashboard for reviewing submitted reports
- Report status updates
- Persistent report storage using SQLite
- User-friendly confirmation and error messages

## Technologies Used

- Python 3
- Flask
- SQLite
- HTML and CSS
- Pytest and pytest-cov
- Git and GitHub
- Visual Studio Code

## Testing and Evaluation

The system was evaluated through unit, integration, system, acceptance, and performance testing. Automated tests covered page access, authentication, form validation, report storage, administrative access, and status updates. Performance testing also measured response times for the home page, report submission, and administrator dashboard.

## Repository Structure

- `design/` – System architecture and design materials
- `documentation/` – Project reports and supporting documentation
- `source-code/` – Application code, templates, tests, and dependencies

## Portfolio Deliverables

- [Application Source Code](https://github.com/creekjohnson/msit5910-capstone/tree/main/source-code)
- [Initial System Design Document](https://github.com/creekjohnson/msit5910-capstone/blob/main/documentation/System%20Architecture%20Blueprint%20and%20Version%20Control%20Overview.docx)
- [Final Project Report](https://github.com/creekjohnson/msit5910-capstone/blob/main/documentation/Phishing_Awareness_System_Part_C%20final.docx)
- [System Testing and Maintenance Plan](https://github.com/creekjohnson/msit5910-capstone/blob/main/documentation/Week_7_Parts_A_B_System_Testing%20final.docx)
- [Initial System Design Document](https://github.com/creekjohnson/msit5910-capstone/blob/main/documentation/System%20Architecture%20Blueprint%20and%20Version%20Control%20Overview.docx)

## Running the Application

1. Clone or download this repository.
2. Open the `source-code` folder.
3. Create and activate a Python virtual environment.
4. Install the required packages:

   `pip install -r requirements.txt`

5. Start the application:

   `python app.py`

6. Open `http://127.0.0.1:5000` in a web browser.

## Project Outcomes

This capstone demonstrates practical skills in requirements analysis, secure software design, full-stack web development, database integration, testing, documentation, version control, and system maintenance planning.

## Author

Mark Vujovic  
Master of Science in Information Technology  
University of the People
