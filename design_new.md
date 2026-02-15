# ScamShield - Design Document

## Executive Summary
ScamShield is a cloud-native fraud prevention platform built on AWS that combines AI-powered detection, social media intelligence, and community verification to protect users from online scams across multiple communication channels.

---

## Table of Contents
1. [System Architecture](#system-architecture)
2. [Component Design](#component-design)
3. [Data Models](#data-models)
4. [API Design](#api-design)
5. [AWS Services Architecture](#aws-services-architecture)
6. [Security Design](#security-design)
7. [Scalability & Performance](#scalability--performance)
8. [User Interface Design](#user-interface-design)
9. [AI/ML Pipeline](#aiml-pipeline)
10. [Deployment Architecture](#deployment-architecture)

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Mobile App   │  │   Browser    │  │  Web Portal  │          │
│  │ (React Native)│  │  Extension   │  │   (React)    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         API GATEWAY                              │
│              (AWS API Gateway + CloudFront)                      │
│         Authentication │ Rate Limiting │ Routing                │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  SCAN        │    │  FEED        │    │  REPORT      │
│  SERVICE     │    │  SERVICE     │    │  SERVICE     │
│ (Lambda)     │    │ (Lambda)     │    │ (Lambda)     │
└──────────────┘    └──────────────┘    └──────────────┘
        │                     │                     │
        ▼                     ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                      AI/ML PROCESSING LAYER                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │ AWS Bedrock │  │ SageMaker   │  │ Rekognition │            │
│  │  (Claude)   │  │  (Custom ML)│  │   (Vision)  │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  DynamoDB    │    │ ElastiCache  │    │     S3       │
│  (Scam DB)   │    │  (Feed Cache)│    │  (Evidence)  │
└──────────────┘    └──────────────┘    └──────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    INTEGRATION LAYER                             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐           │
│  │ Social  │  │ Telecom │  │  Banks  │  │   Govt  │           │
│  │ Media   │  │   APIs  │  │   APIs  │  │   APIs  │           │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘           │
└─────────────────────────────────────────────────────────────────┘
```

### Architecture Layers

#### 1. Client Layer
- **Mobile App (React Native):** Cross-platform iOS/Android app
- **Browser Extension:** Chrome, Firefox, Edge extension for real-time link scanning
- **Web Portal:** React-based dashboard for analytics and management

#### 2. API Gateway Layer
- **AWS API Gateway:** RESTful API endpoints
- **Amazon CloudFront:** CDN for global low-latency access
- **AWS WAF:** Web Application Firewall for DDoS protection
- **Cognito:** User authentication and authorization

#### 3. Service Layer (Serverless)
- **Scan Service:** URL/content analysis and risk scoring
- **Feed Service:** Hyperlocal scam feed generation
- **Report Service:** User scam submission processing
- **Notification Service:** Multi-channel alert delivery
- **Analytics Service:** Dashboard metrics and insights

#### 4. AI/ML Processing Layer
- **AWS Bedrock (Claude):** NLP for message analysis, phishing detection
- **Amazon SageMaker:** Custom ML models for behavioral analysis
- **Amazon Rekognition:** Image/video analysis, deepfake detection
- **Amazon Comprehend:** Sentiment analysis, entity extraction

#### 5. Data Layer
- **DynamoDB:** Scam database, user data, reports
- **ElastiCache (Redis):** Real-time feed caching, session management
- **Amazon S3:** Evidence storage, backups, ML training data
- **Amazon RDS (PostgreSQL):** Analytical queries, reporting

#### 6. Integration Layer
- **EventBridge:** Event-driven integrations
- **SQS:** Asynchronous message processing
- **SNS:** Multi-channel notifications
- **Step Functions:** Orchestration of complex workflows

---

## Component Design

### 1. Scan Engine

**Purpose:** Analyze URLs, messages, calls, emails for scam indicators

**Components:**
```
┌─────────────────────────────────────────────┐
│            Scan Engine                       │
│  ┌───────────────────────────────────────┐  │
│  │  Content Router                       │  │
│  │  (Determines scan type)               │  │
│  └───────────────────────────────────────┘  │
│              │                               │
│    ┌─────────┼─────────────────┐            │
│    ▼         ▼         ▼        ▼            │
│  ┌────┐  ┌────┐  ┌────┐  ┌────┐            │
│  │URL │  │SMS │  │Call│  │Email│            │
│  │Scan│  │Scan│  │Scan│  │Scan│            │
│  └────┘  └────┘  └────┘  └────┘            │
│    │         │         │        │            │
│    └─────────┴─────────┴────────┘            │
│              ▼                               │
│  ┌───────────────────────────────────────┐  │
│  │    Risk Scoring Engine                │  │
│  │  - Domain Analysis                    │  │
│  │  - NLP Analysis (Bedrock)             │  │
│  │  - Behavioral Patterns (SageMaker)    │  │
│  │  - Community Votes                    │  │
│  └───────────────────────────────────────┘  │
│              ▼                               │
│  ┌───────────────────────────────────────┐  │
│  │    Verdict Generator                  │  │
│  │  - Safe (0-30)                        │  │
│  │  - Caution (31-70)                    │  │
│  │  - Danger (71-100)                    │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

**Algorithm: Risk Scoring**
```python
def calculate_risk_score(content, content_type):
    """
    Calculate risk score (0-100) for given content
    """
    score = 0
    weights = {
        'domain_age': 20,
        'nlp_analysis': 30,
        'pattern_match': 25,
        'community_votes': 15,
        'known_scam': 10
    }
    
    # Domain age check (URLs only)
    if content_type == 'url':
        domain_age_days = get_domain_age(content)
        if domain_age_days < 30:
            score += weights['domain_age']
        elif domain_age_days < 180:
            score += weights['domain_age'] * 0.5
    
    # NLP analysis using Bedrock
    nlp_result = analyze_with_bedrock(content)
    score += nlp_result.threat_score * weights['nlp_analysis']
    
    # Pattern matching
    pattern_score = check_known_patterns(content)
    score += pattern_score * weights['pattern_match']
    
    # Community votes
    if has_community_reports(content):
        vote_ratio = get_negative_vote_ratio(content)
        score += vote_ratio * weights['community_votes']
    
    # Known scam database
    if is_in_scam_database(content):
        score += weights['known_scam']
    
    return min(score, 100)
```

### 2. Social Media Intelligence Engine

**Purpose:** Monitor social platforms for emerging scam patterns

**Architecture:**
```
┌─────────────────────────────────────────────┐
│     Social Media Intelligence Engine        │
│  ┌───────────────────────────────────────┐  │
│  │  Platform Scrapers (EventBridge)      │  │
│  │  - Twitter API v2                     │  │
│  │  - Facebook Graph API                 │  │
│  │  - Reddit API                         │  │
│  │  - User-submitted WhatsApp forwards   │  │
│  └───────────────────────────────────────┘  │
│              ▼                               │
│  ┌───────────────────────────────────────┐  │
│  │  Content Processor (Lambda)           │  │
│  │  - Deduplicate posts                  │  │
│  │  - Extract links/numbers              │  │
│  │  - Normalize text                     │  │
│  └───────────────────────────────────────┘  │
│              ▼                               │
│  ┌───────────────────────────────────────┐  │
│  │  AI Analyzer (Bedrock + SageMaker)    │  │
│  │  - Classify scam type                 │  │
│  │  - Extract scam characteristics       │  │
│  │  - Detect new patterns                │  │
│  └───────────────────────────────────────┘  │
│              ▼                               │
│  ┌───────────────────────────────────────┐  │
│  │  Scam Database Updater                │  │
│  │  - Add new scam signatures            │  │
│  │  - Update ML models                   │  │
│  │  - Trigger alerts                     │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

**Data Flow:**
1. EventBridge triggers scraper every 5 minutes
2. Scraper fetches recent posts mentioning scam keywords
3. Lambda processes and normalizes content
4. Bedrock classifies and extracts patterns
5. SageMaker model detects anomalies
6. New scams added to DynamoDB
7. Feed service notified via SNS

### 3. Hyperlocal Feed Service

**Purpose:** Provide real-time scam feed filtered by location

**Components:**
```
┌─────────────────────────────────────────────┐
│         Hyperlocal Feed Service              │
│  ┌───────────────────────────────────────┐  │
│  │  Location Service                     │  │
│  │  - User location (GPS)                │  │
│  │  - Geo-hashing for efficient queries │  │
│  └───────────────────────────────────────┘  │
│              ▼                               │
│  ┌───────────────────────────────────────┐  │
│  │  Feed Generator                       │  │
│  │  - Query scams by geohash             │  │
│  │  - Filter by radius (1/5/10km)        │  │
│  │  - Sort by trending/recent            │  │
│  └───────────────────────────────────────┘  │
│              ▼                               │
│  ┌───────────────────────────────────────┐  │
│  │  Cache Layer (ElastiCache)            │  │
│  │  - Cache feeds by location            │  │
│  │  - TTL: 5 minutes                     │  │
│  │  - Invalidate on new reports          │  │
│  └───────────────────────────────────────┘  │
│              ▼                               │
│  ┌───────────────────────────────────────┐  │
│  │  Personalization Engine               │  │
│  │  - User preferences                   │  │
│  │  - Historical interactions            │  │
│  │  - Multi-location tracking            │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

**Geohash Implementation:**
```python
import geohash2

def get_nearby_scams(lat, lon, radius_km):
    """
    Get scams within radius using geohash
    """
    # Calculate geohash precision based on radius
    precision = calculate_precision(radius_km)
    
    # Get geohash for user location
    user_geohash = geohash2.encode(lat, lon, precision=precision)
    
    # Get neighboring geohashes
    neighbors = geohash2.neighbors(user_geohash)
    all_hashes = [user_geohash] + neighbors
    
    # Query DynamoDB with geohash prefix
    scams = []
    for gh in all_hashes:
        results = dynamodb.query(
            IndexName='geohash-index',
            KeyConditionExpression='geohash = :gh',
            ExpressionAttributeValues={':gh': gh}
        )
        scams.extend(results['Items'])
    
    # Filter by exact distance
    filtered = filter_by_distance(scams, lat, lon, radius_km)
    
    return sorted(filtered, key=lambda x: x['timestamp'], reverse=True)
```

### 4. Community Verification System

**Purpose:** Crowdsource scam verification with quality controls

**Workflow:**
```
User Report → Pre-screening → Community Voting → Verification
     │              │               │                  │
     ▼              ▼               ▼                  ▼
 Submit      AI Check        Vote Weight      Update Status
Evidence    (Bedrock)       (Reputation)     Add to Database
```

**Reputation Algorithm:**
```python
class ReputationSystem:
    def __init__(self):
        self.base_weight = 1.0
        self.max_weight = 5.0
    
    def calculate_user_weight(self, user_id):
        """
        Calculate voting weight based on user reputation
        """
        stats = get_user_stats(user_id)
        
        # Factors: accuracy, volume, consistency
        accuracy = stats['verified_reports'] / max(stats['total_reports'], 1)
        volume_bonus = min(stats['total_reports'] / 100, 1.0)
        consistency = stats['days_active'] / 365
        
        weight = self.base_weight + (
            accuracy * 2.0 +
            volume_bonus * 1.0 +
            consistency * 1.0
        )
        
        return min(weight, self.max_weight)
    
    def verify_report(self, report_id):
        """
        Verify report based on weighted community votes
        """
        votes = get_report_votes(report_id)
        
        weighted_confirm = 0
        weighted_reject = 0
        
        for vote in votes:
            weight = self.calculate_user_weight(vote['user_id'])
            if vote['verdict'] == 'scam':
                weighted_confirm += weight
            else:
                weighted_reject += weight
        
        total_weight = weighted_confirm + weighted_reject
        confidence = weighted_confirm / total_weight if total_weight > 0 else 0
        
        if confidence > 0.7 and weighted_confirm > 5:
            return 'verified_scam'
        elif confidence < 0.3 and weighted_reject > 5:
            return 'false_positive'
        else:
            return 'needs_review'
```

---

## Data Models

### DynamoDB Tables

#### 1. Scams Table
```
Table: scams
Partition Key: scam_id (String)
Sort Key: timestamp (Number)

Attributes:
- scam_id: UUID
- scam_type: call|link|message|email|qr
- content: String (URL, phone number, message text)
- content_hash: SHA256 (for deduplication)
- risk_score: Number (0-100)
- verification_status: pending|verified|false_positive
- location: {lat: Number, lon: Number}
- geohash: String (for location queries)
- first_reported: ISO timestamp
- last_reported: ISO timestamp
- report_count: Number
- users_protected: Number
- evidence_urls: [S3 URLs]
- ai_analysis: {
    threat_type: String,
    confidence: Number,
    reasons: [String]
  }
- community_votes: {
    confirm: Number,
    reject: Number,
    weighted_confidence: Number
  }

GSI:
1. geohash-timestamp-index
   - PK: geohash
   - SK: timestamp
   
2. content_hash-index
   - PK: content_hash
   - (For deduplication)
```

#### 2. Users Table
```
Table: users
Partition Key: user_id (String)

Attributes:
- user_id: UUID
- email: String
- phone: String
- name: String
- location: {lat: Number, lon: Number}
- geohash: String
- preferred_language: String
- notification_preferences: {
    push: Boolean,
    sms: Boolean,
    email: Boolean
  }
- reputation_score: Number
- stats: {
    scans_performed: Number,
    scams_reported: Number,
    scams_avoided: Number,
    reports_verified: Number,
    reports_rejected: Number
  }
- trusted_contacts: [user_ids]
- monitored_locations: [{name, lat, lon, geohash}]
- created_at: ISO timestamp
- last_active: ISO timestamp
```

#### 3. Reports Table
```
Table: reports
Partition Key: report_id (String)
Sort Key: timestamp (Number)

Attributes:
- report_id: UUID
- scam_id: String (FK to scams)
- reporter_user_id: String
- report_type: initial|vote|update
- verdict: scam|safe|unsure
- evidence: {
    screenshots: [S3 URLs],
    description: String,
    metadata: Object
  }
- location: {lat, lon}
- geohash: String
- verification_votes: [{user_id, vote, weight, timestamp}]
- status: pending|verified|rejected
- timestamp: ISO timestamp

GSI:
1. scam_id-timestamp-index
   - PK: scam_id
   - SK: timestamp
   
2. user_id-timestamp-index
   - PK: reporter_user_id
   - SK: timestamp
```

#### 4. Scan History Table
```
Table: scan_history
Partition Key: user_id (String)
Sort Key: timestamp (Number)

Attributes:
- scan_id: UUID
- user_id: String
- scan_type: url|phone|message|email|qr
- content: String
- content_hash: SHA256
- risk_score: Number
- verdict: safe|caution|danger
- reasons: [String]
- scam_id: String (if matched to known scam)
- timestamp: ISO timestamp
- ttl: Number (30 days retention)
```

### ElastiCache (Redis) Schema

**Feed Cache:**
```
Key: feed:{geohash}:{radius}:{sort}
Value: JSON array of scam objects
TTL: 300 seconds (5 minutes)

Example:
feed:tdr1y:10:trending → [{scam1}, {scam2}, ...]
```

**User Session:**
```
Key: session:{user_id}
Value: JSON object
TTL: 86400 seconds (24 hours)

Fields:
- location: {lat, lon}
- preferences: Object
- recent_scans: [scan_ids]
```

**Rate Limiting:**
```
Key: ratelimit:{user_id}:{endpoint}
Value: Request count
TTL: 3600 seconds (1 hour)
```

---

## API Design

### REST API Endpoints

#### 1. Scan API

**POST /api/v1/scan**

Request:
```json
{
  "type": "url",
  "content": "https://suspicious-site.com/login",
  "context": {
    "location": {"lat": 12.9716, "lon": 77.5946},
    "source": "whatsapp",
    "timestamp": "2026-02-15T10:30:00Z"
  }
}
```

Response (200 OK):
```json
{
  "scan_id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": "2026-02-15T10:30:01Z",
  "verdict": {
    "risk_level": "danger",
    "risk_score": 85,
    "label": "Phishing Attempt"
  },
  "analysis": {
    "reasons": [
      "Domain registered 2 days ago",
      "Imitates HDFC Bank official site",
      "Requests sensitive banking credentials",
      "No SSL certificate verification"
    ],
    "threat_type": "credential_theft",
    "ai_confidence": 0.92
  },
  "context": {
    "similar_scams": 47,
    "users_protected": 200,
    "first_seen": "2026-02-13T08:15:00Z",
    "local_reports": 12
  },
  "recommendations": [
    "Do not click or enter any information",
    "Report to HDFC Bank immediately",
    "Block and delete the message"
  ],
  "scam_id": "123e4567-e89b-12d3-a456-426614174000"
}
```

#### 2. Feed API

**GET /api/v1/feed**

Query Parameters:
- `lat`: Latitude (required)
- `lon`: Longitude (required)
- `radius`: Radius in km (default: 10)
- `type`: Filter by scam type (optional)
- `sort`: trending|recent|verified (default: trending)
- `limit`: Results per page (default: 20, max: 100)
- `offset`: Pagination offset

Response (200 OK):
```json
{
  "location": {
    "lat": 12.9716,
    "lon": 77.5946,
    "radius_km": 10
  },
  "scams": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "type": "phishing_link",
      "title": "Fake Zerodha investment links spreading via WhatsApp",
      "description": "Malicious links promising guaranteed returns",
      "risk_score": 92,
      "verification_status": "verified",
      "stats": {
        "reports": 47,
        "users_protected": 200,
        "local_reports": 12
      },
      "location": {
        "distance_km": 2.3,
        "area": "Koramangala, Bangalore"
      },
      "timeline": {
        "first_seen": "2026-02-14T15:20:00Z",
        "last_reported": "2026-02-15T10:25:00Z",
        "trending_since": "2026-02-14T18:00:00Z"
      },
      "preview": {
        "content": "Invest in Zerodha IPO - Guaranteed 300% returns...",
        "evidence_count": 8
      }
    }
  ],
  "metadata": {
    "total_results": 150,
    "page": 1,
    "has_more": true
  }
}
```

#### 3. Report API

**POST /api/v1/reports**

Request:
```json
{
  "scam_type": "phishing_call",
  "content": "+919876543210",
  "description": "Claimed to be from SBI and asked for CVV",
  "evidence": {
    "screenshots": ["base64_encoded_image"],
    "call_duration": 45,
    "caller_id_spoofed": true
  },
  "location": {
    "lat": 12.9716,
    "lon": 77.5946
  },
  "timestamp": "2026-02-15T10:30:00Z"
}
```

Response (201 Created):
```json
{
  "report_id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "pending_verification",
  "estimated_verification_time_hours": 2,
  "contribution": {
    "points_earned": 10,
    "reputation_impact": "+0.05"
  },
  "next_steps": [
    "Community members will verify your report",
    "You'll be notified when verification is complete",
    "Others in your area are now warned"
  ],
  "thank_you_message": "Thank you for protecting your community!"
}
```

---

## AWS Services Architecture

### Service Mapping

```
┌─────────────────────────────────────────────────────────┐
│                   AWS SERVICES USED                      │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  COMPUTE:                                               │
│  • Lambda (Scan, Feed, Report services)                 │
│  • Fargate (Social media scrapers)                      │
│  • Step Functions (Workflow orchestration)              │
│                                                          │
│  AI/ML:                                                 │
│  • Bedrock (Claude for NLP)                             │
│  • SageMaker (Custom ML models)                         │
│  • Rekognition (Image/video analysis)                   │
│  • Comprehend (Sentiment analysis)                      │
│                                                          │
│  DATA:                                                  │
│  • DynamoDB (NoSQL database)                            │
│  • RDS PostgreSQL (Analytics)                           │
│  • ElastiCache Redis (Caching)                          │
│  • S3 (Object storage)                                  │
│  • Timestream (Time-series data)                        │
│                                                          │
│  INTEGRATION:                                           │
│  • API Gateway (REST APIs)                              │
│  • EventBridge (Event routing)                          │
│  • SQS (Message queuing)                                │
│  • SNS (Notifications)                                  │
│  • AppSync (GraphQL)                                    │
│                                                          │
│  SECURITY:                                              │
│  • Cognito (Authentication)                             │
│  • WAF (DDoS protection)                                │
│  • Secrets Manager (Credentials)                        │
│  • KMS (Encryption)                                     │
│                                                          │
│  NETWORKING:                                            │
│  • CloudFront (CDN)                                     │
│  • Route 53 (DNS)                                       │
│  • VPC (Network isolation)                              │
│                                                          │
│  MONITORING:                                            │
│  • CloudWatch (Metrics, Logs, Alarms)                   │
│  • X-Ray (Distributed tracing)                          │
│  • CloudTrail (Audit logs)                              │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### Lambda Functions

#### Scan Lambda
```python
# scan_lambda.py

import json
import boto3
from typing import Dict

bedrock = boto3.client('bedrock-runtime')
dynamodb = boto3.resource('dynamodb')

def lambda_handler(event, context):
    """
    Main handler for scan requests
    """
    body = json.loads(event['body'])
    scan_type = body['type']
    content = body['content']
    
    # Route to appropriate scanner
    if scan_type == 'url':
        result = scan_url(content)
    elif scan_type == 'phone':
        result = scan_phone(content)
    elif scan_type == 'message':
        result = scan_message(content)
    else:
        return error_response(400, 'Invalid scan type')
    
    # Store scan history
    save_scan_history(event['requestContext']['authorizer'], result)
    
    return success_response(result)

def scan_url(url: str) -> Dict:
    """
    Scan URL for scam indicators
    """
    risk_score = 0
    reasons = []
    
    # Check domain age
    domain_age = get_domain_age(url)
    if domain_age < 30:
        risk_score += 20
        reasons.append(f"Domain registered {domain_age} days ago")
    
    # NLP analysis with Bedrock
    prompt = f"""Analyze this URL for phishing indicators: {url}
    
    Provide:
    1. Threat assessment (safe/suspicious/dangerous)
    2. Specific red flags
    3. Confidence score (0-1)
    
    Format: JSON"""
    
    response = bedrock.invoke_model(
        modelId='anthropic.claude-3-sonnet-20240229-v1:0',
        body=json.dumps({
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 500,
            "messages": [{"role": "user", "content": prompt}]
        })
    )
    
    ai_result = json.loads(response['body'].read())
    ai_analysis = json.loads(ai_result['content'][0]['text'])
    
    risk_score += ai_analysis['confidence'] * 30
    reasons.extend(ai_analysis['red_flags'])
    
    # Check against known scam database
    if is_known_scam(url):
        risk_score += 40
        reasons.append("Matches known scam signature")
    
    # Determine verdict
    if risk_score < 30:
        verdict = 'safe'
    elif risk_score < 70:
        verdict = 'caution'
    else:
        verdict = 'danger'
    
    return {
        'risk_score': min(risk_score, 100),
        'verdict': verdict,
        'reasons': reasons,
        'ai_analysis': ai_analysis
    }
```

#### Feed Lambda
```python
# feed_lambda.py

import json
import boto3
import geohash2
from typing import List, Dict

dynamodb = boto3.resource('dynamodb')
redis = boto3.client('elasticache')

def lambda_handler(event, context):
    """
    Generate hyperlocal scam feed
    """
    params = event['queryStringParameters']
    lat = float(params['lat'])
    lon = float(params['lon'])
    radius_km = int(params.get('radius', 10))
    sort = params.get('sort', 'trending')
    
    # Check cache first
    cache_key = f"feed:{lat}:{lon}:{radius_km}:{sort}"
    cached = get_from_cache(cache_key)
    if cached:
        return success_response(cached)
    
    # Get nearby scams
    scams = get_nearby_scams(lat, lon, radius_km)
    
    # Sort based on preference
    if sort == 'trending':
        scams = sort_by_trending(scams)
    elif sort == 'recent':
        scams = sort_by_timestamp(scams)
    elif sort == 'verified':
        scams = filter_verified(scams)
    
    # Enrich with context
    enriched = enrich_scam_data(scams, lat, lon)
    
    # Cache result
    set_cache(cache_key, enriched, ttl=300)
    
    return success_response(enriched)

def get_nearby_scams(lat: float, lon: float, radius_km: int) -> List[Dict]:
    """
    Query scams using geohash
    """
    precision = calculate_geohash_precision(radius_km)
    user_geohash = geohash2.encode(lat, lon, precision=precision)
    neighbors = geohash2.neighbors(user_geohash)
    
    table = dynamodb.Table('scams')
    scams = []
    
    for gh in [user_geohash] + neighbors:
        response = table.query(
            IndexName='geohash-timestamp-index',
            KeyConditionExpression='geohash = :gh',
            ExpressionAttributeValues={':gh': gh}
        )
        scams.extend(response['Items'])
    
    # Filter by exact distance
    return [s for s in scams if calculate_distance(
        lat, lon, s['location']['lat'], s['location']['lon']
    ) <= radius_km]
```

---

## Security Design

### Authentication Flow

```
┌──────────────┐
│    User      │
└──────┬───────┘
       │ 1. Login Request
       ▼
┌──────────────────────────────┐
│   Amazon Cognito             │
│  - User Pool                 │
│  - OAuth 2.0                 │
│  - MFA Support               │
└──────┬───────────────────────┘
       │ 2. JWT Token
       ▼
┌──────────────────────────────┐
│   API Gateway                │
│  - Cognito Authorizer        │
│  - Token Validation          │
└──────┬───────────────────────┘
       │ 3. Authorized Request
       ▼
┌──────────────────────────────┐
│   Lambda Function            │
│  - Business Logic            │
└──────────────────────────────┘
```

### Data Encryption

**At Rest:**
- DynamoDB: Server-side encryption with KMS
- S3: AES-256 encryption
- RDS: Encrypted storage with KMS
- Secrets Manager: Automatic rotation

**In Transit:**
- TLS 1.3 for all API calls
- Certificate pinning in mobile app
- VPC endpoints for internal communication

### API Security

**Rate Limiting:**
```python
# Per-user rate limits
LIMITS = {
    'scan': 1000,      # requests per hour
    'feed': 500,       # requests per hour
    'report': 100      # requests per hour
}

def check_rate_limit(user_id: str, endpoint: str) -> bool:
    """
    Check if user has exceeded rate limit
    """
    key = f"ratelimit:{user_id}:{endpoint}"
    current = redis.get(key) or 0
    
    if int(current) >= LIMITS[endpoint]:
        return False
    
    redis.incr(key)
    redis.expire(key, 3600)  # 1 hour
    return True
```

**Input Validation:**
```python
from pydantic import BaseModel, validator

class ScanRequest(BaseModel):
    type: str
    content: str
    
    @validator('type')
    def validate_type(cls, v):
        allowed = ['url', 'phone', 'message', 'email', 'qr']
        if v not in allowed:
            raise ValueError(f'Invalid type. Must be one of {allowed}')
        return v
    
    @validator('content')
    def validate_content(cls, v):
        if len(v) > 10000:
            raise ValueError('Content too long')
        return v
```

---

## Scalability & Performance

### Auto-Scaling Configuration

**Lambda Concurrency:**
```yaml
functions:
  scan:
    reservedConcurrency: 1000
    provisionedConcurrency: 100
  
  feed:
    reservedConcurrency: 500
    provisionedConcurrency: 50
  
  report:
    reservedConcurrency: 200
    provisionedConcurrency: 20
```

**DynamoDB Capacity:**
```yaml
tables:
  scams:
    billingMode: PAY_PER_REQUEST  # On-demand scaling
    ttl: timestamp                # Auto-delete old data
    
  scan_history:
    billingMode: PAY_PER_REQUEST
    ttl: 2592000                  # 30 days
```

**ElastiCache:**
```yaml
cluster:
  nodeType: cache.r6g.large
  numCacheNodes: 3
  autoScaling:
    minCapacity: 3
    maxCapacity: 10
    targetCPU: 70%
```

### Performance Optimization

**Caching Strategy:**
```
Layer 1: ElastiCache (5 min TTL)
  └─ Feed queries, user sessions
  
Layer 2: CloudFront (1 hour TTL)
  └─ Static assets, API responses
  
Layer 3: DynamoDB DAX (optional)
  └─ High-frequency reads
```

**Database Optimization:**
```sql
-- RDS indexes for analytics
CREATE INDEX idx_scams_geohash_timestamp 
ON scams(geohash, timestamp DESC);

CREATE INDEX idx_scams_risk_score 
ON scams(risk_score DESC) 
WHERE verification_status = 'verified';

-- Partitioning for time-series data
CREATE TABLE scan_history_2026_02 
PARTITION OF scan_history
FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
```

---

## User Interface Design

### Mobile App Screens

#### 1. Home Screen
```
┌────────────────────────────────┐
│  ☰  ScamShield        🔔  👤  │
├────────────────────────────────┤
│                                │
│  🛡️  Protection Status         │
│  ┌──────────────────────────┐ │
│  │  ✅ Protected             │ │
│  │  47 scams blocked today  │ │
│  └──────────────────────────┘ │
│                                │
│  📍 Active in Your Area        │
│  ┌──────────────────────────┐ │
│  │  ⚠️  Fake Zerodha links   │ │
│  │  📍 2.3 km away           │ │
│  │  🔴 47 reports            │ │
│  └──────────────────────────┘ │
│  ┌──────────────────────────┐ │
│  │  🔴 SBI phishing calls    │ │
│  │  📍 5.1 km away           │ │
│  │  🔴 31 reports            │ │
│  └──────────────────────────┘ │
│                                │
│  🔍 Quick Scan                 │
│  [    Paste link/number    ] 🔎│
│                                │
└────────────────────────────────┘
```

#### 2. Scan Result Screen
```
┌────────────────────────────────┐
│  ←  Scan Result                │
├────────────────────────────────┤
│                                │
│       🔴 HIGH RISK             │
│                                │
│  This appears to be a          │
│  phishing attempt              │
│                                │
│  ⚠️ Why it's flagged:          │
│  • Domain created 2 days ago   │
│  • Mimics HDFC Bank site       │
│  • Requests banking details    │
│  • No valid SSL certificate    │
│                                │
│  📊 Community Data:            │
│  • 47 users reported this      │
│  • 200 users protected         │
│  • First seen: Feb 14          │
│                                │
│  ✅ What to do:                │
│  • Do NOT click or open        │
│  • Delete the message          │
│  • Report to HDFC if received  │
│                                │
│  [  Block & Report  ]          │
│  [  Share Warning   ]          │
│                                │
└────────────────────────────────┘
```

### Design System

**Colors:**
- Primary: #1E88E5 (Blue)
- Success/Safe: #43A047 (Green)
- Caution: #FFA726 (Orange)
- Danger: #E53935 (Red)
- Background: #FAFAFA
- Text: #212121

**Typography:**
- Headers: Inter Bold, 20-24px
- Body: Inter Regular, 14-16px
- Captions: Inter Regular, 12px

**Components:**
- Cards: 8px border radius, elevation 2
- Buttons: 4px border radius, 48px height
- Input fields: 4px border radius, 56px height

---

## AI/ML Pipeline

### Training Pipeline

```
┌─────────────────────────────────────────────┐
│          ML Training Pipeline                │
│  ┌───────────────────────────────────────┐  │
│  │  Data Collection                      │  │
│  │  - Historical scam reports            │  │
│  │  - User feedback (TP/FP)              │  │
│  │  - Social media posts                 │  │
│  └───────────────┬───────────────────────┘  │
│                  ▼                           │
│  ┌───────────────────────────────────────┐  │
│  │  Data Preprocessing (Lambda)          │  │
│  │  - Clean and normalize                │  │
│  │  - Feature extraction                 │  │
│  │  - Label verification                 │  │
│  └───────────────┬───────────────────────┘  │
│                  ▼                           │
│  ┌───────────────────────────────────────┐  │
│  │  Feature Engineering (SageMaker)      │  │
│  │  - TF-IDF for text                    │  │
│  │  - Domain features                    │  │
│  │  - Temporal features                  │  │
│  └───────────────┬───────────────────────┘  │
│                  ▼                           │
│  ┌───────────────────────────────────────┐  │
│  │  Model Training (SageMaker)           │  │
│  │  - XGBoost for classification         │  │
│  │  - LSTM for pattern detection         │  │
│  │  - Ensemble methods                   │  │
│  └───────────────┬───────────────────────┘  │
│                  ▼                           │
│  ┌───────────────────────────────────────┐  │
│  │  Model Evaluation                     │  │
│  │  - Precision/Recall metrics           │  │
│  │  - A/B testing                        │  │
│  │  - Bias detection                     │  │
│  └───────────────┬───────────────────────┘  │
│                  ▼                           │
│  ┌───────────────────────────────────────┐  │
│  │  Model Deployment                     │  │
│  │  - SageMaker Endpoint                 │  │
│  │  - Auto-scaling                       │  │
│  │  - Monitoring                         │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

### Model Performance Targets

```yaml
Scam Classification:
  precision: >= 0.95  # Minimize false positives
  recall: >= 0.90     # Catch most scams
  f1_score: >= 0.92
  
Pattern Detection:
  new_scam_detection_rate: >= 0.80
  detection_latency: < 6 hours
  
Sentiment Analysis:
  urgency_detection: >= 0.85
  manipulation_detection: >= 0.88
```

---

## Deployment Architecture

### Multi-Region Setup

```
┌────────────────────────────────────────────────┐
│              Global Infrastructure              │
│                                                 │
│  ┌─────────────────┐    ┌─────────────────┐   │
│  │   Region: Mumbai │    │  Region: Delhi  │   │
│  │   (Primary)      │◄──►│  (DR/Failover)  │   │
│  └─────────────────┘    └─────────────────┘   │
│           │                      │              │
│           ▼                      ▼              │
│  ┌─────────────────┐    ┌─────────────────┐   │
│  │  DynamoDB Global │    │  S3 Replication │   │
│  │     Table        │    │                 │   │
│  └─────────────────┘    └─────────────────┘   │
│                                                 │
│  Route 53 Health Checks + Failover             │
└────────────────────────────────────────────────┘
```

### CI/CD Pipeline

```
┌─────────────────────────────────────────────┐
│              CI/CD Pipeline                  │
│  ┌───────────────────────────────────────┐  │
│  │  1. Code Commit (GitHub)              │  │
│  └───────────────┬───────────────────────┘  │
│                  ▼                           │
│  ┌───────────────────────────────────────┐  │
│  │  2. Build (CodeBuild)                 │  │
│  │  - Run tests                          │  │
│  │  - Lint code                          │  │
│  │  - Build containers                   │  │
│  └───────────────┬───────────────────────┘  │
│                  ▼                           │
│  ┌───────────────────────────────────────┐  │
│  │  3. Deploy to Dev (CodeDeploy)        │  │
│  │  - Lambda functions                   │  │
│  │  - Infrastructure as Code             │  │
│  └───────────────┬───────────────────────┘  │
│                  ▼                           │
│  ┌───────────────────────────────────────┐  │
│  │  4. Integration Tests                 │  │
│  │  - API tests                          │  │
│  │  - E2E tests                          │  │
│  └───────────────┬───────────────────────┘  │
│                  ▼                           │
│  ┌───────────────────────────────────────┐  │
│  │  5. Deploy to Staging                 │  │
│  │  - Manual approval                    │  │
│  └───────────────┬───────────────────────┘  │
│                  ▼                           │
│  ┌───────────────────────────────────────┐  │
│  │  6. Deploy to Production              │  │
│  │  - Blue/Green deployment              │  │
│  │  - Canary release                     │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

### Infrastructure as Code

**Terraform Configuration:**
```hcl
# main.tf

terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

# DynamoDB Tables
resource "aws_dynamodb_table" "scams" {
  name           = "scams"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "scam_id"
  range_key      = "timestamp"

  attribute {
    name = "scam_id"
    type = "S"
  }

  attribute {
    name = "timestamp"
    type = "N"
  }

  attribute {
    name = "geohash"
    type = "S"
  }

  global_secondary_index {
    name            = "geohash-timestamp-index"
    hash_key        = "geohash"
    range_key       = "timestamp"
    projection_type = "ALL"
  }

  ttl {
    attribute_name = "ttl"
    enabled        = true
  }

  tags = {
    Environment = var.environment
    Project     = "ScamShield"
  }
}

# Lambda Functions
resource "aws_lambda_function" "scan" {
  filename      = "scan_lambda.zip"
  function_name = "scamshield-scan"
  role          = aws_iam_role.lambda_exec.arn
  handler       = "scan_lambda.lambda_handler"
  runtime       = "python3.11"
  timeout       = 30
  memory_size   = 512

  environment {
    variables = {
      DYNAMODB_TABLE = aws_dynamodb_table.scams.name
      BEDROCK_MODEL  = "anthropic.claude-3-sonnet-20240229-v1:0"
    }
  }
}

# API Gateway
resource "aws_apigatewayv2_api" "main" {
  name          = "scamshield-api"
  protocol_type = "HTTP"

  cors_configuration {
    allow_origins = ["*"]
    allow_methods = ["GET", "POST", "PUT", "DELETE"]
    allow_headers = ["*"]
  }
}
```

---

## Monitoring & Observability

### CloudWatch Dashboards

**Key Metrics:**
```yaml
Performance Metrics:
  - API Latency (p50, p95, p99)
  - Lambda Duration
  - DynamoDB Read/Write Capacity
  - Cache Hit Rate
  
Business Metrics:
  - Scans per minute
  - Reports submitted
  - Active users
  - Scams detected
  
Error Metrics:
  - 4xx/5xx errors
  - Lambda errors
  - Timeout rate
  - Failed scans
```

### Alarms Configuration

```python
# cloudwatch_alarms.py

alarms = [
    {
        'name': 'HighAPILatency',
        'metric': 'Latency',
        'threshold': 2000,  # ms
        'evaluation_periods': 2,
        'action': 'sns:alert-team'
    },
    {
        'name': 'HighErrorRate',
        'metric': '5XXError',
        'threshold': 5,  # percent
        'evaluation_periods': 1,
        'action': 'sns:critical-alert'
    },
    {
        'name': 'LowCacheHitRate',
        'metric': 'CacheHitRate',
        'threshold': 70,  # percent
        'comparison': 'LessThanThreshold',
        'evaluation_periods': 3,
        'action': 'sns:performance-alert'
    }
]
```

### Distributed Tracing

**X-Ray Integration:**
```python
from aws_xray_sdk.core import xray_recorder
from aws_xray_sdk.core import patch_all

# Patch all supported libraries
patch_all()

@xray_recorder.capture('scan_url')
def scan_url(url: str):
    # Add metadata
    xray_recorder.put_metadata('url', url)
    xray_recorder.put_annotation('scan_type', 'url')
    
    # Business logic
    result = perform_scan(url)
    
    # Add result metadata
    xray_recorder.put_metadata('risk_score', result['risk_score'])
    
    return result
```

---

## Cost Optimization

### Estimated Monthly Costs (1M users)

```
Service                  Usage                    Cost
─────────────────────────────────────────────────────
Lambda                   100M invocations         $20
DynamoDB                 100M reads, 10M writes   $125
ElastiCache              3 x r6g.large            $450
S3                       1TB storage, 10M req     $30
CloudFront               1TB transfer             $85
Bedrock                  10M tokens               $300
SageMaker                1 endpoint               $150
API Gateway              100M requests            $100
CloudWatch               Logs + Metrics           $50
─────────────────────────────────────────────────────
Total                                             ~$1,310/month
```

### Cost Optimization Strategies

1. **Lambda Reserved Concurrency:** Save 30% on predictable workloads
2. **DynamoDB On-Demand:** Pay only for actual usage
3. **S3 Intelligent Tiering:** Automatic cost optimization
4. **CloudFront Caching:** Reduce origin requests by 80%
5. **Spot Instances:** Use for batch ML training (70% savings)

---

## Testing Strategy

### Unit Tests
```python
# test_scan_engine.py

import pytest
from scan_engine import calculate_risk_score

def test_high_risk_url():
    result = calculate_risk_score(
        'http://hdfc-bank-verify.tk/login',
        'url'
    )
    assert result >= 70
    assert 'Domain registered' in str(result)

def test_safe_url():
    result = calculate_risk_score(
        'https://www.google.com',
        'url'
    )
    assert result < 30

def test_phishing_message():
    message = "URGENT: Your account will be blocked. Click here immediately"
    result = calculate_risk_score(message, 'message')
    assert result >= 50
```

### Integration Tests
```python
# test_api_integration.py

import requests

def test_scan_api():
    response = requests.post(
        'https://api.scamshield.com/v1/scan',
        json={
            'type': 'url',
            'content': 'https://suspicious-site.com'
        },
        headers={'Authorization': f'Bearer {token}'}
    )
    
    assert response.status_code == 200
    data = response.json()
    assert 'risk_score' in data
    assert 'verdict' in data

def test_feed_api():
    response = requests.get(
        'https://api.scamshield.com/v1/feed',
        params={'lat': 12.9716, 'lon': 77.5946, 'radius': 10}
    )
    
    assert response.status_code == 200
    data = response.json()
    assert 'scams' in data
    assert len(data['scams']) > 0
```

### Load Tests
```python
# locustfile.py

from locust import HttpUser, task, between

class ScamShieldUser(HttpUser):
    wait_time = between(1, 3)
    
    @task(3)
    def scan_url(self):
        self.client.post('/api/v1/scan', json={
            'type': 'url',
            'content': 'https://example.com'
        })
    
    @task(2)
    def get_feed(self):
        self.client.get('/api/v1/feed', params={
            'lat': 12.9716,
            'lon': 77.5946
        })
    
    @task(1)
    def report_scam(self):
        self.client.post('/api/v1/reports', json={
            'scam_type': 'phishing_link',
            'content': 'https://fake-site.com'
        })
```

---

## Disaster Recovery Plan

### Backup Strategy

**Automated Backups:**
- DynamoDB: Point-in-time recovery enabled (35 days)
- S3: Versioning enabled, cross-region replication
- RDS: Daily snapshots, 30-day retention

**Recovery Procedures:**
```bash
# Restore DynamoDB table
aws dynamodb restore-table-to-point-in-time \
  --source-table-name scams \
  --target-table-name scams-restored \
  --restore-date-time 2026-02-15T10:00:00Z

# Restore S3 bucket
aws s3 sync s3://scamshield-backup s3://scamshield-primary

# Restore RDS snapshot
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier scamshield-db \
  --db-snapshot-identifier scamshield-snapshot-2026-02-15
```

### Failover Process

1. **Detection:** CloudWatch alarm triggers on primary region failure
2. **Notification:** SNS alerts on-call team
3. **Validation:** Automated health checks confirm outage
4. **Failover:** Route 53 switches traffic to secondary region
5. **Verification:** Smoke tests confirm secondary region operational
6. **Communication:** Status page updated, users notified

**RTO/RPO Targets:**
- Recovery Time Objective (RTO): 4 hours
- Recovery Point Objective (RPO): 1 hour

---

## Compliance & Privacy

### Data Privacy

**GDPR Compliance:**
- Right to access: API endpoint for user data export
- Right to erasure: Complete data deletion within 30 days
- Data portability: JSON export of all user data
- Consent management: Granular privacy controls

**DPDPA (India) Compliance:**
- Data localization: All Indian user data stored in India region
- Purpose limitation: Data used only for scam detection
- Data minimization: Collect only necessary information
- Security safeguards: Encryption, access controls

### Audit Logging

```python
# audit_logger.py

import json
from datetime import datetime

def log_audit_event(event_type, user_id, details):
    """
    Log security-relevant events
    """
    audit_log = {
        'timestamp': datetime.utcnow().isoformat(),
        'event_type': event_type,
        'user_id': user_id,
        'details': details,
        'ip_address': get_client_ip(),
        'user_agent': get_user_agent()
    }
    
    # Write to CloudWatch Logs
    cloudwatch.put_log_events(
        logGroupName='/scamshield/audit',
        logStreamName=datetime.utcnow().strftime('%Y-%m-%d'),
        logEvents=[{
            'timestamp': int(datetime.utcnow().timestamp() * 1000),
            'message': json.dumps(audit_log)
        }]
    )
```

---

## Future Enhancements

### Phase 2 Features
- Real-time call blocking integration
- Voice deepfake detection
- Cryptocurrency scam detection
- International expansion (Southeast Asia)

### Phase 3 Features
- Blockchain-based scam registry
- AI-powered scam prediction
- Integration with law enforcement databases
- Insurance claim filing automation

---

## Conclusion

ScamShield provides a comprehensive, scalable, and secure platform for protecting users from online scams. The AWS-native architecture ensures high availability, low latency, and cost-effectiveness while maintaining strict security and privacy standards.

**Key Strengths:**
- Serverless architecture for automatic scaling
- AI-powered detection with 95%+ accuracy
- Hyperlocal intelligence for community protection
- Multi-channel coverage (URL, phone, SMS, email, QR)
- Real-time alerts with actionable guidance

**Success Metrics:**
- 1M users in 6 months
- $100M+ fraud losses prevented
- 99.9% uptime
- <2s scan response time
- 95% detection accuracy

---

**Document Version:** 1.0  
**Last Updated:** February 15, 2026  
**Author:** Kiro AI Assistant  
**Status:** Final
