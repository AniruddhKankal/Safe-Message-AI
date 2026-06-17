# SafeMessage AI – Scam & Fake News Detector

## Overview

SafeMessage AI is a browser-based scam, phishing, and fake-news detection tool designed to help users identify suspicious messages, URLs, WhatsApp forwards, SMS messages, and online fraud attempts.

The application analyzes user-submitted text and links using rule-based AI heuristics, risk scoring, keyword detection, URL pattern analysis, and scam indicators commonly found in phishing and financial fraud campaigns.

## Features

### User Features

- Analyze suspicious messages and links
- Scam probability scoring (0–100%)
- Risk classification:
  - Safe
  - Suspicious
  - Scam
- Highlight suspicious words and phrases
- URL pattern detection
- Hindi and Hinglish scam phrase detection
- Voice input using browser speech recognition
- Privacy mode toggle
- Detailed safety recommendations
- Interactive visual risk indicators

### Admin Features

- Secure admin login
- Dashboard analytics
- Total scan statistics
- Scam/Suspicious/Safe distribution charts
- Recent scan history
- Risk trend visualization
- Scan database management

## Screenshots

Recommended screenshots:

- Home page
- Message analysis page
- Scam detection result
- Admin login
- Admin dashboard analytics

---

## Technology Stack

### Frontend

- HTML5
- CSS3
- JavaScript (Vanilla JS)

### UI Frameworks

- Tailwind CSS
- Font Awesome

### Visualization

- Chart.js

### Browser APIs

- Local Storage API
- Speech Recognition API
- Intersection Observer API

---

## Project Structure

```text
SafeMessage-AI/
│
├── index.html
├── assets/
│   ├── images/
│   ├── icons/
│   └── screenshots/
│
├── css/
│   └── styles.css
│
├── js/
│   ├── detector.js
│   ├── dashboard.js
│   ├── auth.js
│   └── app.js
│
└── README.md
```

---

## Scam Detection Engine

The detection engine evaluates messages using multiple signals.

### High-Risk Indicators

- OTP requests
- KYC update messages
- Lottery winnings
- Prize claims
- UPI scams
- Account suspension threats
- Fake refunds
- Cryptocurrency rewards
- Urgent action requests

### Medium-Risk Indicators

- Free offers
- Cashback promotions
- Work-from-home opportunities
- Viral forwards
- Fake government schemes
- Suspicious job offers

### URL Analysis

The system detects:

- URL shorteners
- Suspicious domains
- Fake login pages
- Brand impersonation
- Suspicious TLDs
- IP-based URLs
- HTTP (non-secure) links

### Hindi & Hinglish Scam Detection

Examples:

- "OTP share karo"
- "Link par click karo"
- "Aap jeet gaye"
- "KYC update karo"

---

## Installation

### Option 1: Run Locally

1. Clone the repository

```bash
git clone https://github.com/yourusername/safemessage-ai.git
```

2. Navigate to the project directory

```bash
cd safemessage-ai
```

3. Open the project

```bash
open index.html
```

or simply double-click the HTML file.

---

### Option 2: Host on a Web Server

Deploy using:

- GitHub Pages
- Netlify
- Vercel
- Firebase Hosting
- AWS S3 Static Website Hosting

---

## Usage

### Message Analysis

1. Open the application.
2. Paste a suspicious message.
3. Click **Analyze Now**.
4. Review:
   - Risk score
   - Scam probability
   - Detection reasons
   - Recommended actions

### URL Analysis

1. Switch to the **Link** tab.
2. Paste a URL.
3. Click **Analyze Now**.
4. Review the generated report.

### Voice Input

1. Click the microphone icon.
2. Speak the message.
3. Wait for transcription.
4. Analyze the generated text.

---

## Admin Access

### Login

Enter the configured administrator credentials to access analytics and scan records.

### Dashboard Metrics

- Total scans
- Scam detections
- Suspicious detections
- Safe detections
- Risk distribution
- Scan trends
- Recent scan activity

---

## Data Storage

The application uses browser Local Storage for:

- Authentication tokens
- Scan history
- Dashboard analytics

No external database is required.

### Stored Data

```javascript
safemsg_scans
safemsg_auth
```

---

## Privacy Mode

Privacy Mode allows users to control whether scans are stored for analytics purposes.

When enabled:

- Messages remain private
- No server-side storage
- Local processing only

---

## Risk Classification

| Score Range | Classification |
|------------|---------------|
| 0 – 20 | Safe |
| 21 – 50 | Suspicious |
| 51 – 100 | Scam |

---

## Charts & Analytics

### Risk Distribution

Displays:

- Scam messages
- Suspicious messages
- Safe messages

### Weekly Activity

Shows:

- Daily scam detections
- Daily safe scans
- Scan volume trends

---

## Accessibility Features

- Keyboard shortcuts
- Responsive design
- Mobile optimization
- Speech recognition
- Visual status indicators
- Reduced-motion support

---

## Browser Compatibility

| Browser | Supported |
|----------|------------|
| Chrome | ✅ |
| Edge | ✅ |
| Firefox | ✅ |
| Safari | ✅ |
| Brave | ✅ |

### Voice Input

Best supported on:

- Google Chrome
- Microsoft Edge

---

## Future Improvements

- Machine learning classification
- Real-time URL reputation lookup
- Government scam database integration
- Multi-language support
- Email phishing analysis
- WhatsApp integration
- User reporting system
- Dark/light theme switching
- Cloud analytics dashboard

---

## Security Considerations

This project provides heuristic-based detection and should not be considered a replacement for:

- Antivirus software
- Enterprise security tools
- Official fraud verification channels

Users should always verify information from official sources.

---

## Troubleshooting

### Voice Input Not Working

- Use Chrome or Edge
- Allow microphone permissions
- Ensure HTTPS is enabled

### Charts Not Displaying

Verify internet access to:

- Chart.js CDN
- Tailwind CSS CDN

### Admin Login Fails

- Verify configured credentials
- Clear browser Local Storage if necessary

---

## Dependencies

### External Libraries

```html
Tailwind CSS
Chart.js
Font Awesome
Google Fonts
```

---

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature/new-feature
```

3. Commit changes

```bash
git commit -m "Add new feature"
```

4. Push branch

```bash
git push origin feature/new-feature
```

5. Open a Pull Request

---


---

## Disclaimer

SafeMessage AI is intended for educational and awareness purposes. Detection results are based on predefined rules and heuristics and may produce false positives or false negatives. Always verify sensitive requests through official channels.
