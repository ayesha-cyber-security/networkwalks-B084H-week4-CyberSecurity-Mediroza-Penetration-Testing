# 🏥 Mediroza General Hospital - Black-Box Penetration Testing

![Pentest](https://img.shields.io/badge/Type-Black--Box%20Pentest-red)
![Status](https://img.shields.io/badge/Status-Completed-green)
![Duration](https://img.shields.io/badge/Duration-5%20Days-blue)
![Internship](https://img.shields.io/badge/Internship-Networkwalks-purple)
![Level](https://img.shields.io/badge/Level-Advanced-orange)

> **Disclaimer:** This project was completed as part of my Cybersecurity Internship at Networkwalks in a controlled and authorized lab environment. All testing was performed with written permission from the lab provider for educational purposes. The tools, techniques, and findings shared in this repository are for learning and defensive purposes only. Please do not use any information from this repository to access, test, or harm any system without proper legal authorization, as unauthorized testing is illegal and may lead to serious legal consequences.


## 01 - Executive Summary

This project presents a Black-Box Penetration Test conducted on Mediroza General Hospital, a lab target provided by Networkwalks for cybersecurity training.

The assessment was performed without any prior knowledge of the internal system. Through systematic reconnaissance, web exploitation, and file analysis, multiple security weaknesses were identified.

In Milestone 1, unauthorized access to sensitive lab reports was achieved through web exploitation. In Milestone 2, password-protected lab reports were successfully decrypted using password cracking techniques. In Milestone 3, a thorough analysis of retrieved files led to the discovery of an exposed old directory containing a critical database backup with staff salaries and shareholder details.

The most critical finding was the exposed database backup, which could lead to a complete data breach if exploited by a real attacker. This report documents all findings with proof, risk ratings, and remediation recommendations.

## 02 - Scope and Methodology

### Scope
**Target:** Mediroza General Hospital - Authorized Lab Application

**Type of Testing:** Black-Box Penetration Testing

**Authorization:** Testing performed on the lab target provided by Networkwalks for internship training purposes only.


### Methodology
The penetration test was conducted in a structured, step-by-step approach:


**1. Reconnaissance**

Explored the target application using Firefox and cURL to understand its structure, directories, and accessible files.


**2. Web Exploitation**

Identified and exploited web vulnerabilities to gain unauthorized access to sensitive lab reports.


**3. Password Cracking**

Analyzed encrypted lab reports and cracked their passwords using tools provided by Networkwalks.


**4. Thorough Analysis**

Conducted a thorough analysis of all retrieved files, including file properties and metadata, which led to the discovery of further critical exposure.


**5. Reporting and Documentation**

Documented all findings with screenshots as proof, assigned risk ratings, and prepared remediation recommendations.

### Tools Used
- Kali Linux
- Firefox Browser
- Networkwalks Password Cracker
- Networkwalks Hash Calculator

## 03 - Findings and Proof of Exploitation
  
  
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

![Lab Reports](4-lab-reports.png)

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

### Milestone 3 - Critical Data Exposure

#### Step 1 - Thorough Analysis of Everything Retrieved So Far
I conducted a thorough analysis of all the files retrieved in M1 and M2, including the 3 decrypted lab reports.


Detail: I re-checked all retrieved files and their contents to look for any hidden clue pointing to further exposure.

#### Step 2 - Examine All File Properties Carefully
I looked beyond the obvious content and examined all file properties carefully, including metadata, file names, and hidden paths.


Detail: During this examination, one finding pointed to a further critical exposure on the server - an old directory.

#### Step 3 - Discovered Old Directory
During further exploration in Firefox, I discovered an old exposed directory on the server.

![Old Directory](8-old.png)

Detail: The directory was accessible at /old on the target application and contained a database backup file.

#### Step 4 - Database Backup File Found
On opening the /old directory, I found a database backup file. On analysing this file with AI tools, I found a critical data exposure.

![Database Backup](9-info.png)

Detail: The backup file contained the staff table with employee details including job titles, departments, and monthly salaries, along with shareholder details of the hospital.

#### Final Result - Readable Summary of Confidential Data
- Total employees found with salaries and departments in staff table
- Shareholder details of the hospital found in backup file
- Full documented evidence of the exposure saved with proof

Result: M3 Successfully Completed. This was a Critical Severity Finding.


## 04 - Risk Rating

| Finding | Severity | Impact |
| --- | --- | --- |
| M1 - Unauthorized Access to Sensitive Lab Reports | High | Patient data exposure |
| M2 - Weak Password on Encrypted Lab Reports | Medium | Sensitive files can be decrypted |
| M3 - Exposed Database Backup with Staff Salaries & Shareholder Details | Critical | Complete data breach, financial and privacy loss |


## 05 - Recommendations and Remediation

1.  Remove the /old directory and database backup file from the server immediately.
2.  Use strong, unique passwords for all encrypted and sensitive files.
3.  Restrict access to sensitive directories and implement proper authentication.
4.  Do not store database backups on publicly accessible servers.
5.  Conduct regular security audits and vulnerability assessments.
6.  Implement a proper backup policy with encrypted and restricted storage.
7.  Train staff on data protection and secure file handling.

---
Thank you to Networkwalks and Waqas Sir for guidance and support throughout this project.


---
## Author

**Name:** Ayesha Akram Khan

**Internship:** Cybersecurity Intern at Networkwalks

**LinkedIn:** https://lnkd.in/p/diB3VXmn

**Mentor:** Waqas Sir - Networkwalks
