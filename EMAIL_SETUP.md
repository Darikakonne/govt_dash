st detail me abt the webs# Notification Setup Instructions - QUICK START

## 🚀 **To Send Real Emails (5 minutes setup)**

## 1. Create an EmailJS Account

1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Sign up for a free account
3. Verify your email address

## 2. Set Up Email Service

1. In your EmailJS dashboard, go to "Email Services"
2. Click "Add New Service"
3. Choose your email provider (Gmail, Outlook, Yahoo, etc.)
4. Follow the setup instructions to connect your email account
5. Note down your **Service ID** (it looks like: `service_xxxxxx`)

## 3. Create Email Template

1. Go to "Email Templates" in your dashboard
2. Click "Create New Template"
3. Use this template structure:

**Subject:**
{{subject}}

**To Email:**
{{to_email}}

**Body:**
```
Dear {{to_name}},

{{message}}

Complaint Details:
- ID: {{complaint_id}}
- Title: {{complaint_title}}
- Status: {{status}}

Best regards,
City Civic Services Department
```

4. Save the template and note down your **Template ID** (it looks like: `template_xxxxxx`)

## 4. Get Your Public Key

1. Go to "Account" → "General"
2. Copy your **Public Key** (it looks like: `xxxxxxxxxxxxxx`)

## 5. Configure Environment Variables

Update your `.env` file with the values you obtained:

```env
VITE_EMAILJS_SERVICE_ID="your_service_id_here"
VITE_EMAILJS_TEMPLATE_ID="your_template_id_here"
VITE_EMAILJS_PUBLIC_KEY="your_public_key_here"
```

## 6. Test the Setup

1. Restart your development server
2. File a new complaint
3. Check your email inbox for the confirmation email
4. Update a complaint status as admin
5. Verify that emails are received

## Troubleshooting

- **Emails not sending**: Check your EmailJS dashboard for error messages
- **Service quota exceeded**: EmailJS free plan has limits (200 emails/month)
- **Template not working**: Ensure all template variables are included
- **CORS issues**: EmailJS handles CORS automatically

## Email Types

The system sends three types of emails:

1. **Complaint Confirmation**: Sent to users when they file a complaint
2. **Status Updates**: Sent to users when complaint status changes
3. **Admin Notifications**: Sent to admin when new complaints are filed

All emails are also stored in the in-app email inbox for reference.