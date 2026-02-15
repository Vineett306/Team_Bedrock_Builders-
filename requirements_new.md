# ScamShield - Requirements Document

## Project Overview
ScamShield is a comprehensive fraud prevention platform that creates a "social immune system" against online scams by combining AI detection, social media intelligence, and community verification to protect users across all digital channels.

## Problem Statement
Online scams spread rapidly through social media and messaging apps, with users unable to distinguish fake links from real ones. Existing tools react after damage is done, and scam warnings are too technical for most people. Scammers exploit urgency, authority, emotion, and loneliness to defraud victims.

## Solution
A 3-stage protection system:
1. **Detect at Origin** - AI flags suspicious content the moment it appears
2. **Track Spread** - Monitor scam propagation patterns across platforms
3. **Protect in Real-Time** - Instant warnings with simple explanations before users click

---

## Functional Requirements

### FR1: Multi-Channel Scam Detection
**Priority:** High  
**Description:** System must scan and analyze multiple communication channels for scam content

#### FR1.1: URL/Link Scanner
- Analyze domain age, registration details, and SSL certificates
- Detect look-alike URLs (typosquatting, homograph attacks)
- Identify fake login forms and credential capture attempts
- Scan for malicious redirects and JavaScript injections
- Check against known scam domain databases

#### FR1.2: Phone Call Analysis
- Caller ID verification and validation
- Spoofing detection for masked numbers
- Known scammer number database lookup
- Call pattern analysis for robocalls
- Integration with telecom provider APIs

#### FR1.3: SMS/Message Scanning
- Phishing language pattern detection using NLP
- Urgency and manipulation tactic identification
- Sender verification and validation
- Link extraction and analysis from messages
- OTP/UPI scam pattern detection

#### FR1.4: Email Security
- Email header analysis and sender authentication
- DMARC, SPF, DKIM verification
- Attachment scanning for malware
- Phishing template detection
- Domain reputation checking

#### FR1.5: QR Code Verification
- QR code destination URL extraction
- Pre-scan verification before user action
- Malicious QR code pattern detection
- Visual similarity check with legitimate codes

### FR2: Social Media Intelligence
**Priority:** High  
**Description:** Continuously monitor social platforms to detect emerging scam patterns

#### FR2.1: Platform Monitoring
- Scrape public posts from Twitter, Facebook, Instagram
- Monitor WhatsApp forward patterns (via user reports)
- Track viral scam content spread
- Identify scammer account networks
- Real-time trend analysis

#### FR2.2: Pattern Learning
- Machine learning models to identify new scam variants
- Behavioral analysis of scam propagation
- Automatic classification of scam types
- Early warning system for emerging threats

### FR3: Live Scam Feed (Hyperlocal Intelligence)
**Priority:** High  
**Description:** Provide users with real-time awareness of scams in their geographic area

#### FR3.1: Geographic Scam Tracking
- GPS-based location services
- City/neighborhood-level scam mapping
- Scam heatmap visualization
- Radius-based alert filtering (1km, 5km, 10km options)

#### FR3.2: Feed Features
- Real-time scam reports from local users
- Trending scams in user's area
- Community verification votes (upvote/downvote)
- Filter by scam type (calls, links, impersonation, investment)
- "Near Miss" stories from local users
- Number of users protected from each scam

#### FR3.3: Multi-Location Monitoring
- Follow multiple locations (home, work, family)
- Alerts for locations where family/friends live
- Location-based notification preferences

### FR4: AI-Powered Analysis Engine
**Priority:** High  
**Description:** Use AI/ML to analyze content for scam indicators

#### FR4.1: Natural Language Processing
- Sentiment analysis for urgency detection
- Entity recognition (banks, government agencies)
- Intent classification (request money, verify account, claim prize)
- Multi-language support (Hindi, English, Tamil, Telugu, Bengali, Marathi, etc.)

#### FR4.2: Behavioral Pattern Detection
- Identify manipulation tactics (urgency, authority, fear, greed)
- Social engineering pattern recognition
- Anomaly detection in user communication patterns
- Risk scoring algorithm (0-100 scale)

#### FR4.3: Computer Vision
- Screenshot authenticity verification
- Deepfake detection in images/videos
- Logo and branding verification
- OCR for text extraction from images

### FR5: Community Verification System
**Priority:** Medium  
**Description:** Crowdsourced scam verification with quality controls

#### FR5.1: User Reporting
- One-tap report from WhatsApp/SMS/Email
- Screenshot upload capability
- Detailed report form with categories
- Anonymous submission option
- Evidence attachment (images, call recordings)

#### FR5.2: Reputation System
- User trust score based on verified reports
- Weighted voting (higher trust = more weight)
- Gamification (badges, leaderboards)
- Moderator roles for high-reputation users
- Report quality feedback loop

#### FR5.3: Verification Process
- AI pre-screening of reports
- Community voting mechanism
- Cross-validation with multiple sources
- Expert moderator review for edge cases
- Status: Pending, Verified, False Positive, Needs Review

### FR6: Real-Time Protection & Alerts
**Priority:** High  
**Description:** Provide immediate warnings to users before they interact with scams

#### FR6.1: Alert System
- Color-coded risk levels:
  - **Green:** Verified safe
  - **Yellow:** Proceed with caution (specific warnings provided)
  - **Red:** High risk - blocked with explanation
- Push notifications with customizable settings
- In-app alerts and banners
- Browser extension warnings
- SMS alert option for high-risk threats

#### FR6.2: Alert Content
- Simple, non-technical explanation of the threat
- Specific reasons why content is flagged
- Actionable advice ("Do not click", "Verify with bank directly")
- Similar scam examples
- Report option if user disagrees

#### FR6.3: Family Notifications
- Optional alerts to designated family members
- Parent/guardian monitoring for minors
- Elderly user protection mode
- Trusted contact whitelist

### FR7: Scam Education Hub
**Priority:** Medium  
**Description:** Educate users to recognize and avoid scams

#### FR7.1: Interactive Scam Simulator
- Practice identifying scams in safe environment
- Real-world scenario simulations
- Progressive difficulty levels
- Immediate feedback and explanations
- Completion certificates

#### FR7.2: Educational Content
- Weekly scam digest with latest tactics
- Video tutorials on scam recognition
- Infographics and visual guides
- Case studies of real scams
- Quiz-based learning modules

#### FR7.3: Personalized Risk Profile
- Assessment quiz to identify vulnerabilities
- Customized education recommendations
- Risk score by category (phishing, romance, investment, etc.)
- Progress tracking over time

### FR8: Scam Recovery Assistant
**Priority:** Medium  
**Description:** Help victims take immediate action after being scammed

#### FR8.1: Immediate Response Guide
- Step-by-step action checklist
- Time-sensitive actions highlighted (freeze account, block card)
- Contact information for banks, police, cybercrime cell
- Evidence collection guidance
- Screenshot/documentation templates

#### FR8.2: Report Filing Assistance
- Pre-filled complaint forms
- Cybercrime portal integration
- FIR filing guidance
- Timeline tracking for reports
- Legal resource links

#### FR8.3: Support Resources
- Helpline numbers (national/state cybercrime)
- Bank fraud departments contact info
- Legal aid references
- Emotional support resources
- Community support groups

### FR9: Personal Security Dashboard
**Priority:** Medium  
**Description:** Centralized view of user's security status

#### FR9.1: Activity Tracking
- Real-time threat feed
- Scams avoided (with explanations)
- Links/calls/messages scanned count
- Security score (0-100)
- Improvement tips and recommendations

#### FR9.2: Configuration
- Trusted contacts whitelist
- Blocked numbers/domains list
- Notification preferences
- Privacy settings
- Data export options

#### FR9.3: Analytics
- Weekly/monthly security reports
- Scam exposure trends
- Most common threats in user's area
- Comparison with regional averages

### FR10: User Account & Authentication
**Priority:** High  
**Description:** Secure user management and authentication

#### FR10.1: Registration & Login
- Email/phone-based registration
- OTP verification
- Social login options (Google, Facebook)
- Biometric authentication support
- Password recovery

#### FR10.2: Profile Management
- Personal information
- Location preferences
- Family member linking
- Communication preferences
- Privacy controls

---

## Non-Functional Requirements

### NFR1: Performance
- **Response Time:** Scam scan results within 2 seconds
- **Throughput:** Support 1 billion+ scans per day
- **Scalability:** Auto-scale to handle 500 million concurrent users
- **Real-time Feed:** Updates within 5 seconds of new scam report
- **API Latency:** p95 < 500ms, p99 < 1000ms

### NFR2: Availability & Reliability
- **Uptime:** 99.9% availability (max 8.76 hours downtime/year)
- **Disaster Recovery:** RPO < 1 hour, RTO < 4 hours
- **Data Redundancy:** Multi-region replication
- **Graceful Degradation:** Core scanning functions even if feed is down

### NFR3: Security
- **Data Encryption:** AES-256 for data at rest, TLS 1.3 for data in transit
- **Authentication:** Multi-factor authentication support
- **Privacy:** Zero-knowledge architecture for sensitive user data
- **Compliance:** GDPR, DPDPA (India) compliant
- **Audit Logging:** All admin actions and data access logged
- **API Security:** Rate limiting, API key rotation, DDoS protection

### NFR4: Usability
- **Accessibility:** WCAG 2.1 Level AA compliance
- **Multi-language:** Support for 10+ Indian languages
- **Offline Mode:** Basic scanning with cached threat database
- **Simple UI:** Maximum 3 taps to report a scam
- **Elder-friendly:** Large text, voice alerts, simplified interface option

### NFR5: Maintainability
- **Code Quality:** 80%+ test coverage
- **Documentation:** Comprehensive API documentation, architecture diagrams
- **Monitoring:** Real-time dashboards, alerting for anomalies
- **Logging:** Structured logs with correlation IDs
- **CI/CD:** Automated testing and deployment pipelines

### NFR6: Compatibility
- **Mobile Platforms:** iOS 14+, Android 8.0+
- **Browsers:** Chrome, Firefox, Safari, Edge (latest 2 versions)
- **Browser Extension:** Chrome, Firefox, Edge
- **API Versioning:** Backward compatible for 2 major versions

### NFR7: Data Management
- **Data Retention:** User reports retained for 2 years, scam database indefinitely
- **Backup:** Daily automated backups with 30-day retention
- **Data Privacy:** Personal data anonymized for ML training
- **User Data Deletion:** Complete data deletion within 30 days of request

---

## Integration Requirements

### INT1: Social Media APIs
- Twitter API v2 for tweet monitoring
- Facebook Graph API for public post scraping
- Instagram Graph API
- Reddit API for subreddit monitoring

### INT2: Telecom Providers
- Integration with Jio, Airtel, Vi for caller ID verification
- TRAI DND registry API
- Spam number reporting integration

### INT3: Financial Institutions
- Bank fraud alert APIs (HDFC, ICICI, SBI, Axis)
- UPI transaction verification
- Payment gateway integration (PhonePe, Paytm, Google Pay)

### INT4: Government Systems
- Cybercrime portal API integration
- Police FIR filing systems
- National Cyber Crime Reporting Portal

### INT5: Third-party Security Services
- VirusTotal API for URL/file scanning
- WHOIS API for domain information
- SSL certificate verification services
- IP reputation databases

---

## User Stories

### US1: New User Onboarding
**As a** new user  
**I want to** quickly set up scam protection  
**So that** I can be protected within 5 minutes of installing the app

**Acceptance Criteria:**
- Registration completes in under 2 minutes
- Location permission requested with clear explanation
- Optional tutorial on key features
- First scam scan available immediately after setup

### US2: Link Scanning
**As a** WhatsApp user  
**I want to** check if a link is a scam before clicking  
**So that** I don't fall victim to phishing attacks

**Acceptance Criteria:**
- Copy link → Open ScamShield → Instant scan result
- Color-coded result (Green/Yellow/Red)
- Clear explanation of why it's flagged
- Option to report if disagreement

### US3: Local Scam Awareness
**As a** Bangalore resident  
**I want to** see what scams are active in my area  
**So that** I can be aware and protect myself and family

**Acceptance Criteria:**
- Feed shows scams within 10km by default
- Filter by distance (1km, 5km, 10km, city-wide)
- Sort by trending, recent, most reported
- Share button to warn friends/family

### US4: Scam Reporting
**As a** user who received a scam call  
**I want to** report it easily  
**So that** others in my area can be warned

**Acceptance Criteria:**
- One-tap report from notification
- Capture call details automatically
- Optional screenshot/recording upload
- Confirmation of submission within 5 seconds

### US5: Family Protection
**As a** concerned child  
**I want to** protect my elderly parents from scams  
**So that** they don't lose money to fraud

**Acceptance Criteria:**
- Link parent's account to mine
- Receive alerts when parents encounter high-risk scams
- Access parent's security dashboard
- Whitelist trusted contacts for parents

### US6: Post-Scam Recovery
**As a** scam victim  
**I want to** know what to do immediately  
**So that** I can minimize damage and report the crime

**Acceptance Criteria:**
- Guided step-by-step recovery checklist
- Direct links to bank/police contacts
- Pre-filled complaint forms
- Evidence collection guidance

---

## API Requirements

### API1: Scan API
**Endpoint:** `POST /api/v1/scan`  
**Description:** Analyze content for scam indicators

**Request:**
```json
{
  "type": "url|phone|message|email|qr",
  "content": "string",
  "context": {
    "location": {"lat": 12.9716, "lon": 77.5946},
    "timestamp": "2026-02-15T10:30:00Z"
  }
}
```

**Response:**
```json
{
  "scan_id": "uuid",
  "risk_level": "safe|caution|danger",
  "risk_score": 85,
  "verdict": "Phishing attempt detected",
  "reasons": [
    "Domain registered 2 days ago",
    "Imitates HDFC Bank official site",
    "Requests sensitive information"
  ],
  "similar_scams": 47,
  "recommendations": ["Do not click", "Report to bank"]
}
```

### API2: Report Scam API
**Endpoint:** `POST /api/v1/report`  
**Description:** Submit a scam report

**Request:**
```json
{
  "scam_type": "call|link|message|email|other",
  "content": "string",
  "evidence": ["base64_image1", "base64_image2"],
  "location": {"lat": 12.9716, "lon": 77.5946},
  "description": "Received fake bank call"
}
```

**Response:**
```json
{
  "report_id": "uuid",
  "status": "pending_verification",
  "estimated_verification_time": "2 hours",
  "contribution_points": 10
}
```

### API3: Feed API
**Endpoint:** `GET /api/v1/feed`  
**Description:** Get hyperlocal scam feed

**Query Parameters:**
- `lat`: Latitude
- `lon`: Longitude
- `radius`: Radius in km (default: 10)
- `type`: Filter by scam type
- `sort`: trending|recent|verified
- `limit`: Number of results (default: 20)

**Response:**
```json
{
  "scams": [
    {
      "id": "uuid",
      "type": "phishing_link",
      "title": "Fake Zerodha investment links",
      "description": "WhatsApp messages with malicious links",
      "reports": 47,
      "verified": true,
      "distance": "2.3 km",
      "first_seen": "2026-02-14T15:20:00Z",
      "users_protected": 200
    }
  ],
  "total": 150,
  "page": 1
}
```

---

## Success Metrics

### User Adoption
- 1 million users in first 6 months
- 100,000 daily active users
- 70% user retention after 30 days

### Protection Effectiveness
- 10,000+ scams detected per day
- 95% accuracy in scam detection (precision)
- <1% false positive rate
- Average user avoids 3 scams per month

### Community Engagement
- 1,000+ user reports per day
- 80% of reports verified within 24 hours
- 10,000+ community verifications per day

### Business Impact
- 5 B2B partnerships in first year
- $100M+ in fraud losses prevented
- 50% reduction in scam-related complaints for partner banks

---

## Constraints & Assumptions

### Technical Constraints
- Must use AWS infrastructure
- Real-time scanning latency must be under 2 seconds
- Mobile app size under 50MB
- API rate limits: 1000 requests/hour per user

### Business Constraints
- Free tier for individual users
- Premium features for families (₹99/month)
- B2B licensing for enterprises
- No selling of user data

### Assumptions
- Users will report scams voluntarily
- 20% of users will enable location services
- Social media APIs will remain accessible
- Banks/telecoms willing to integrate
- Sufficient AWS credits for initial development

---

## Out of Scope (Phase 1)

- Cryptocurrency scam detection
- International scam tracking (focus on India only)
- Legal case management
- Insurance claim filing
- Direct integration with law enforcement databases
- Real-time call blocking (Phase 2)
- Voice deepfake detection (Phase 2)
- Blockchain-based scam registry (Phase 3)
