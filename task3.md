# Task 3 – Consultation Form Integration Design

## Overview

When a user submits the consultation booking form on the landing page, the system securely processes the request, stores the lead in the CRM, sends an automated WhatsApp confirmation, and tracks the conversion for marketing analytics.

---

## 1. End-to-End Architecture Diagram

```text
User
  │
  ▼
Landing Page
  │ (HTTPS POST Payload)
  ▼
Backend API
  ├───► HubSpot CRM (Lead Storage / Deduplication)
  ├───► Karix WhatsApp API (Confirmation Message)
  └───► Google Ads Conversion Tracking (GTM/GA4 Server-Side Measurement)
```

---

## 2. API Request Flow

1. User submits the consultation form.
2. Frontend validates the input fields.
3. Frontend sends an HTTPS POST request to the backend.
4. Backend validates the request.
5. Backend stores or updates the contact in HubSpot.
6. Backend triggers a WhatsApp confirmation through Karix.
7. Backend records the successful conversion for Google Ads.
8. Backend returns a success response to the landing page.

---

## 3. Landing Page to Backend Communication
After local validation checks on the browser, data is transmitted to the Backend API via an asynchronous HTTPS POST request containing a JSON payload:
```json
{
  "name": "John Doe",
  "phone": "+15551234567",
  "symptom": "spine"
}
```
Using encryption (TLS 1.3) protects patient data in transit.

---

## 4. HubSpot Lead Storage & Update Flow
The backend initiates a search query to the HubSpot Contacts API searching for an existing contact record with a matching phone number.
- **New Patients**: A contact is created with fields: Name, Phone, Primary Symptom, Lead Status (New), and Lead Source (Landing Page).
- **Existing Patients**: The contact's metadata is updated, appending the new symptom inquiry to their timeline, preventing contact fragmentation.

---

## 5. WhatsApp Confirmation via Karix API
Once HubSpot verifies lead storage, the backend triggers an asynchronous worker to dispatch a WhatsApp message template via the Karix Business API:
- **Payload**: Standard recipient phone number and localized template variables (Name, Clinic Name).
- **SLA**: Messages are queued via a dedicated message broker (e.g. RabbitMQ) to guarantee delivery to the patient's device within 2 minutes of submission.

---

## 6. Google Ads Conversion Tracking
Conversions are captured via server-side Google Tag Manager (sGTM) or Google Ads API. The backend sends the hashed phone number, event name (`consultation_form_submitted`), and timestamp to sGTM, ensuring ads are optimized for actual bookings.

---

## 7. Backend Response

If all operations complete successfully, the backend returns a response such as:

```json
{
  "success": true,
  "message": "Consultation request submitted successfully.",
  "bookingStatus": "Pending Confirmation"
}
```

The frontend then displays the success message and informs the user that the care coordinator will contact them shortly.

---

## 8. Major Failure Point: Duplicate Contacts
Because only the phone number is collected as a unique identifier, duplicate contact entries will occur if the backend creates a new contact record on every submit (e.g., if a patient books multiple appointments).

---

## 9. Preventing Duplicates
The backend must perform a lookup using HubSpot's `/crm/v3/objects/contacts/search` endpoint. It searches using the normalized E.164 phone number. If a match exists, the backend executes an update (`PATCH`) on the existing ID instead of a create (`POST`).

---

## 10. Retry Mechanisms, Logging, & SLA
- **Retry Policy**: Implement exponential backoff (e.g., 3 retries at 2s, 4s, 8s) for external API failures.
- **Dead Letter Queue (DLQ)**: Failed messages are routed to a DLQ for support audit.
- **Logging/Monitoring**: Active monitoring alerts the engineering team if API response times exceed 1.5 seconds.
- **SLA**: Guarantee 99.9% uptime for lead ingestion and under-2-minute WhatsApp alerts.

---

## Conclusion
This backend integration design connects lead capturing, customer relation databases, immediate automated communication, and conversion measurements into a single unified flow. By designing for deduplication and system resilience, we ensure high data quality and a premium patient experience.
