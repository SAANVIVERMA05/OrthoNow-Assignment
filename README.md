# OrthoNow Healthcare Landing Page

## Project Overview

This project was developed as part of the **Namoza Developer Assignment**.

OrthoNow is a responsive healthcare consultation landing page built using **HTML5, CSS3, and Vanilla JavaScript**. The project focuses on creating a modern, mobile-friendly user experience while demonstrating frontend development skills, Google Tag Manager (GTM) event tracking concepts, Google Analytics 4 (GA4) event planning, and backend integration design.

The landing page allows users to request an orthopedic consultation, validates user input, displays a confirmation message after successful submission, and pushes a GTM `dataLayer` event for analytics tracking.

---

## Features

- Responsive healthcare landing page
- Mobile-first responsive design
- Modern and clean user interface
- Consultation booking form
- Client-side form validation
- Success confirmation screen
- Google Tag Manager (`dataLayer`) implementation
- Google Analytics 4 event tracking plan
- Trust indicators
- Patient testimonials
- FAQ section
- Smooth scrolling and interactive UI

---

## Tech Stack

### Frontend

- HTML5
- CSS3
- JavaScript (ES6)

### Analytics

- Google Tag Manager (GTM)
- Google Analytics 4 (GA4)

### Documentation

- Markdown

---

## Project Structure

```text
OrthoNow-Assignment/
│
├── index.html
├── task1.md
├── task3.md
└── README.md
```

---

## Form Submission Flow

```text
User Fills Consultation Form
            │
            ▼
     Frontend Validation
            │
            ▼
 window.dataLayer.push()
            │
            ▼
   Success Message Displayed
```

When the consultation form is submitted successfully, the application pushes the following event into the browser's **dataLayer**, allowing Google Tag Manager to capture the event for analytics.

### Event Name

```javascript
consultation_form_submitted
```

### Event Parameters

| Parameter | Description |
|------------|-------------|
| patient_name | Patient's full name |
| phone_number | Patient's phone number |
| symptom | Selected orthopedic concern |
| submission_time | Date and time of form submission |

---

## Google Analytics Events

| Event Name | Purpose |
|------------|----------|
| page_view | Track page visits |
| consultation_form_started | Track when a user starts filling the consultation form |
| consultation_form_submitted | Track successful consultation requests |
| call_now_click | Track clicks on the Call Now button |
| whatsapp_click | Track WhatsApp button clicks |
| clinic_page_view | Track clinic page visits |
| patient_guide_download | Track PDF downloads |
| blog_scroll_25 | Track 25% blog scroll |
| blog_scroll_50 | Track 50% blog scroll |
| blog_scroll_75 | Track 75% blog scroll |
| blog_scroll_100 | Track complete blog reading |

---

## How to Run the Project

1. Download or clone the repository.

2. Open the project folder.

3. Open `index.html` in any modern web browser

**OR**

Run the project using **Live Server**.

4. Fill in the consultation form.

5. Submit the form.

6. Open the browser Developer Tools (`F12`).

7. Go to the **Console** tab.

8. Type:

```javascript
window.dataLayer
```

9. Verify that the following event appears:

```javascript
{
  event: "consultation_form_submitted",
  patient_name: "...",
  phone_number: "...",
  symptom: "...",
  submission_time: "..."
}
```

---

## Assignment Deliverables

- ✅ Responsive Healthcare Landing Page
- ✅ Google Tag Manager Event Tracking Schema
- ✅ Google Analytics 4 Event Planning
- ✅ Backend Integration Design
- ✅ Documentation

---

## Future Improvements

- Backend API Integration
- HubSpot CRM Integration
- Karix WhatsApp API Integration
- Google Ads Conversion API
- Appointment Scheduling System
- Database Integration
- User Authentication
- Admin Dashboard

---

## Author

**Name**: Saanvi Verma
**Role**: B.Tech CSE Student | Developer
**GitHub**: https://github.com/SAANVIVERMA05
**LinkedIn**: https://www.linkedin.com/in/saanvi-verma-71a370275/
**Email**: [saanvi9262@gmail.com]

---

## Acknowledgements

This project was developed as part of the **Namoza Developer Assignment** to demonstrate development, analytics planning, and backend integration design skills.