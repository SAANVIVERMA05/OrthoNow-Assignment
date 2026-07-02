# Task 1 – Google Tag Manager (GTM) & Google Analytics 4 (GA4) Tracking Schema

This document outlines the proposed Google Tag Manager (GTM) event tracking strategy for the **OrthoNow** healthcare consultation landing page. The goal is to measure user engagement, analyze the booking funnel, identify drop-off points, and optimize Google Ads campaigns using meaningful conversion data.

---

# 1. GTM Event Tracking Schema

| Event Name | GTM Trigger Type | Trigger Rule / Condition | Custom Parameters | Target GA4 Report |
|------------|------------------|--------------------------|-------------------|-------------------|
| `page_view` | Page View | Every page load | `page_title`, `page_location`, `page_referrer` | Engagement → Pages and Screens |
| `consultation_form_started` | Element Focus | User focuses on Name or Phone input | `form_id`, `form_name`, `initial_field` | Engagement → Events |
| `consultation_form_submitted` | Custom Event | Triggered after successful form submission | `patient_name`, `phone_number`, `symptom`, `submission_time` | Engagement → Events, Admin → Conversions |
| `call_now_click` | Link Click | User clicks a `tel:` link | `link_url`, `link_text`, `page_location` | Engagement → Events |
| `whatsapp_click` | Link Click | User clicks a WhatsApp link | `link_url`, `link_text`, `page_location` | Engagement → Events |
| `clinic_page_view` | Page View | User visits a clinic location page | `clinic_location`, `page_location` | Engagement → Pages and Screens |
| `patient_guide_download` | Link Click | User downloads a PDF guide | `file_name`, `file_extension`, `link_url` | Engagement → Events |
| `blog_scroll_25` | Scroll Depth | User reaches 25% scroll depth | `page_location`, `percent_scrolled` | Engagement → Events |
| `blog_scroll_50` | Scroll Depth | User reaches 50% scroll depth | `page_location`, `percent_scrolled` | Engagement → Events |
| `blog_scroll_75` | Scroll Depth | User reaches 75% scroll depth | `page_location`, `percent_scrolled` | Engagement → Events |
| `blog_scroll_100` | Scroll Depth | User reaches 100% scroll depth | `page_location`, `percent_scrolled` | Engagement → Events |

---

# 2. Three-Step Appointment Booking Funnel

The consultation booking process is divided into three key stages.

```
Step 1
Select Clinic Location & Specialty
            │
            ▼
Step 2
Enter Name & Phone Number
            │
            ▼
Step 3
Submit Consultation Request
```

## Step 1 – Select Clinic Location & Specialty (`booking_step_complete`)

**Definition**

The user selects the preferred clinic location and orthopedic specialty before proceeding with the consultation booking.

**Role**

This step captures the user's initial booking intent and helps identify the most popular clinic locations and specialties.

---

## Step 2 – Enter Name & Phone Number (`booking_step_complete`)

**Definition**

The user enters their name and phone number required for the consultation request.

**Role**

This step measures engagement with the booking process and helps identify where users abandon the form before submission.

---

## Step 3 – Submit Consultation Request (`consultation_form_submitted`)

**Definition**

The user successfully submits the consultation request form after validation.

**Role**

This is the final business conversion and represents a qualified patient lead.

---

# 3. window.dataLayer.push() Examples

## Step 1

```javascript
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 1,
  clinic_location: "Delhi",
  specialty: "Orthopedic"
});
```

---

## Step 2

```javascript
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 2,
  patient_name: "Jane Doe",
  phone_number: "9876543210"
});
```

---

## Step 3

```javascript
window.dataLayer.push({
  event: "consultation_form_submitted",
  patient_name: "Jane Doe",
  phone_number: "9876543210",
  symptom: "Spine Pain",
  submission_time: "2026-07-03T10:15:00Z"
});
```

---

# 4. Funnel Analysis Using GA4 Funnel Exploration

Google Analytics 4 Funnel Exploration helps visualize how users progress through the booking journey and where they abandon the process.

### Example Funnel

| Step | Users |
|------|------:|
| Select Clinic & Specialty | 100 |
| Enter Name & Phone | 78 |
| Consultation Form Submitted | 60 |

This report helps identify:

- Drop-off between Step 1 and Step 2, indicating users lose interest before entering their details.
- Drop-off between Step 2 and Step 3, indicating form usability or validation issues.
- Differences in conversion rates across mobile, desktop, traffic sources, or campaigns.

These insights help improve the booking experience and increase overall conversion rates.

---

# 5. Google Ads Conversion Recommendation

## Recommended Conversion Event

**`consultation_form_submitted`**

### Reason

This event represents a successful consultation request from a potential patient.

Unlike page views or button clicks, a completed consultation form indicates strong purchase intent and generates a qualified lead for the healthcare business.

Using this event as the primary Google Ads conversion allows Smart Bidding strategies such as **Target CPA** and **Maximize Conversions** to optimize campaigns toward users who are most likely to submit consultation requests, improving lead quality and return on advertising spend (ROAS).

---

# Conclusion

The proposed GTM and GA4 tracking strategy provides complete visibility into the patient consultation journey. By tracking user engagement, booking progression, and successful consultation requests, OrthoNow can improve user experience, reduce funnel abandonment, measure marketing effectiveness, and optimize Google Ads campaigns using high-quality conversion data.