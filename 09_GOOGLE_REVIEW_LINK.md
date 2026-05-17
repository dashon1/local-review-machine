# Google Review Link Setup Guide
## Step-by-Step Instructions for Creating Your Custom Review Link

---

## Introduction

Your Google review link is the foundation of your entire review generation system. Every SMS message, email template, QR code, and staff request will direct customers to this link. Getting it right from the start saves you from updating dozens of materials later.

Google makes it relatively easy to create a direct review link for your business, but the process has changed several times over the years, and the interface isn't always intuitive. This guide walks you through the current method for creating your link, troubleshooting common issues, and best practices for using it effectively.

**Why Your Google Review Link Matters:**

- It's the most recognized review platform for local businesses
- It directly impacts your local SEO ranking
- It provides social proof that influences purchase decisions
- A simple, memorable link increases click-through rates

---

## Understanding Google Review Links

### What Is a Google Review Link?

A Google review link is a direct URL that takes customers straight to your Google Business Profile's review submission page. Instead of requiring customers to search for your business, find your listing, and navigate to the review section, a single click or scan sends them exactly where they need to go.

### Why You Need a Custom Short Link

**Long Google Links:**
```
https://www.google.com/maps/search/?api=1&query=Duffy%27s+Barbershop+San+Diego&query_place_id=ChIJOwg_06VPwokRAFoidxcP8NU
```

**Shortened Review Link:**
```
g.page/san-diego-barbershop
```

Short links are easier to include in:
- SMS messages (character limits)
- Printed materials
- Business cards
- Email signatures
- QR codes

### Benefits of a Branded Short Link

| Benefit | Impact |
|---------|--------|
| Professional appearance | Customers trust short, branded links |
| Easy to remember | Customers can type it manually |
| Trackable | Monitor link clicks and performance |
| Consistent | Works across all platforms and materials |
| Portable | Move businesses without changing the link |

---

## Method 1: Direct Google Business Profile Link

### Step-by-Step Instructions

**Step 1: Sign In to Google Business Profile**

1. Go to business.google.com
2. Sign in with the Google account associated with your business
3. Select the business you manage (if you have multiple locations)

**Step 2: Access Your Business Profile**

1. Click on "Info" in the left menu
2. Look for your business name at the top
3. Your Business Profile should be verified (if not, complete verification first)

**Step 3: Find Your Review Link**

1. Scroll down to find the "Get more reviews" section
2. Click on the link icon or "Get reviews" button
3. Google will generate a shareable link for your reviews

**Step 4: Copy Your Link**

1. Click the "Copy link" button
2. Save the link somewhere safe
3. Test it by pasting in your browser

### Finding Your Link Manually (Alternative Method)

If the automated link isn't available, you can construct it:

```
https://www.google.com/maps/place/[PLACE_ID]
```

Or search for your business and extract the place ID from the URL.

---

## Method 2: Using Google Short Links (g.page)

### What Is g.page?

Google offers a free URL shortening service specifically for Google Business Profile links. This creates a clean, branded short link that's easy to share.

### How to Create a g.page Link

**Step 1: Access the g.page Service**

1. Go to business.google.com/services/review-link
2. Sign in with your business Google account
3. Select your business from the list

**Step 2: Generate Your Short Link**

1. Enter your desired short link name
2. Check availability (if taken, try variations)
3. Review the terms of service
4. Click "Create"

**Step 3: Test Your New Link**

1. Visit the short link you created
2. Confirm it directs to your review page
3. Verify your business name appears correctly

**Step 4: Copy and Use Your Link**

1. Copy the new short link
2. Add it to your templates, signatures, and materials
3. Monitor performance if tracking is available

### g.page Best Practices

| Practice | Why It Matters |
|----------|----------------|
| Use your business name | Makes link recognizable |
| Keep it short | Easy to type and remember |
| Test thoroughly | Verify it works across devices |
| Update materials | Replace old links with new one |
| Monitor the link | Ensure it remains active |

---

## Method 3: Third-Party Link Management

### When to Use Third-Party Services

Consider third-party link management when:

- You want detailed click analytics
- You need to change destinations without reprinting
- You're running multiple campaigns with different links
- You want A/B testing capabilities

### Recommended Services

| Service | Features | Cost |
|---------|----------|------|
| Bitly | Basic tracking, branded domains | Free tier, Premium from $29/month |
| Rebrandly | Full analytics, campaign tracking | Free tier, Premium from $29/month |
| Pretty Links | WordPress integration | Free, Premium from $99/year |
| Short.io | Custom domains, team collaboration | Free tier, Premium from $29/month |

### Setting Up Third-Party Tracking

**Step 1: Choose and Set Up Your Service**

1. Create account with preferred service
2. Connect your custom domain (recommended for branding)
3. Create account specifically for your business

**Step 2: Create Your Review Link**

1. Create new link
2. Paste your Google Business Profile review URL
3. Customize the slug (e.g., "yourbusiness-review")
4. Enable tracking features

**Step 3: Implement UTM Parameters**

Add UTM parameters to track which campaigns generate reviews:

```
https://yourbusiness-review.com?utm_source=sms&utm_medium=text&utm_campaign=may2026
```

**UTM Parameter Guide:**
- `utm_source`: Where the link appears (sms, email, qr, in-person)
- `utm_medium`: Channel type (text, card, poster)
- `utm_campaign`: Time period or specific campaign name

**Step 4: Monitor and Optimize**

1. Review click data weekly
2. Identify best-performing channels
3. Adjust strategy based on data

---

## Creating Your Complete Review Link System

### Step 1: Primary Link Creation

Create your main Google review link using Method 1 or Method 2. This is your primary link for all marketing materials.

### Step 2: Secondary Tracking Links

Create additional links for tracking purposes:

| Link | Purpose | UTM Parameters |
|------|---------|----------------|
| Primary | All general marketing | - |
| SMS Link | Text message campaigns | utm_source=sms |
| Email Link | Email newsletter campaigns | utm_source=email |
| QR Link | Physical QR code placements | utm_source=qr |
| Staff Link | In-person requests | utm_source=inperson |

### Step 3: Documentation

Create a reference document for internal use:

```
╔══════════════════════════════════════════════════════════╗
║              REVIEW LINKS QUICK REFERENCE                ║
╠══════════════════════════════════════════════════════════╣
║                                                          ║
║  PRIMARY GOOGLE REVIEW LINK:                             ║
║  https://g.page/[yourbusiness]/review                    ║
║                                                          ║
║  TRACKING LINKS:                                          ║
║  SMS: https://yoursite.com/r/sms                          ║
║  Email: https://yoursite.com/r/email                     ║
║  QR: https://yoursite.com/r/qr                           ║
║  In-Person: https://yoursite.com/r/person                ║
║                                                          ║
║  LAST UPDATED: [DATE]                                     ║
║  MANAGED BY: [NAME/EMAIL]                                ║
║                                                          ║
║  NOTE: Always use primary link unless tracking is needed ║
╚══════════════════════════════════════════════════════════╝
```

---

## Troubleshooting Common Issues

### Issue: Link Shows Wrong Business

**Symptoms:**
- Review page shows a different business name
- Address or phone number doesn't match yours

**Solutions:**
1. Verify your Google Business Profile is claimed and verified
2. Check that your listing information is complete and accurate
3. Try creating the link again through your Business Profile
4. Report listing discrepancies to Google

### Issue: Link Not Working on Mobile

**Symptoms:**
- Link works on desktop but fails on phone
- Redirects to generic Google page instead of review form

**Solutions:**
1. Test on multiple devices (iPhone, Android)
2. Ensure link includes mobile-friendly parameters
3. Consider using the maps app URL format
4. Create separate mobile-optimized links

### Issue: Business Not Found When Link Clicked

**Symptoms:**
- Google search confirms business exists but link fails
- Error message: "We're sorry, the page you requested was not found"

**Solutions:**
1. Verify your business is still listed and active
2. Check if Google suspended your listing (common for address issues)
3. Re-verify your Business Profile if necessary
4. Try recreating the link from scratch

### Issue: Review Form Doesn't Appear

**Symptoms:**
- Link opens Google but doesn't show review form
- User prompted to write a review but form doesn't load

**Solutions:**
1. This is often a temporary Google issue—try again later
2. Clear browser cache and cookies
3. Try in incognito/private browsing mode
4. Use the alternative method: search for business directly, then click "Write a review"

### Issue: Link Too Long for SMS

**Symptoms:**
- Character count too high for single SMS
- URL gets split across multiple messages

**Solutions:**
1. Always use shortened links for SMS
2. Use a URL shortener with character tracking
3. Test the link sends in a single message
4. Consider character limits when writing SMS copy

---

## Link Testing Checklist

### Desktop Testing

- [ ] Link opens in Chrome
- [ ] Link opens in Firefox
- [ ] Link opens in Safari
- [ ] Link opens in Edge
- [ ] Correct business profile appears
- [ ] Review form is accessible
- [ ] Star rating selector works
- [ ] Text box for review accepts input

### Mobile Testing

- [ ] Link opens on iPhone Safari
- [ ] Link opens on iPhone Chrome
- [ ] Link opens on Android Chrome
- [ ] Link opens on Android Samsung browser
- [ ] Review form is mobile-responsive
- [ ] Text input works on mobile keyboard
- [ ] Submit button is accessible
- [ ] Confirmation appears after submission

### QR Code Testing

- [ ] QR code scans correctly
- [ ] Link works from QR scan
- [ ] Works with iPhone camera
- [ ] Works with Android camera
- [ ] Works with third-party QR scanner apps
- [ ] Print quality is high enough for scanning

### Email Testing

- [ ] Link is clickable in email clients
- [ ] Gmail renders link correctly
- [ ] Outlook renders link correctly
- [ ] Apple Mail renders link correctly
- [ ] Link works when tapped in email app
- [ ] Link works when clicked in desktop email

---

## Best Practices for Link Usage

### In SMS Messages

```
Good: "Thanks for visiting! Rate us here: g.page/yourbusiness"
Better: "Thanks [NAME]! Share your experience: g.page/yourbusiness"
Best: "Hi [NAME], loved having you today! Quick review? g.page/yourbusiness"
```

### In Email Signatures

```
[Your Name]
[Business Name]
[Phone] | [Email]
★★★★★ Rate us on Google: g.page/yourbusiness
```

### On Business Cards

```
[Name] | [Title]
[Phone] | [Email]
★★★★★ Review us: g.page/yourbusiness
```

### On Receipts and Invoices

```
Thank you for your business!
If you loved your experience, we'd appreciate a review:
g.page/yourbusiness
```

### In Staff Scripts

```
"If you had a great experience, you can leave us a quick review here: g.page/yourbusiness"
```

---

## Link Maintenance

### Regular Checks

| Frequency | Check | Action |
|-----------|-------|--------|
| Weekly | Test link works | Report any issues immediately |
| Monthly | Check business listing | Ensure info is current |
| Quarterly | Review analytics | Adjust strategy based on data |
| Annually | Update materials | Replace any outdated links |
| As needed | Re-verify listing | Complete if verification expires |

### What to Do If Your Link Breaks

1. **Diagnose the issue** — Is it Google, your shortened link, or your tracking service?

2. **Check Google Business Profile** — Is your listing still active and verified?

3. **Recreate the link** — Use the methods above to create a new link

4. **Update all materials** — Replace old links everywhere they appear

5. **Notify stakeholders** — Update team, update any shared documents

---

## Related Documents

- **SMS Scripts:** See `02_SMS_SCRIPTS.md` for text-based review requests
- **Email Templates:** See `03_EMAIL_TEMPLATES.md` for email review requests
- **QR Code Guide:** See `04_QR_CODE_GUIDE.md` for QR code implementation
- **Tracking Sheet:** See `08_REVIEW_TRACKING_SHEET.md` for monitoring link performance
- **Staff Checklist:** See `05_STAFF_CHECKLIST.md` for team training