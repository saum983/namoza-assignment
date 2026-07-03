# Task 3 – Integration & Tracking Strategy

## 1. Data Flow from Landing Page to HubSpot CRM

When a user submits the consultation form, the browser first validates the entered details such as name, phone number, and preferred clinic. After successful validation, a `consultation_form_submitted` event is pushed to the `dataLayer`, allowing Google Tag Manager (GTM) to capture the event and forward it to Google Analytics 4 (GA4) for reporting.

At the same time, the application sends the form data to the backend using a secure API. The backend then creates or updates the contact in HubSpot CRM by storing the user's name, phone number, preferred clinic, lead source (Google Ads), and submission timestamp. Once the contact is successfully created, the backend returns a success response to the landing page, which displays the thank-you message.

## 2. WhatsApp Integration using Karix

After the contact is successfully created in HubSpot, the backend calls the Karix WhatsApp Business API. Karix sends a predefined WhatsApp template message to the patient's registered mobile number confirming that the consultation request has been received. This confirmation message may include the clinic name, appointment request details, and customer support information.

## 3. Google Ads Conversion

The primary conversion event is **`booking_completed`** because it directly represents a successful consultation request. This event should be imported into Google Ads as the primary conversion action. Optimizing campaigns around completed bookings instead of clicks or page views helps improve lead quality and return on ad spend (ROAS).

## 4. Biggest Failure Point

The biggest failure point is the communication between the landing page, backend, and HubSpot CRM. If the API request fails due to network issues, authentication errors, or server downtime, the lead may not be stored in the CRM even though the user completed the form. This can result in lost leads and missed business opportunities.

## 5. Monitoring Strategy

The system should log every form submission and API response. Failed API requests should be recorded with detailed error messages and automatically retried when possible. Monitoring tools such as HubSpot logs, server logs, GTM Preview Mode, and GA4 DebugView should be used to verify that every submission reaches HubSpot and that tracking events are recorded correctly.

## 6. HubSpot Phone Number Deduplication

HubSpot identifies duplicate contacts using configured unique properties. Since multiple family members may share the same phone number, using the phone number alone for deduplication can overwrite existing records. A better approach is to use email as the primary unique identifier when available or create a custom unique patient ID. If only a phone number is available, the backend should check existing contacts carefully before updating records to avoid accidental data loss.
