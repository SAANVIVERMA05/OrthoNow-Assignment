# OrthoNow Healthcare Landing Page

## Project Overview
This repository contains the source code and documentation for the OrthoNow healthcare consultation landing page, developed as part of the Namoza Developer Assignment. 

The project demonstrates a high-performance, mobile-first responsive frontend developed in vanilla web technologies, combined with an analytics implementation plan for Google Tag Manager (GTM) / Google Analytics 4 (GA4), and a robust backend integration workflow design for CRM and messaging automation.

---

## Features
- **Responsive Healthcare Landing Page**: Fluid grid layout optimized for mobile, tablet, and desktop screens.
- **Modern UI and Clean Design**: Styled with a premium medical color palette, mesh gradients, glassmorphism, and responsive CSS animations.
- **Consultation Booking Form**: High-converting request form featuring floating labels and real-time validation feedback.
- **Client-Side Form Validation**: Real-time name length and standardized phone formatting checks.
- **Success Confirmation Screen**: Immersive thank-you overlay dynamically populated with patient contact info.
- **Google Tag Manager dataLayer Implementation**: Pushes customized booking event telemetry to the client-side `dataLayer` namespace.
- **Google Analytics 4 Event Tracking**: Event taxonomy planning to analyze user interaction data.
- **Trust Indicators**: Stat widgets detailing patient ratings, specialized doctors, and medical wait times.
- **Testimonials Section**: Autoplay patient review slider with navigation dots coded in vanilla JavaScript.
- **FAQ Section**: Interactive accordion widget with smooth height expansion transition.

---

## Tech Stack

### Frontend
- HTML5 (Semantic Structure)
- CSS3 (Vanilla Custom Properties & Responsive Breakpoints)
- JavaScript (ES6+ Form Handling & Widget Logic)

### Analytics
- Google Tag Manager (Conceptual Implementation)
- Google Analytics 4 (Conceptual Schema Design)

### Documentation
- Markdown (System Design & Analytics Documentation)

---

## Project Structure
```text
OrthoNow-Assignment/
│
├── index.html       # Landing page containing HTML, CSS styling, and JavaScript logic
├── task1.md         # Google Tag Manager & Google Analytics 4 tracking schema planning
├── task3.md         # Backend API, CRM, and WhatsApp messaging integration design
└── README.md        # Project documentation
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

When a user submits the booking form and client-side validation passes, the frontend pushes the following event into GTM's database:

**`consultation_form_submitted`**

### Pushed Parameter Schema
- `patient_name`: The full name of the patient (String).
- `phone_number`: The formatted E.164 phone contact number (String).
- `symptom`: The select option matching the injury pain area (String).
- `submission_time`: The ISO-8601 standardized transaction timestamp (String).

---

## Google Analytics Events

The application is structured to trigger and capture the following GA4 event schema:

| Event Name | Event Category | Trigger Event |
| :--- | :--- | :--- |
| `page_view` | System | Standard page load |
| `consultation_form_started` | Engagement | Input field focus within the booking form |
| `consultation_form_submitted` | Conversion | Successful verification and submission |
| `call_now_click` | Engagement | Click to dial clinical hotline links |
| `whatsapp_click` | Engagement | Click to open mobile WhatsApp API chat |
| `clinic_page_view` | Engagement | Page view on clinic details/location sheets |
| `patient_guide_download` | Engagement | PDF download link interaction |
| `blog_scroll_25` | Scroll | 25% vertical scroll threshold achieved on articles |
| `blog_scroll_50` | Scroll | 50% vertical scroll threshold achieved on articles |
| `blog_scroll_75` | Scroll | 75% vertical scroll threshold achieved on articles |
| `blog_scroll_100` | Scroll | 100% vertical scroll threshold achieved on articles |

---

## How to Run

1. **Download the Project**: Clone or extract the repository files to your local system directory.
2. **Open index.html**: Open [index.html](file:///c:/Users/Saanvi%20Verma/Downloads/Namoza-Developer-Assignment/index.html) directly in any modern browser (Chrome, Edge, Firefox, or Safari), or serve the directory using a web extension such as VS Code Live Server.
3. **Fill the Consultation Form**: Enter a test name and a 10-digit phone number.
4. **Submit the Form**: Click "Request Same-Day Slot" and observe the inline loader and success confirmation message.
5. **Open Developer Tools**: Press `F12` or right-click anywhere on the screen and select **Inspect**. Navigate to the **Console** tab.
6. **Verify the dataLayer Push**: In the console command prompt, type:
   ```javascript
   window.dataLayer
   ```
   Press Enter to inspect the registered event log array and verify the `consultation_form_submitted` telemetry block.

---

## Assignment Deliverables

✅ **Responsive Landing Page**: Complete semantic code written in a single [index.html](file:///c:/Users/Saanvi%20Verma/Downloads/Namoza-Developer-Assignment/index.html) file.

✅ **GTM Event Tracking Schema**: Standardized event parameters and structures detailed in [task1.md](file:///c:/Users/Saanvi%20Verma/Downloads/Namoza-Developer-Assignment/task1.md).

✅ **Backend Integration Design**: HubSpot, Karix, and Ads attribution data workflow documented in [task3.md](file:///c:/Users/Saanvi%20Verma/Downloads/Namoza-Developer-Assignment/task3.md).

---

## Future Improvements
- **Backend API Integration**: Build out the microservice layer to support POST lead capture requests.
- **HubSpot CRM Integration**: Map contact custom attributes dynamically to HubSpot dashboard groups.
- **Karix WhatsApp API**: Set up transactional templates on Karix gateway accounts for patient updates.
- **Google Ads Conversion API**: Stream offline conversion events directly from backend nodes to GA4.
- **Appointment Scheduling**: Embed calendar date-time selectors for booking non-urgent clinic visits.
- **Database Integration**: Set up permanent SQL databases to log patient slots securely.

---

## Author

- **Name**: Navnit Bihari
- **Role**: B.Tech CSE Student | Frontend Developer
- **GitHub**: [github.com/NavnitBihari](https://github.com/NavnitBihari)
- **LinkedIn**: [linkedin.com/in/navnit-bihari](https://linkedin.com/in/navnit-bihari)
- **Email**: navnit.bihari@example.com
