# Automation Setup Guide
## Zapier and Make (Integromat) Workflow Templates for Review Request Automation

---

## Introduction

Automation transforms your review request system from manual work into a machine that runs itself. By connecting your existing tools—your scheduling software, CRM, email platform, and review platforms—you can create workflows that automatically request reviews at the perfect moment without any manual intervention.

This guide provides complete step-by-step instructions for building powerful review request automations using two popular automation platforms: Zapier and Make (formerly Integromat). No coding knowledge is required—just follow the templates exactly.

**Why Automate?**

- Save 5-10 hours per week on manual review requests
- Request reviews immediately while customer satisfaction is highest
- Never miss a customer because you're too busy
- Scale your review generation without scaling your workload

---

## Understanding Automation Platforms

### Zapier vs. Make: Which to Choose

| Feature | Zapier | Make (Integromat) |
|---------|--------|-------------------|
| Ease of use | Very beginner-friendly | Moderate learning curve |
| Free tier | 100 tasks/month | 1,000 operations/month |
| Pricing | Starts at $19.99/month | Starts at $9/month |
| Visual builder | Simple flow | Advanced visual builder |
| Complex logic | Limited | Very powerful |
| Best for | Beginners, simple automations | Advanced users, complex workflows |

### Key Concepts

**Trigger:** An event that starts your automation (e.g., "new customer booked")

**Action:** What happens when triggered (e.g., "send email with review link")

**Filter:** A condition that must be true for the automation to continue (e.g., "only if service was completed")

**Formatter:** A tool to transform data (e.g., "extract first name from full name")

---

## Zapier Automation Templates

### Zap 1: Booking Completed → Review Request Email

**Best for:** Businesses using scheduling software like Acuity, Calendly, or Square Appointments

**Trigger App:** Your scheduling software
**Trigger Event:** New booking created
**Action App:** Email platform (Gmail, Mailchimp, etc.)
**Action:** Send review request email

**Step-by-Step Setup:**

1. **Create new Zap**
   - Name it: "New Booking → Review Request Email"
   - Click "Create Zap"

2. **Set up Trigger**
   - Search for and select your scheduling app
   - Sign in to your account (authorize access)
   - Select trigger event: "New Booking"
   - Test the trigger to pull sample data

3. **Configure Trigger Data**
   - Map these fields from your booking:
     - Customer name
     - Customer email
     - Service date
     - Service type
     - Appointment time

4. **Add Filter (Optional)**
   - Click "+" below trigger
   - Select "Filter by Zapier"
   - Set condition: "Service Date" > "Today" (to exclude past bookings)
   - Or set: "Service Status" = "Confirmed"

5. **Set up Email Action**
   - Search for and select your email app
   - Sign in to your account
   - Select action event: "Send Email"
   - Configure email fields:
     - To: Customer email from trigger
     - Subject: "Thanks for booking with [Business Name]!"
     - Body: Use email template from `03_EMAIL_TEMPLATES.md`
   - Use dynamic fields: {{Customer First Name}}, {{Service Date}}, etc.

6. **Add Delay (Recommended)**
   - Click "+" after trigger
   - Select "Delay"
   - Set delay: 24 hours after service completion
   - (Adjust timing based on your follow-up schedule)

7. **Test and Enable**
   - Run test with sample data
   - Review email that would be sent
   - Fix any issues
   - Enable Zap

### Zap 2: Google Form Submission → Review Link SMS

**Best for:** Businesses collecting post-service feedback via Google Forms

**Trigger App:** Google Forms
**Trigger Event:** New form response
**Action App:** SMS platform (Twilio, MessageBird, etc.)
**Action:** Send SMS with review link

**Step-by-Step Setup:**

1. **Create new Zap**
   - Name: "Feedback Form → Review SMS"
   - Click "Create Zap"

2. **Set up Trigger**
   - Search and select "Google Forms"
   - Sign in to your Google account
   - Select trigger: "New Form Response"
   - Select your feedback form
   - Test trigger

3. **Add Filter**
   - Add filter step
   - Condition: "Would you recommend us?" contains "Yes"
   - Or: "Overall satisfaction rating" > 4

4. **Set up SMS Action**
   - Search and select your SMS app
   - Sign in (Twilio recommended for US businesses)
   - Select action: "Send SMS"
   - Configure:
     - From number: Your Twilio number
     - To number: Customer phone from form
     - Message: Use template from `02_SMS_SCRIPTS.md`
   - Include dynamic fields for personalization

5. **Add Delay If Needed**
   - Consider adding delay if form is filled during service
   - Delay until service completion

6. **Test and Enable**

### Zap 3: Square Payment → Review Request Sequence

**Best for:** Retail businesses using Square for payments

**Trigger App:** Square
**Trigger Event:** New payment
**Action App:** Email sequence (Mailchimp)
**Action:** Add to review email sequence

**Step-by-Step Setup:**

1. **Create new Zap**
   - Name: "Square Payment → Review Sequence"
   - Create Zap

2. **Set up Trigger**
   - Select Square
   - Sign in to Square account
   - Trigger: "New Payment"
   - Test trigger

3. **Filter for Qualifying Payments**
   - Add filter
   - Condition: "Amount" > 0 (exclude refunds)
   - Optional: "Itemizations" contains "Service" or specific product tags

4. **Add to Email Sequence (Mailchimp)**
   - Search and select Mailchimp
   - Sign in
   - Action: "Add/Update Subscriber"
   - Configure:
     - Email address: From Square payment
     - First name: From Square payment
     - Tags: Add "Review Sequence"
   - This triggers your automated email sequence

5. **Add Delay**
   - Delay 2-4 hours (or next day based on preference)

6. **Add Email Step**
   - Add Mailchimp "Send Email" action
   - Use appropriate template from `03_EMAIL_TEMPLATES.md`

7. **Test and Enable**

### Zap 4: Positive Survey Response → Automatic Review Request

**Best for:** Businesses using NPS or satisfaction surveys

**Trigger App:** Your survey tool (Typeform, SurveyMonkey, etc.)
**Trigger Event:** New response
**Action App:** Gmail or SMS
**Action:** Send review request

**Step-by-Step Setup:**

1. **Create new Zap**
   - Name: "Positive Survey → Review Request"

2. **Trigger Setup**
   - Select your survey tool
   - Configure trigger event
   - Test with sample positive response

3. **Filter for Positive Responses**
   - Add filter step
   - Condition varies by survey type:
     - NPS: Score >= 9
     - Rating scale: Rating >= 4
     - Yes/No: Response = "Yes"

4. **Configure Review Request**
   - Email or SMS action
   - Personalize based on survey data
   - Include specific details from their feedback

5. **Test and Enable**

---

## Make (Integromat) Automation Templates

### Scenario 1: Complete Review Request Workflow

**Best for:** Businesses wanting a complete end-to-end system

**Trigger:** New customer in CRM or booking system
**Operations:**
1. Get customer details
2. Create task to follow up in X days
3. Send review request after service
4. Add to tracking spreadsheet
5. Wait and send follow-up if no response

**Step-by-Step Setup:**

1. **Create New Scenario**
   - Click "Create a new scenario"
   - Click the central "plus" to add first module

2. **Add Trigger Module**
   - Search for your CRM or booking app
   - Select "Watch Records" or "New Record"
   - Configure:
     - Select module/table for customers
     - Set to "Watch" for real-time or "Search" for polling
   - Click "OK"

3. **Get Customer Details**
   - Add next module from same app
   - Select "Get a Record"
   - Map customer ID from trigger
   - Click "OK"

4. **Filter for Completed Services**
   - Add "Tools" → "Router"
   - Add "Tools" → "Filter"
   - Set condition: {{1.status}} = "completed"

5. **Add to Google Sheets (Tracking)**
   - Add Google Sheets module
   - Select "Add a Row"
   - Configure spreadsheet and sheet
   - Map fields:
     - Customer name
     - Email
     - Service date
     - Request status
   - Click "OK"

6. **Send Initial Review Request**
   - Add email or SMS module
   - Configure with appropriate template
   - Map customer data
   - Click "OK"

7. **Set Up Follow-Up Sequence**
   - Add "Tools" → "Sleep"
   - Set delay (e.g., 3 days)
   - Connect to another email/SMS module for follow-up

8. **Check for Response and Add Second Follow-Up**
   - Add Google Sheets module to search for customer
   - Add router with filter: If no review received
   - Add second follow-up after another delay

9. **Save and Test**
   - Click "Run Once" to test
   - Review each operation's output
   - Fix any errors
   - Enable scenario

### Scenario 2: QR Code Scan → Review Request

**Best for:** Businesses tracking in-person QR code engagement

**Trigger:** QR scan logged in database
**Operations:**
1. Identify customer from scan
2. Send immediate thank-you SMS
3. Schedule follow-up review request
4. Update tracking

**Step-by-Step Setup:**

1. **Create New Scenario**

2. **Add Trigger Module**
   - Add HTTP module
   - Select "Watch for Custom Webhook Data"
   - Or use Google Sheets: "Watch New Rows"

3. **Identify Customer**
   - Add Google Sheets module
   - "Search Rows" to find matching customer
   - Match by scan location or customer ID

4. **Send Immediate SMS**
   - Add Twilio or MessageBird module
   - "Send SMS"
   - Message: "Thanks for scanning! We'd love your feedback: [Link]"

5. **Schedule Follow-Up**
   - Add Google Calendar or Sleep module
   - Schedule review request for 24-48 hours later

6. **Update Tracking**
   - Update Google Sheet with scan and request details

7. **Enable Scenario**

---

## Tracking Spreadsheet Automation

### Automatically Log All Review Requests

**Zapier/Make: Every review request logged to Google Sheets**

**Setup:**

1. Create "Review Requests" sheet with columns:
   - Timestamp
   - Customer Name
   - Customer Email
   - Request Channel
   - Request Date
   - Review Link
   - Status

2. Add "Add Row" step to every review request Zap/Scenario

3. Use sheet for:
   - Weekly review tracking
   - Identifying non-responders
   - Measuring channel effectiveness

---

## Advanced Automation Strategies

### Conditional Review Requests

**Based on Service Value:**
- High-value customers: Personal outreach first
- Standard customers: Automated sequence
- Low-value first-time: Email only

**Based on Service Type:**
- Complex services: Follow-up call + email
- Simple services: SMS only
- Products: QR code + email follow-up

### Review Request Sequences

**Day 0 (Same Day):**
- Trigger: Service completion
- Action: SMS with review link
- Message: Gratitude + immediate request

**Day 3 (Follow-Up):**
- If no response, send email
- Message: Community impact angle

**Day 7 (Final Request):**
- If still no response, final soft request
- Message: Simple "thinking of you" tone

**Day 14 (Close Loop):**
- If no response, mark as "dormant"
- Remove from active requests
- Do not request again for 90 days

### Multi-Platform Review Requests

**For businesses wanting reviews on multiple platforms:**

**Option A: Sequential Requests**
1. Day 0: Google review request
2. Day 7: If no Google review, Facebook request
3. Day 14: If still nothing, Yelp request

**Option B: Simultaneous Requests**
- Include links to all platforms in single message
- Let customer choose where to review
- Example: "Review us on Google, Facebook, or Yelp: [Google] | [Facebook] | [Yelp]"

---

## Common Automation Issues and Solutions

### Issue: Wrong Customer Information Pulling

**Symptoms:**
- Emails going to wrong addresses
- Names incorrectly mapped

**Solutions:**
- Add filter steps to verify data quality
- Use "Formatter" to clean data before sending
- Add validation: "Email contains @" before sending

### Issue: Too Many Duplicate Requests

**Symptoms:**
- Same customer receiving multiple requests
- No response triggering infinite loops

**Solutions:**
- Add deduplication logic using Google Sheets
- Check if customer already requested
- Use tags in email platform to prevent resend
- Set cap: Maximum 3 requests per customer

### Issue: Automation Not Triggering

**Symptoms:**
- New bookings not generating requests
- Test mode works but live doesn't

**Solutions:**
- Check webhook status in trigger app
- Verify API connection hasn't expired
- Test with real data (sample data sometimes limited)
- Check scheduling (weekends, holidays)

### Issue: SMS Not Sending

**Symptoms:**
- SMS action times out or fails
- Customers not receiving texts

**Solutions:**
- Verify phone number format (include country code)
- Check SMS service balance
- Ensure "From" number is verified
- Review SMS service's sender requirements

---

## Automation Maintenance

### Weekly Maintenance Tasks

- [ ] Check automation run logs for errors
- [ ] Verify customer data quality in triggering apps
- [ ] Review open rates and conversion rates
- [ ] Test that links still work in automated messages

### Monthly Maintenance Tasks

- [ ] Review all active Zaps/Scenarios
- [ ] Update templates if messaging has changed
- [ ] Analyze performance and optimize timing
- [ ] Check for new app integrations
- [ ] Review and update filter conditions

### Quarterly Deep Review

- [ ] Full audit of automation workflows
- [ ] A/B test new subject lines and messages
- [ ] Review compliance requirements
- [ ] Check for platform feature updates
- [ ] Assess ROI of automation investment

---

## Related Documents

- **SMS Scripts:** See `02_SMS_SCRIPTS.md` for text message templates
- **Email Templates:** See `03_EMAIL_TEMPLATES.md` for email templates
- **Follow-Up Schedule:** See `07_FOLLOWUP_SCHEDULE.md` for timing strategy
- **Tracking Sheet:** See `08_REVIEW_TRACKING_SHEET.md` for monitoring results
- **Staff Checklist:** See `05_STAFF_CHECKLIST.md` for team coordination