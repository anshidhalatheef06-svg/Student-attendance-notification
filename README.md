Student Attendance Management System

Project Overview

The Student Attendance Management System is an automated workflow developed using n8n. It collects student attendance details through an online form, stores the information in Google Sheets, checks attendance status, and sends automatic notifications through Telegram.

Objectives

- Automate the student attendance process.
- Store attendance records digitally.
- Check Present and Absent status automatically.
- Send instant Telegram notifications.
- Reduce manual attendance management.
- 
Technologies Used

- n8n – Workflow Automation
- Google Sheets – Attendance Data Storage
- Telegram Bot – Automated Notifications
- Gmail – Email Notifications (if configured)
- Online Form – Student Data Collection

 Workflow Process

1. Student submits the attendance form.
2. Student details are collected.
3. Data is processed using the Edit Fields node.
4. Attendance details are stored in Google Sheets.
5. IF condition checks the attendance status.
6. Telegram sends a notification based on the attendance status.

🔄 Workflow Structure

On Form Submission
↓
Edit Fields
↓
Google Sheets
↓
IF Condition

Present Absent
↓ ↓
Telegram Telegram

 Attendance Details

- Student ID
- Student Name
- Attendance Date
- Attendance Status

 Features

- Automated attendance collection
- Google Sheets integration
- Present/Absent status verification
- Telegram notifications
- Digital attendance records

 Future Enhancements

- Student-wise attendance reports
- Monthly attendance summary
- Attendance percentage calculation
- Email notifications
- Admin dashboard

 Project Type

Mini Project – Workflow Automation

Conclusion

This project simplifies student attendance management through workflow automation. It improves record keeping, reduces manual work, and provides timely attendance notifications.
