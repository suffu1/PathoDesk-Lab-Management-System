
  # PathoDesk - Enterprise Pathology Laboratory Management System 🏥🔬

![Java](https://img.shields.io/badge/Java-21%2B-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![MySQL/SQLite](https://img.shields.io/badge/Database-MySQL%20%7C%20SQLite-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![GraalVM](https://img.shields.io/badge/GraalVM-Native%20Image-EC8545?style=for-the-badge&logo=oracle&logoColor=white)

THIS SOFTWARE IS AVIAILABLE ON MICROSOFT STORE : https://apps.microsoft.com/detail/9N5FB8V29PQX?hl=en-us&gl=IN&ocid=pdpshare
OUR WEBSITE IS : www.pathodesk.in

> **Note:** This repository serves as a portfolio showcase for **PathoDesk**. The source code is strictly closed-source and proprietary, as it is currently deployed and serving a commercial pathology laboratory.

## 📋 About The Project
PathoDesk (internally known as PathoSync) is a highly scalable, robust Desktop Pathology Laboratory Management System. It completely digitizes a diagnostic lab's operations, from patient registration and invoicing to test execution and secure report generation. 

Built entirely from scratch, it handles over 14 complex modules and utilizes a strict 3-tier architecture to ensure data integrity, smooth UX, and enterprise-level security.

## ✨ Key Features
*   **Dynamic Report Generation:** Automatically validates patient test results against predefined normal ranges based on age and gender.
*   **Automated Cloud Backup:** Integrated with Google Drive APIs to ensure patient data and database files are securely backed up in the cloud.
*   **Anti-Piracy & License Management:** Custom-built hardware-locked licensing system to prevent unauthorized distribution and manage premium updates.
*   **Standalone Native Execution:** Compiled into a single, highly optimized Windows Executable (`.exe`) without requiring a JRE installation on the client machine.

## 🏗️ Architecture & Tech Stack
*   **Language & GUI:** Java, Java Swing, AWT
*   **Architecture:** 3-Tier Architecture (Presentation Layer, Business Logic Layer, Data Access Layer), DAO, DTO, POJO patterns.
*   **Database:** Configured for seamless scaling using SQLite (local deployment) and MySQL (network deployment) via JDBC.
*   **Build & Compilation:** Gradle, GraalVM Native Image (AOT Compilation).

## 🚀 Technical Challenges Overcome
1.  **GraalVM Native Image for UI (JNI Bypass):** Successfully converted a massive 10+ module Java Swing application into a native `.exe`. Bypassed automated agent failures by reverse-engineering and manually mapping deep Windows Native Interfaces (e.g., `WComponentPeer`, `WObjectPeer`) via custom JSON configurations.
2.  **Adaptive UI Scaling:** Programmatically resolved layout distortion, ensuring a UI designed for 1600x900 resolution adapts flawlessly to legacy 1300x768 client monitors without breaking constraints.
3.  **Subsystem Manipulation:** Utilized Microsoft C++ Linker flags (`/SUBSYSTEM:WINDOWS`) and `editbin` to manipulate the PE header, suppressing background console windows for a seamless, professional software launch.

## 📸 Application Gallery
*Include 3-4 high-quality screenshots of your application here*
<img width="1600" height="900" alt="Login page" src="https://github.com/user-attachments/assets/00791845-3fce-48a0-a40c-a6a8fac8f541" />
<img width="1600" height="900" alt="Registration Page" src="https://github.com/user-attachments/assets/d84978b1-cd37-4a54-b37c-70a02ca01f68" />
<img width="1600" height="900" alt="Dashboard" src="https://github.com/user-attachments/assets/0e62d2a0-12e0-4550-82e8-39989c3b0625" />
<img width="1600" height="900" alt="Patient Entry Page" src="https://github.com/user-attachments/assets/63941e96-4255-4411-a91c-3da55605fa9e" />
<img width="1600" height="900" alt="Patient Report Entry page" src="https://github.com/user-attachments/assets/62934543-2bcf-4daf-9847-1ce3bf9ca37f" />
<img width="1600" height="900" alt="test master page" src="https://github.com/user-attachments/assets/a6ab73f6-5a06-464d-bc25-8504d54b0dbc" />
<img width="566" height="808" alt="image" src="https://github.com/user-attachments/assets/ff484af6-4086-40a0-94dc-0c994078b2b2" />



---
*Developed & Architected by **Sufiyan Nagori**.*
*Copyright © 2026. All Rights Reserved.*
