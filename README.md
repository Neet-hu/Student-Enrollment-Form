# Student Enrollment Form - JPDB Micro Project

## Overview

This is a **Student Enrollment Web Form** built using **HTML, JavaScript, and JsonPowerDB (JPDB)**.  
The form allows users to **add new student records**, **update existing records**, and **reset the form**. Data is stored in the `STUDENT-TABLE` relation of the `SCHOOL-DB` database on JPDB.

---

## Features

- Enter **Roll-No** to check if the student already exists:
  - If exists → Loads existing data → allows **Update**
  - If does not exist → Enables fields → allows **Save**
- Fields include:
  - Roll-No (Primary Key)
  - Full Name
  - Class
  - Birth Date
  - Address
  - Enrollment Date
- Buttons:
  - **Save** → Inserts a new record into JPDB
  - **Update** → Updates existing record
  - **Reset** → Clears the form and resets buttons
- Form validation ensures **no empty fields** can be saved or updated.

---

## Technologies Used

- **HTML / CSS / JavaScript**
- **JsonPowerDB (JPDB)** for serverless database
- **jQuery** for DOM handling (required by JPDB library)

---



