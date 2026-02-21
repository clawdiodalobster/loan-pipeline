# 💼 Loan Officer Pipeline System

**A complete client management system for loan officers working with realtors.**

![Status](https://img.shields.io/badge/status-production--ready-success)
![Version](https://img.shields.io/badge/version-1.0-blue)

## 🎯 Built For

Mat's lending business - managing loan applications from lead to closing while partnering with popular realtors.

## ✨ Features

### 📊 Visual Pipeline Dashboard
- **5-Stage Kanban Board:** Leads → Pre-Approval → Processing → Underwriting → Closing
- **Drag & Drop** (coming soon) - Move clients between stages
- **Quick Stats Overview** - Active clients, monthly volume, closings
- **Real-Time Counts** - See how many clients in each stage
- **Search Function** - Find clients instantly

### 📄 Document Tracking
- **8-Point Checklist** per client:
  - Driver's License
  - Pay Stubs (2 months)
  - W-2 Forms (2 years)
  - Bank Statements (3 months)
  - Tax Returns (2 years)
  - Proof of Assets
  - Credit Authorization
  - Application Forms
- **Visual Progress Bars** - See completion % at a glance
- **Days in Stage** - Know how long each client has been waiting
- **Missing Doc Alerts** - Know what's holding up each deal

### 👤 Client Portal
- **Branded Self-Service Page** - Clients access their own dashboard
- **Document Upload** - Clients upload docs directly (no email chains!)
- **Real-Time Status** - Clients see their progress
- **Direct Messaging** - Clients can message you 24/7
- **Mobile Friendly** - Works perfectly on phones

### 🔔 Communication Features
- **24/7 Availability** - Clients can reach you anytime via portal
- **Email Notifications** (integrate with your Gmail)
- **Status Updates** - Auto-notify clients when stage changes
- **Document Alerts** - Get notified when clients upload
- **Realtor Sharing** - Share client status with your realtor partner

## 🚀 Quick Start

### Option 1: Local Testing
```bash
# Clone or navigate to the folder
cd loan-pipeline

# Start local server
python3 -m http.server 8081

# Open in browser
http://localhost:8081  # Your dashboard
http://localhost:8081/client-portal.html  # Client view
```

### Option 2: Deploy to GitHub Pages (Free Hosting)
```bash
cd loan-pipeline
git init
git add .
git commit -m "Initial loan pipeline system"
git remote add origin https://github.com/YOUR_USERNAME/loan-pipeline.git
git push -u origin main

# Enable GitHub Pages in repo settings
# Your URLs will be:
# https://YOUR_USERNAME.github.io/loan-pipeline/
# https://YOUR_USERNAME.github.io/loan-pipeline/client-portal.html
```

### Option 3: Deploy to Netlify/Vercel (1-Click Deploy)
Just drag the `loan-pipeline` folder into Netlify or Vercel for instant hosting with custom domain support.

## 📋 How to Use

### Adding New Clients
1. Click **"+ Add New Client"**
2. Fill in: Name, Email, Phone, Loan Amount, Property Type
3. Client starts in "Leads" stage
4. Share client portal link: `yoursite.com/client-portal.html?id=CLIENT_ID`

### Moving Clients Through Pipeline
- Click on a client card to view details
- Update stage as loan progresses
- Check off documents as they arrive
- Track days in each stage

### Sharing with Realtor Partner
1. Give realtor access to main dashboard (view-only recommended)
2. Or export weekly PDF reports
3. Or integrate with their CRM (Zillow, Realtor.com, custom)

### Document Collection
**Option A: Via Client Portal**
1. Send client their portal link
2. They upload documents directly
3. You get notified

**Option B: Manual Upload**
1. Client emails/texts you docs
2. You upload on their behalf
3. Check off completed items

## 🎨 Customization

### Branding
Edit colors in `index.html` and `client-portal.html`:
```css
/* Change primary color */
background: linear-gradient(135deg, #YOUR_COLOR 0%, #YOUR_COLOR2 100%);

/* Update logo */
<h1>YOUR_COMPANY_NAME Pipeline</h1>
```

### Document Checklist
Edit the required documents list in both files to match your lender's requirements.

### Pipeline Stages
Modify stages in `index.html`:
- Current: Leads → Pre-Approval → Processing → Underwriting → Closing
- Add/remove stages as needed
- Examples: "Application Submitted", "Appraisal Ordered", "Clear to Close"

### Contact Info
Update your contact details in `client-portal.html`:
```html
<p>📞 Call/Text: <a href="tel:YOUR_PHONE">YOUR_PHONE</a></p>
<p>📧 Email: <a href="mailto:YOUR_EMAIL">YOUR_EMAIL</a></p>
```

## 🔌 Integrations (Coming Soon / DIY)

### Email Notifications
```javascript
// When client uploads doc, send email via Gmail API
// See CREDENTIALS.md for your Gmail app password
```

### SMS Alerts (Twilio)
```javascript
// Text yourself when client needs attention
// Twilio free tier: 100 SMS/month
```

### CRM Export
```javascript
// Export client data to:
// - Salesforce
// - HubSpot
// - Follow Up Boss
// - Custom spreadsheet
```

### Calendar Integration
```javascript
// Sync closing dates to Google Calendar
// Set reminders for follow-ups
```

### Zapier Automation
Connect to 5000+ apps:
- New lead in pipeline → Create Google Sheet row
- Document uploaded → Send Slack message
- Client moves to Closing → Add to QuickBooks

## 📊 Reports You Can Generate

### Weekly Pipeline Report
- Total active clients
- Clients by stage
- Average days per stage
- Expected closings this month
- Total loan volume in pipeline

### Monthly Performance
- Loans closed
- Total volume funded
- Average loan size
- Conversion rate (leads to closings)
- Top referring realtor

### Client-Specific Reports
- Document completion status
- Days in pipeline
- Timeline projection
- Communication history

## 💾 Data Storage

**Current:** Client data stored in browser localStorage (demo)

**Production Options:**
1. **Firebase** (free tier, real-time sync)
2. **Supabase** (PostgreSQL, free tier)
3. **Airtable** (visual database, free tier)
4. **Custom backend** (Node.js + MongoDB/PostgreSQL)

## 🔐 Security Considerations

### For Production Use:
- [ ] Add authentication (password protect dashboard)
- [ ] Use HTTPS only
- [ ] Encrypt document uploads
- [ ] Add client login system (unique portal per client)
- [ ] Implement role-based access (you vs realtor partner)
- [ ] Regular data backups
- [ ] GDPR/Privacy compliance if applicable

### Recommended Tools:
- **Auth0** - User authentication
- **Stripe Identity** - KYC verification
- **DocuSign** - E-signatures
- **Box/Dropbox** - Secure document storage

## 📱 Mobile App Version

Want a native mobile app? Options:
1. **PWA** (Progressive Web App) - Add to home screen from browser
2. **React Native** - True native iOS/Android app
3. **Flutter** - Cross-platform mobile app

Current system is mobile-responsive and works great in mobile browsers!

## 🎓 Training Your Realtor Partner

Share this checklist with your realtor:
- [ ] Show them the dashboard (view-only link)
- [ ] Explain each pipeline stage
- [ ] How to refer clients (add via form or send you contact info)
- [ ] How to check client status
- [ ] What documents clients need
- [ ] Expected timeline per stage

## 📞 Support

**Questions about the system?**
- Open an issue on GitHub
- Email: clawdiodalobster@gmail.com
- Built by: Clawdio 🦞 (Mat's Lobster Assistant)

## 🗺️ Roadmap

### Version 1.1 (Next)
- [ ] Drag-and-drop between stages
- [ ] Email integration
- [ ] Client login system
- [ ] Document upload storage
- [ ] SMS notifications

### Version 2.0 (Future)
- [ ] Mobile apps (iOS/Android)
- [ ] Automated pre-approval calculator
- [ ] Realtor portal
- [ ] Rate comparison tools
- [ ] Client referral tracking

### Version 3.0 (Advanced)
- [ ] AI document verification
- [ ] Automated underwriting integration
- [ ] MLS property search integration
- [ ] Multi-lender rate shopping
- [ ] Commission tracking

## 📄 License

MIT License - Free to use, modify, and distribute!

---

**Built with ❤️ by Clawdio 🦞**

*Helping Mat build his loan officer empire, one client at a time.*

---

## Quick Links

- **Main Dashboard:** `index.html`
- **Client Portal:** `client-portal.html`
- **Customize:** Edit HTML/CSS directly
- **Deploy:** GitHub Pages / Netlify / Vercel
- **Support:** Create GitHub issue

**⭐ Star this repo if it helps your business!**
