# Email Setup Instructions - QUICK START

## 🚀 **To Send Real Emails (5 minutes setup)**

### **Step 1: Create EmailJS Account**
1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Click "Sign Up" (free account)
3. Verify your email

### **Step 2: Set Up Email Service**
1. In EmailJS dashboard → "Email Services"
2. Click "Add New Service"
3. Choose your email provider:
   - **Gmail** (recommended) - Click Gmail → Connect Account → Grant permissions
   - **Outlook/Hotmail** - Click Outlook → Connect Account
   - **Yahoo** - Click Yahoo → Connect Account
4. Name it "Civic Portal Emails"
5. Copy the **Service ID** (looks like: `service_xxxxxx`)

### **Step 3: Create Email Template**
1. Go to "Email Templates" → "Create New Template"
2. Use this exact template:

**Subject:**
{{subject}}

**To Email:**
{{to_email}}

**From Name:**
Civic Services Department

**From Email:**
noreply@yourdomain.com (or use EmailJS default)

**Reply To:**
noreply@yourdomain.com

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

3. Save template and copy **Template ID** (looks like: `template_xxxxxx`)

### **Step 4: Get Public Key**
1. Go to "Account" → "General"
2. Copy your **Public Key** (looks like: `xxxxxxxxxxxxxx`)

### **Step 5: Update .env File**
Replace the placeholder values in your `.env` file:

```env
VITE_EMAILJS_SERVICE_ID="service_your_actual_service_id"
VITE_EMAILJS_TEMPLATE_ID="template_your_actual_template_id"
VITE_EMAILJS_PUBLIC_KEY="your_actual_public_key"
```

### **Step 6: Test It**
1. Restart your dev server: `npm run dev`
2. Go to `http://localhost:8080`
3. Register a complaint
4. Check your email inbox - you should receive a real email!

## 📧 **What Emails Will Be Sent**

1. **Complaint Confirmation** - Sent to user when filing complaint
2. **Status Updates** - Sent when admin changes complaint status
3. **Admin Notifications** - Sent to admin when new complaints filed

## ⚠️ **Important Notes**

- **Free Plan**: EmailJS free plan allows 200 emails/month
- **Security**: Your email credentials are safe (EmailJS acts as proxy)
- **Delivery**: Emails go through your connected email provider
- **Fallback**: If EmailJS fails, notifications still appear in-app

## 🔧 **Troubleshooting**

**"Email delivery failed" message?**
- Check EmailJS dashboard for error details
- Verify your email service connection
- Ensure template variables match exactly

**Still not working?**
- Check browser console for EmailJS errors
- Verify .env values are correct (no quotes in actual values)
- Try refreshing the page after updating .env

---

**Once configured, your civic portal will send real emails to users' registered email addresses!** 🎉