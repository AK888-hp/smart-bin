# SmartBin – System Design Document

## AWS AI for Bharat Hackathon Submission

---

## 1. System Overview

SmartBin is an AI-powered web application that helps Indian citizens dispose of waste correctly by providing instant, city-specific disposal guidance. Users upload or capture an image of waste, and the system uses AWS Rekognition to identify the item and provide accurate disposal instructions based on their city's municipal rules. The platform leverages AWS serverless architecture for scalability and cost-efficiency, supporting national initiatives like Swachh Bharat Mission.

---

## 2. High-Level Architecture

SmartBin follows a simple, event-driven flow:

1. **User Input:** User uploads or captures image of waste item via web interface
2. **AI Detection:** AWS Rekognition analyzes image and identifies waste type
3. **Rule Matching:** System queries DynamoDB for city-specific disposal rules
4. **Result Display:** User receives disposal instructions with bin color, collection details, and sustainability tips

The architecture is serverless, ensuring automatic scaling and minimal operational overhead.

---

## 3. AWS Architecture

### AWS Services Used

#### Amazon Rekognition
- **Purpose:** AI-powered image recognition to identify waste items
- **Usage:** Analyzes uploaded images and returns detected objects with confidence scores
- **Why:** Pre-trained models eliminate need for custom ML training, providing high accuracy out-of-the-box

#### Amazon S3
- **Purpose:** Temporary storage for uploaded images
- **Usage:** Stores images for 24 hours with automatic deletion via lifecycle policy
- **Why:** Scalable, secure storage with encryption at rest

#### AWS Lambda
- **Purpose:** Serverless compute for backend logic
- **Functions:**
  - `imageProcessor`: Receives image from API, calls Rekognition
  - `ruleEngine`: Matches detected waste with city rules from DynamoDB
  - `responseFormatter`: Formats disposal instructions for frontend
- **Why:** Auto-scaling, pay-per-use, zero server management

#### Amazon API Gateway
- **Purpose:** RESTful API endpoints for frontend-backend communication
- **Endpoints:**
  - `POST /analyze` - Upload image and get disposal instructions
  - `GET /cities` - List available cities
  - `GET /rules/{city}` - Get city-specific rules
- **Why:** Built-in throttling, caching, and CORS support

#### Amazon DynamoDB
- **Purpose:** NoSQL database for city disposal rules and waste categories
- **Tables:** CityRules, WasteCategories, SustainabilityTips
- **Why:** Single-digit millisecond latency, automatic scaling, no schema migrations

#### AWS Amplify
- **Purpose:** Frontend hosting and deployment
- **Usage:** Hosts React/Vue.js web application with CI/CD pipeline
- **Why:** Integrated hosting with custom domain, SSL, and global CDN

#### Amazon CloudWatch
- **Purpose:** Monitoring, logging, and alerting
- **Usage:** Tracks Lambda execution, API calls, errors, and performance metrics
- **Why:** Centralized observability for troubleshooting and optimization

### Service Interaction Flow

```
User Browser
    ↓
[CloudFront CDN]
    ↓
[Amplify Hosting] ← React/Vue.js Frontend
    ↓
[API Gateway] ← REST API Endpoints
    ↓
[Lambda Functions] ← Backend Logic
    ↓ ↓ ↓
[Rekognition]  [DynamoDB]  [S3]
(Detect Waste) (City Rules) (Store Images)
    ↓
[CloudWatch] ← Logs & Metrics
```

---

## 4. Architecture Flow

### Step-by-Step Process

**Step 1: User Interaction**
- User opens SmartBin web app (hosted on AWS Amplify)
- Selects city from dropdown
- Captures image using camera or uploads from device

**Step 2: Image Upload**
- Frontend uploads image to S3 bucket via pre-signed URL
- Image is compressed to <500KB for faster processing
- S3 returns image URL to frontend

**Step 3: API Request**
- Frontend sends POST request to API Gateway `/analyze` endpoint
- Request includes: S3 image URL, selected city
- API Gateway validates request and forwards to Lambda

**Step 4: Image Processing**
- Lambda `imageProcessor` function retrieves image from S3
- Calls AWS Rekognition `DetectLabels` API
- Rekognition returns detected objects with confidence scores

**Step 5: Rule Matching**
- Lambda `ruleEngine` function receives detected waste type
- Queries DynamoDB CityRules table with: `cityId` + `wasteCategory`
- Retrieves disposal instructions, bin color, collection details

**Step 6: Response Formatting**
- Lambda `responseFormatter` combines detection results with disposal rules
- Fetches relevant sustainability tip from DynamoDB
- Returns formatted JSON response to API Gateway

**Step 7: Display Results**
- Frontend receives disposal instructions
- Displays: waste type, disposal category, bin color, instructions, nearby centers
- Shows sustainability tip and option to share results

**Step 8: Cleanup**
- S3 lifecycle policy automatically deletes image after 24 hours
- CloudWatch logs all transactions for monitoring

### Error Handling

- If Rekognition confidence <70%: Prompt user to select category manually
- If city rules not found: Show generic disposal guidance
- If API fails: Display user-friendly error message with retry option

---

## 5. Core Modules

### Module 1: Image Upload Module
**Responsibility:** Handle image capture and upload  
**Components:**
- Camera integration using browser APIs
- File upload from device gallery
- Image compression and validation
- S3 pre-signed URL generation

**Technology:** React/Vue.js, AWS SDK for JavaScript, S3

---

### Module 2: AI Detection Module
**Responsibility:** Identify waste type from image  
**Components:**
- AWS Rekognition integration
- Label detection and filtering
- Confidence score evaluation
- Fallback to manual selection

**Technology:** AWS Lambda (Python/Node.js), AWS Rekognition API

**Detection Logic:**
```
1. Call Rekognition DetectLabels API
2. Filter labels for waste-related keywords
3. Map detected labels to waste categories
4. Return highest confidence match
5. If confidence <70%, request manual input
```

---

### Module 3: Rule Engine Module
**Responsibility:** Match waste type with city-specific disposal rules  
**Components:**
- DynamoDB query logic
- City and waste category mapping
- Rule retrieval and formatting
- Default rule fallback

**Technology:** AWS Lambda, DynamoDB SDK

**Matching Logic:**
```
1. Receive: detected_waste_type, city_id
2. Query DynamoDB: cityId = city_id AND wasteCategory = detected_waste_type
3. Retrieve: disposalType, instructions, collectionCenters
4. If no match, return generic guidance
5. Format response with visual indicators
```

---

### Module 4: Result Display Module
**Responsibility:** Present disposal instructions to user  
**Components:**
- Visual categorization (color-coded bins)
- Step-by-step instructions
- Location map for collection centers
- Sustainability tips
- Share functionality

**Technology:** React/Vue.js, Google Maps API (optional), Social sharing APIs

**Display Elements:**
- Waste type and confidence score
- Disposal category (Recycle/Compost/E-waste/Hazardous/Landfill)
- Bin color with icon
- Detailed instructions (3-5 steps)
- Nearby collection centers with addresses
- Environmental impact tip
- Share button (WhatsApp, social media)

---

### Module 5: Admin Panel Module
**Responsibility:** Manage city rules and content  
**Components:**
- Secure authentication (AWS Cognito)
- CRUD operations for city rules
- Bulk upload via CSV
- Analytics dashboard

**Technology:** React Admin, AWS Cognito, DynamoDB, CloudWatch

---

## 6. Database Design

### DynamoDB Tables

#### Table 1: CityRules

**Purpose:** Store city-specific disposal rules for waste categories

**Schema:**
```
Primary Key: cityId (String) - e.g., "BLR", "PUNE"
Sort Key: wasteCategory (String) - e.g., "plastic_bottle", "battery"

Attributes:
- disposalType (String) - "recyclable", "compostable", "e-waste", "hazardous", "landfill"
- binColor (String) - "blue", "green", "red", "yellow", "black"
- instructions (List<String>) - Step-by-step disposal instructions
- collectionCenters (List<Map>) - Nearby collection centers with name, address, phone
- collectionSchedule (String) - e.g., "Monday, Wednesday, Friday"
- tips (String) - Sustainability tip related to this waste type
- lastUpdated (String) - ISO timestamp
```

**Example Record:**
```json
{
  "cityId": "BLR",
  "wasteCategory": "plastic_bottle",
  "disposalType": "recyclable",
  "binColor": "blue",
  "instructions": [
    "Rinse the bottle to remove residue",
    "Remove cap and label if possible",
    "Place in blue dry waste bin",
    "Collection happens Mon, Wed, Fri"
  ],
  "collectionCenters": [
    {
      "name": "BBMP Dry Waste Center",
      "address": "Koramangala 5th Block",
      "phone": "+91-80-12345678"
    }
  ],
  "collectionSchedule": "Mon, Wed, Fri",
  "tips": "Recycling one plastic bottle saves enough energy to power a 60W bulb for 3 hours",
  "lastUpdated": "2024-01-15T10:30:00Z"
}
```

**Indexes:**
- GSI: wasteCategory-index (for querying all cities with same waste type)

---

#### Table 2: WasteCategories

**Purpose:** Master list of waste categories with metadata

**Schema:**
```
Primary Key: categoryId (String) - e.g., "plastic_bottle", "battery"

Attributes:
- name (String) - Display name, e.g., "Plastic Bottle"
- description (String) - Brief description
- keywords (List<String>) - Keywords for Rekognition label matching
- imageExamples (List<String>) - S3 URLs of example images
- commonNames (Map<String, String>) - Translations: {"en": "Plastic Bottle", "hi": "प्लास्टिक की बोतल"}
```

**Example Record:**
```json
{
  "categoryId": "plastic_bottle",
  "name": "Plastic Bottle",
  "description": "PET plastic bottles used for beverages",
  "keywords": ["bottle", "plastic", "PET", "beverage", "water bottle"],
  "imageExamples": ["s3://smartbin/examples/plastic_bottle_1.jpg"],
  "commonNames": {
    "en": "Plastic Bottle",
    "hi": "प्लास्टिक की बोतल"
  }
}
```

---

#### Table 3: SustainabilityTips

**Purpose:** Educational content for users

**Schema:**
```
Primary Key: tipId (String) - UUID

Attributes:
- content (String) - Tip text
- language (String) - "en", "hi", etc.
- category (String) - "recycling", "composting", "e-waste", "general"
- priority (Number) - Display priority (1-10)
```

**Example Record:**
```json
{
  "tipId": "tip-001",
  "content": "India recycles only 30% of its waste. Your small action makes a big difference!",
  "language": "en",
  "category": "general",
  "priority": 5
}
```

---

### Database Scalability

- **On-Demand Capacity:** DynamoDB auto-scales based on traffic
- **Global Tables:** Future expansion to multi-region for low latency
- **Backup:** Point-in-time recovery enabled (35-day retention)
- **Encryption:** Server-side encryption at rest

---

## 7. Prototype Scope (Hackathon)

### In Scope

**Cities:**
- Bengaluru (Karnataka)
- Pune (Maharashtra)

**Waste Categories (15-20 items):**
1. Plastic bottles
2. Plastic bags
3. Paper
4. Cardboard
5. Glass bottles
6. Aluminum cans
7. Metal containers
8. Tetra packs
9. Food waste
10. Vegetable peels
11. Fruit waste
12. Batteries (AA, AAA)
13. Mobile phones
14. Chargers/cables
15. CFL bulbs
16. Diapers
17. Sanitary napkins
18. Tissues

**Features:**
- Image upload and camera capture
- AI waste detection using AWS Rekognition
- City-specific disposal instructions
- Visual categorization (color-coded bins)
- 10 sustainability tips
- Responsive web interface (mobile + desktop)
- English and Hindi language support

**Technical Stack:**
- Frontend: React.js or Vue.js
- Backend: AWS Lambda (Python 3.11 or Node.js 18)
- Database: DynamoDB
- AI: AWS Rekognition
- Hosting: AWS Amplify
- Infrastructure: AWS CloudFormation

### Out of Scope (Future)

- User authentication and accounts
- Native mobile apps
- 100+ city support
- Advanced gamification
- Barcode scanning
- Voice interface
- Municipal system integration
- Custom ML model training

### Deliverables

1. Working web application (deployed on AWS Amplify)
2. AWS architecture implementation (5+ services)
3. Database with 2 cities, 15-20 waste categories
4. Demo video (3-5 minutes)
5. Technical documentation (README, architecture diagrams)
6. Presentation deck

---

## 8. Future Scope

### Phase 2: Enhanced Features (6-12 months)
- Native mobile apps (iOS/Android)
- Offline mode with cached rules
- Advanced gamification (leaderboards, badges)
- Voice interface for hands-free queries
- Barcode scanning for packaged products
- Expansion to 10+ cities

### Phase 3: Scale and Integration (Year 2)
- 100+ Indian cities coverage
- IoT smart bin integration with fill-level sensors
- Municipal dashboard with real-time analytics
- Integration with waste collection systems
- Community features (forums, crowdsourcing)
- Custom ML models trained on Indian waste dataset

### Phase 4: Advanced Capabilities (Year 3+)
- Augmented reality (AR) disposal guidance
- Predictive analytics for waste patterns
- Extended Producer Responsibility (EPR) platform
- Waste-to-wealth marketplace
- International expansion to developing countries

---

## Technology Stack Summary

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | React.js/Vue.js | User interface |
| Hosting | AWS Amplify | Frontend deployment |
| CDN | CloudFront | Content delivery |
| API | API Gateway | REST endpoints |
| Compute | AWS Lambda | Backend logic |
| AI/ML | AWS Rekognition | Image recognition |
| Database | DynamoDB | City rules storage |
| Storage | Amazon S3 | Image storage |
| Monitoring | CloudWatch | Logs and metrics |
| IaC | CloudFormation | Infrastructure automation |

---

## Security Considerations

- **Data Privacy:** No permanent storage of user images (24-hour auto-delete)
- **Encryption:** HTTPS for all communications, S3 encryption at rest
- **Authentication:** AWS Cognito for admin panel access
- **Authorization:** IAM roles with least privilege
- **DDoS Protection:** AWS WAF and CloudFront Shield
- **Rate Limiting:** API Gateway throttling (10,000 req/sec)

---

## Performance Targets

- Image processing: <5 seconds
- API response time: <2 seconds
- Page load time: <3 seconds
- Recognition accuracy: >85%
- System uptime: 99.9%
- Concurrent users: 10,000+

---

## Conclusion

SmartBin's design leverages AWS serverless architecture to create a scalable, cost-effective solution for India's waste management challenges. The system is built for rapid prototyping during the hackathon while maintaining production-ready architecture principles for future expansion.

---

**Document Version:** 1.0  
**Last Updated:** February 15, 2026  
**Status:** Hackathon Submission Ready

---

**#SmartBin #AIforBharat #AWS #SystemDesign**
