# Task 1 – GTM Event Schema

## Introduction

This document outlines the Google Tag Manager (GTM) event tracking plan for the OrthoNow website. The objective is to track important user interactions, measure the appointment booking funnel, and provide accurate data to Google Analytics 4 (GA4) and Google Ads for reporting and campaign optimization.

---

# 1. Website User Interactions

- Book an Appointment
- Click **Call Now**
- Open WhatsApp Chat
- Download Patient Guide
- Visit a Clinic Location Page
- Read Blog Articles

---

# 2. GTM Event Schema

| Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|------------|--------------|----------------|-----------------------|
| `page_view` | Page View | page_title, page_location, page_path | Pages & Screens Report |
| `booking_step_complete` | Custom Event (dataLayer) | step_number, step_name, clinic_location, specialty | Funnel Exploration |
| `booking_completed` | Custom Event (dataLayer) | booking_id, clinic_location, specialty, preferred_date | Conversions Report & Google Ads Conversion |
| `call_now_clicked` | Click Trigger (Telephone Link) | phone_number, clinic_location, page_location | Events Report |
| `whatsapp_chat_opened` | Click Trigger (WhatsApp Link) | page_location, clinic_location, source_page | Events Report |
| `patient_guide_download` | Form Submission + File Download | guide_name, patient_name, phone_number | Lead Generation Report |
| `clinic_page_view` | Page View | clinic_name, city, page_path | Pages & Screens Report |
| `blog_scroll_25` | Scroll Depth (25%) | article_title, scroll_percentage, page_path | Engagement Report |
| `blog_scroll_50` | Scroll Depth (50%) | article_title, scroll_percentage, page_path | Engagement Report |
| `blog_scroll_75` | Scroll Depth (75%) | article_title, scroll_percentage, page_path | Engagement Report |
| `blog_scroll_100` | Scroll Depth (100%) | article_title, scroll_percentage, page_path | Highly Engaged Users Audience |

---

# 3. Booking Funnel Tracking

## 3.1 Booking Funnel

The OrthoNow appointment booking process consists of three steps:

```text
Step 1
Select Clinic Location + Specialty
        ↓
Step 2
Enter Name + Phone + Preferred Date
        ↓
Step 3
Confirm Booking
```

---

## 3.2 How GTM Tracks Each Step

Since the booking form is a multi-step form, Google Tag Manager (GTM) cannot automatically detect when a user moves from one step to another. The front-end developer pushes a custom event into the `dataLayer` whenever a booking step is completed. GTM listens for these custom events and forwards them to Google Analytics 4 (GA4) for funnel reporting and analysis.

---

## 3.3 dataLayer Push Examples

### Step 1

```javascript
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 1,
  step_name: "location_specialty_selected",
  clinic_location: "Indiranagar",
  specialty: "Knee Replacement"
});
```

### Step 2

```javascript
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 2,
  step_name: "patient_details_entered",
  clinic_location: "Indiranagar",
  specialty: "Knee Replacement",
  preferred_date: "2026-07-15"
});
```

### Step 3

```javascript
window.dataLayer.push({
  event: "booking_completed",
  step_number: 3,
  step_name: "booking_confirmed",
  booking_id: "BK123456",
  clinic_location: "Indiranagar",
  specialty: "Knee Replacement",
  preferred_date: "2026-07-15"
});
```

---

## 3.4 Funnel Drop-off Tracking in GA4

A **Custom Event Trigger** is configured in GTM for:

- `booking_step_complete`
- `booking_completed`

Whenever the website pushes one of these events into the `dataLayer`, GTM forwards the event to Google Analytics 4.

The funnel in **GA4 Funnel Exploration** is configured as:

1. `booking_step_complete` (Step 1)
2. `booking_step_complete` (Step 2)
3. `booking_completed`

This setup helps identify where users abandon the booking process. For example:

- If many users complete **Step 1** but not **Step 2**, the personal details form may be causing friction.
- If users complete **Step 2** but not **Step 3**, the confirmation step may need improvement.

---

# 4. Google Ads Conversion Action

## Conversion Action Selected

**Primary Conversion Event:** `booking_completed`

## Why this Conversion?

The **`booking_completed`** event represents the primary business objective of the website—a successfully booked consultation. It is more valuable than intermediate actions such as clicking the **Call Now** button, opening WhatsApp, or downloading the patient guide.

Importing this event into Google Ads allows campaigns to optimize for users who are most likely to complete a consultation booking, improving lead quality and Return on Ad Spend (ROAS).

---

## Summary

This GTM implementation enables:

- Accurate tracking of important user interactions
- Measurement of the complete booking funnel
- GA4 reporting and funnel analysis
- Google Ads conversion tracking
- Better optimization of healthcare marketing campaigns