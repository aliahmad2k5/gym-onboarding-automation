# 🏋️ Gym Member Onboarding & CRM Automation

A high-performance automation engine built in **n8n** that streamlines the registration process for new gym members. This system eliminates manual data entry, ensures 100% data integrity, and triggers instant customer engagement.

## 🚀 The Workflow
The system consists of a 4-stage automated pipeline:
1. **Trigger:** Captures real-time signups from a Tally.so form.
2. **Logic (JavaScript):** A custom **Code Node** that sanitizes complex JSON payloads, extracts dropdown values, and formats dates.
3. **Database:** Integrates with the Google Sheets API to append cleaned member data (ID, Name, Plan, Status).
4. **Communication:** Uses the Gmail API to send a personalized "Welcome" email to the member immediately.

![Workflow Canvas](./images/workflow-canvas.jpg)

## 🛠️ Technical Implementation
* **n8n:** Workflow orchestration and API management.
* **JavaScript:** Custom logic used to handle data mapping and type conversion (bypassing strict UI limitations).
* **Tally.so:** Front-end lead capture with webhook integration.
* **Google Sheets API:** Used as a lightweight CRM for member records.
* **Gmail API:** Automated transactional email delivery.

## 📊 Results & Evidence
The automation successfully processes data from form submission to database entry in under 2 seconds.

### Member Database (Google Sheets)
![Google Sheet Result](./images/result-sheet.jpg)

### Automated Welcome Email
![Email Confirmation](./images/result-email.jpg)

## 📁 How to Use
1. Download the `Gym Automator: End-to-End Member Onboarding System.json` file from this repository.
2. Open your n8n instance and select **Import from File**.
3. Connect your Tally webhook URL and authenticate your Google/Gmail credentials.
4. Set the workflow to **Active**.
