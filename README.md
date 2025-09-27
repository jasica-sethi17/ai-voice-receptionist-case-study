# AI Voice Receptionist – Case Study

This repository documents an AI Voice Receptionist I developed for a startup during my internship.  
**Note:** The original code and data are proprietary, so this is an architecture + process case study.

---

## 📋 Overview

The goal was to automate inbound calls, answer routine questions, and manage bookings via phone.  
Key requirements:
- Handle real-time voice interactions.
- Manage context across the conversation.
- Integrate with Google Calendar to book, check, and reschedule appointments.
- Notify users by email and WhatsApp.

---

## 🏗️ Architecture

Below is a simplified architecture diagram:
flowchart LR
    A[User Calls via Phone] --> B[Twilio Voice Gateway]
    B --> C[Fastify Server (Node.js)]
    C --> D[Azure OpenAI Realtime API]
    C --> E[SQL Database]
    C --> F[Google Calendar API]
    C --> G[Notification Service (Email + WhatsApp)]

Twilio handles incoming calls.

Fastify Server (JavaScript) orchestrates the flow.

Azure OpenAI Realtime provides AI conversation capabilities.

SQL Database stores appointments and user context.

Google Calendar API books and manages schedules.

Notification Service sends confirmations and reminders.

| Component              | Technology / Service              |
| ---------------------- | --------------------------------- |
| Voice Gateway          | Twilio                            |
| Initial Prototype      | n8n, Airtable, OpenAI, ElevenLabs |
| Production Backend     | JavaScript (Fastify) + SQL        |
| AI Model               | Azure OpenAI Realtime 4.0 Mini    |
| Scheduling Integration | Google Calendar API               |
| Notifications          | Email + WhatsApp (Twilio + SMTP)  |

Key Decisions & Trade-offs

Low-code to Full-code Migration: Started with n8n/Airtable for quick prototyping but switched to full JavaScript + SQL for lower latency and more control.

Model Cost vs Performance: Initially used another model; switched to Azure OpenAI Realtime 4.0 Mini to cut costs while maintaining quality.

Database Design: Created a SQL schema to store users, appointments, and conversation context.

| Step | Description                                                     |
| ---- | --------------------------------------------------------------- |
| 1    | User calls Twilio number                                        |
| 2    | Fastify server receives call and passes to Azure OpenAI         |
| 3    | AI answers FAQs or asks for booking details                     |
| 4    | If booking needed, server collects info (name, email, use case) |
| 5    | Server interacts with Google Calendar to book/reschedule        |
| 6    | Confirmation sent via Email & WhatsApp                          |
| 7    | Data stored in SQL database for future reference                |

Results

Reduced latency by moving to full-code architecture.

Maintained conversation context between steps.

Lowered running costs by switching AI models.

Created a seamless experience for users to book and manage appointments by phone.


Lessons Learned

Start simple with low-code, but be ready to switch to full code for performance and flexibility.

Always weigh cost vs. performance when selecting AI models.

Good database design + API orchestration = smoother scaling.

Clear user flows and fallback stages improve reliability.
