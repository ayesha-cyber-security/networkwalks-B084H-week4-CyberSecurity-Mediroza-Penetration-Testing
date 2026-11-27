# 🏥 Mediroza General Hospital - Black-Box Penetration Testing

![Pentest](https://img.shields.io/badge/Type-Black--Box%20Pentest-red)
![Status](https://img.shields.io/badge/Status-Completed-green)
![Duration](https://img.shields.io/badge/Duration-5%20Days-blue)
![Internship](https://img.shields.io/badge/Internship-Networkwalks-purple)
![Level](https://img.shields.io/badge/Level-Advanced-orange)

> **Disclaimer:** This project was completed as part of my Cybersecurity Internship at Networkwalks in a controlled and authorized lab environment. All testing was performed with written permission from the lab provider for educational purposes. The tools, techniques, and findings shared in this repository are for learning and defensive purposes only. Please do not use any information from this repository to access, test, or harm any system without proper legal authorization, as unauthorized testing is illegal and may lead to serious legal consequences.

### Project Details
- **Client:** Mediroza General Hospital
- **Target:** medirozahospital.com
- **Type:** Black-box Pentest
- **Duration:** 5 Days

### Project Overview
This project is an end-to-end Black-Box Penetration Test of Mediroza General Hospital. The goal was to think like a real attacker, find vulnerabilities in the web application, gain unauthorized access, and identify critical data exposure, and then document all findings in a professional report with proper remediation.

### Objectives
- To perform reconnaissance on the target application and understand its structure.
- To identify and exploit web vulnerabilities to gain unauthorized access.
- To retrieve and analyse protected confidential files.
- To crack file encryption and recover sensitive contents.
- To discover further critical data exposure on the server.
- To document all findings with proof, risk rating, and remediation in a professional report.

 ### Tools & Technologies Used
- Kali Linux
- cURL
- Firefox Browser
- Networkwalks Password Cracking Tools

### Milestone 1 - Web Exploitation

#### Step 1 - Target Website Analysis
First, I opened the target website to understand its structure and available pages.

![Mediroza Hospital](2-mediroz.png)

#### Step 2 - Reconnaissance with cURL
Then, I checked the robots.txt file using cURL to identify hidden and restricted directories.

Command:
curl -s https://medirozahospital.com/robots.txt

![curl](1-curl.png)

Detail: This revealed important paths such as /patient/, /staff/, and /old/.

#### Step 3 - Patient Portal Login
Next, I analysed the Patient Portal login page.

![Portal](3-patient-portal.png)
Detail: I tested the login functionality to understand how the application handles user input.

#### Step 4 - Result - 3 Confidential Reports Retrieved
After gaining access, I successfully retrieved 3 confidential PDF lab reports from inside the application.

![Lab Reports](4-lab-reports.ong)

Result: M1 Successfully Completed. All 3 files retrieved.

### Milestone 2 - Cracking Encryption

#### Step 1 - Files Analysis
After M1, I had 3 confidential PDF lab reports of 3 different persons. All 3 files were encrypted and password-protected, so I could not open them directly.


#### Step 2 - Report 1 Cracking
I analysed the encryption on Report 1 and used Networkwalks Password Cracking Tools to recover its password.

![Report 1](5-report.png)

Result: Report 1 Successfully Unlocked.

#### Step 3 - Report 2 Cracking
Then, I analysed Report 2. A different approach was required as the previous method did not work for this file.

![Report 2](6-report.png)

Result: Report 2 Successfully Unlocked.

#### Step 4 - Report 3 Cracking
Finally, I analysed Report 3 and recovered its contents using the appropriate tool and wordlist.

![Report 3](7-report.png)

Result: Report 3 Successfully Unlocked.

#### Final Result
All 3 encrypted files were successfully cracked and their contents were recovered.

Result: M2 Successfully Completed.

