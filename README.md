# 🏥 AI Clinic Appointment Booking Assistant

An AI-powered voice appointment booking assistant built using **n8n**, **Vapi**, and custom webhook tools. This workflow enables patients to check appointment availability, book appointments, and receive confirmations through natural voice conversations.

---

## 🚀 Features

- 🎙️ AI Voice Receptionist
- 📅 Check appointment availability
- ✅ Book appointments automatically
- 🤖 Natural language conversation
- 🛠️ Webhook-based tool integration
- 📝 Collects patient information
- 📞 Works with Vapi voice agents
- 🔄 Handles appointment confirmations
- ❌ Prevents duplicate bookings
- ⚡ Fast, automated scheduling

---

## 🛠 Tech Stack

- **n8n**
- **Vapi**
- **OpenAI / Gemini**
- **Webhook Tools**
- **REST APIs**
- **JSON**

---

## 📂 Workflow Overview

```
Patient Calls
      │
      ▼
Vapi Voice Assistant
      │
      ▼
AI Agent (n8n)
      │
      ├───────────────► Check Availability
      │                  (n8n_appointment_avail)
      │
      ▼
Available?
      │
 ┌────┴────┐
 │         │
Yes        No
 │         │
 ▼         ▼
Collect    Suggest
Details    Another Slot
 │
 ▼
Book Appointment
(n8n_appointment_book)
 │
 ▼
Confirmation
 │
 ▼
Call Ends
```

---

## 📋 Workflow Process

### 1. Patient calls the clinic.

The AI receptionist greets the patient and asks how it can help.

---

### 2. Appointment Availability

The workflow calls:

```
n8n_appointment_avail
```

to check available dates and time slots.

---

### 3. Information Collection

If a slot is available, the AI collects:

- Patient Name
- Phone Number
- Appointment Date
- Appointment Time
- Reason for Visit

---

### 4. Appointment Booking

After confirmation, the workflow calls

```
n8n_appointment_book
```

to create the appointment.

---

### 5. Confirmation

The patient receives confirmation through the AI voice assistant.

---

# 🧰 Webhook Tools

## 1. Availability Tool

**Tool Name**

```
n8n_appointment_avail
```

Purpose

- Check available appointment slots

Input

```json
{
    "date":"2026-08-15"
}
```

Output

```json
{
    "available":true,
    "slots":[
        "10:00 AM",
        "10:30 AM",
        "11:00 AM"
    ]
}
```

---

## 2. Booking Tool

**Tool Name**

```
n8n_appointment_book
```

Purpose

- Books appointment

Input

```json
{
    "name":"John",
    "phone":"9876543210",
    "date":"2026-08-15",
    "time":"10:30 AM",
    "reason":"General Consultation"
}
```

Output

```json
{
    "status":"Booked",
    "appointment_id":"APT-2045"
}
```

---

# 📁 Project Structure

```
AI-Clinic-Appointment-Assistant

│
├── workflow.json
├── README.md
├── screenshots/
│   ├── workflow.png
│   ├── conversation.png
│   └── booking.png
├── docs/
├── assets/
└── LICENSE
```

---

# ⚙ Installation

1. Clone the repository

```
git clone https://github.com/SharanRamkumar/Shayna---The-AI-voice-assistant-for-clinic.git
```

2. Import the workflow into n8n.

3. Configure your webhook URLs.

4. Connect Vapi to the n8n webhook.

5. Configure your API keys.

6. Activate the workflow.

---

# 💡 Example Conversation

**AI**

>Hello! Welcome to ABC Clinic. How may I help you today?

**Patient**

>I would like to book an appointment.

**AI**

>Sure. Which date would you prefer?

**Patient**

>Tomorrow.

**AI**

>Let me check the available slots.

*(Calls `n8n_appointment_avail`)*

**AI**

>We have 10:00 AM and 11:30 AM available.

**Patient**

>10 AM.

**AI**

>May I have your name and phone number?

*(Collects details)*

*(Calls `n8n_appointment_book`)*

**AI**

>Your appointment has been successfully booked. We look forward to seeing you tomorrow at 10:00 AM.

---

# 🔒 Future Improvements

- SMS reminders
- WhatsApp confirmations
- Email confirmations
- Doctor-specific booking
- Appointment cancellation
- Appointment rescheduling
- Multi-language support
- Patient history lookup
- Google Calendar integration

---

# 👨‍💻 Developed By

**AutoFlowLabs**

AI Business Automation Solutions

📧 sharanrs1205automations@gmail.com

📞 +91 90619 57966

---

# ⭐ License

This project is licensed under the MIT License.
