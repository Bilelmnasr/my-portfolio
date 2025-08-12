# Email Setup Guide for Contact Form

## Option 1: EmailJS (Recommended - Easiest)

### Step 1: Create EmailJS Account
1. Go to [EmailJS.com](https://www.emailjs.com/)
2. Sign up for a free account
3. Verify your email address

### Step 2: Add Email Service
1. In EmailJS dashboard, go to "Email Services"
2. Click "Add New Service"
3. Choose "Gmail" (or your preferred email provider)
4. Connect your Gmail account (mnasrib06@gmail.com)
5. Note down the **Service ID** (e.g., "service_abc123")

### Step 3: Create Email Template
1. Go to "Email Templates"
2. Click "Create New Template"
3. Use this template:

**Subject:** New Contact Form Message from {{from_name}}

**Content:**
```
Hello Bilel,

You have received a new message from your portfolio website:

Name: {{from_name}}
Email: {{from_email}}
Subject: {{subject}}

Message:
{{message}}

Best regards,
Your Portfolio Website
```

4. Save the template and note down the **Template ID** (e.g., "template_xyz789")

### Step 4: Get Your Public Key
1. Go to "Account" → "API Keys"
2. Copy your **Public Key**

### Step 5: Update Your Code
Replace the placeholders in `script.js`:

```javascript
// Line 25: Replace YOUR_PUBLIC_KEY
emailjs.init("your_actual_public_key_here");

// Line 47: Replace YOUR_SERVICE_ID and YOUR_TEMPLATE_ID
emailjs.send('your_service_id_here', 'your_template_id_here', {
```

### Step 6: Test
1. Open your website
2. Fill out the contact form
3. Submit and check your email (mnasrib06@gmail.com)

---

## Option 2: Formspree (Alternative)

If you prefer a simpler solution:

1. Go to [Formspree.io](https://formspree.io/)
2. Sign up and create a new form
3. Get your form endpoint URL
4. Replace the form action in HTML:

```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST" id="contact-form">
```

---

## Option 3: Netlify Forms (If hosting on Netlify)

1. Add `netlify` attribute to your form:
```html
<form netlify id="contact-form">
```

2. Deploy to Netlify
3. Forms will be automatically handled

---

## Troubleshooting

- **Emails not sending**: Check browser console for errors
- **Service ID/Template ID issues**: Verify IDs in EmailJS dashboard
- **Gmail connection**: Make sure to enable "Less secure app access" or use App Passwords
- **Spam folder**: Check spam folder for test emails

## Security Notes

- EmailJS public key is safe to expose in frontend code
- Consider rate limiting for production use
- Monitor your EmailJS usage (free tier has limits)
