# flagforge-platform
Production-grade feature flagging and experimentation platform

Control feature releases in real-time, run A/B tests, and safely deploy features without redeploying your application.

---

## 🚀 Overview

FlagForge is a scalable backend-driven system that allows teams to:
- Release features gradually
- Target specific users with rules
- Run controlled experiments
- Monitor feature impact in production

Instead of coupling feature releases with deployments, FlagForge decouples them using dynamic configuration.

---

## ❗ Problem It Solves

Traditional deployment workflow:
- Code change → Deploy → Risk

Modern requirement:
- Release features safely
- Roll back instantly
- Test features with real users

FlagForge enables:
- Zero-downtime feature releases
- Instant kill switches
- Controlled rollouts

---

## ✨ Core Features

### 🔹 Feature Flags
- Boolean and variant flags
- Enable/disable features without redeploy

### 🔹 Rule-Based Targeting
- Target users based on attributes:
  - Country
  - App version
  - User ID
- JSON-based rule engine

### 🔹 Percentage Rollouts
- Gradual rollout (e.g., 10% → 50% → 100%)
- Deterministic hashing (no random flickering)

### 🔹 A/B Testing
- Serve multiple variants
- Track user behavior per variant

### 🔹 Real-Time Updates
- Update flags instantly without restarting services

### 🔹 SDK Integration
- Lightweight client SDK
- Easy integration into frontend apps

### 🔹 Event Tracking
- Capture impressions and conversions
- Feed data into analytics pipeline

---

## 🏗️ Architecture

Client SDK
↓
API Gateway (Auth, Rate Limiting)
↓
Feature Flag Service
↓
Redis (Fast Reads)
MongoDB (Persistent Storage)
↓
Event Queue (BullMQ)
↓
Worker (Analytics Processing)


---

## ⚙️ Tech Stack

| Layer        | Technology              |
|-------------|------------------------|
| Backend      | Node.js, Express       |
| Frontend     | Vue.js                 |
| Database     | MongoDB                |
| Cache        | Redis                  |
| Queue        | BullMQ                 |
| Realtime     | WebSockets (optional)  |

---

## 📦 Project Structure

```js

flagforge-platform/
│
├── backend/
├── frontend/
├── sdk/
├── docs/
├── .env
├── docker-compose.yml
├── README.md

```


---

## 🔌 API Design

### Get Flags

```js
GET /flags?userId=123

Response:-

{
  "newDashboard": true,
  "checkoutFlow": "variantA"
}

```
# Create Flag
```js
POST /flags
{
  "name": "newDashboard",
  "type": "boolean",
  "rules": [...]
}
```

# Track Event

```js
POST /events
{
  "userId": "123",
  "flag": "checkoutFlow",
  "variant": "A",
  "event": "purchase"
}
```


🧠 Rule Engine
- Flags are evaluated using rule conditions.

```js
Example Rule
{
  "conditions": [
    { "field": "country", "operator": "eq", "value": "IN" }
  ],
  "rollout": 50
}

```
Evaluation Flow:-
1. Match user attributes
2. Apply rule conditions
3. Apply percentage rollout
4. Return final flag value


🎯 Deterministic Rollout
- Ensures consistent user experience.
```js
hash(userId + flagName) % 100 < rollout_percentage```

- Same user → same result
- No random behavior


⚡ Caching Strategy (Redis)
- Why Redis?
- Flags are read frequently
- Low latency required
- Approach
- Cache all active flags
- Refresh cache on updates
- Fallback to DB if cache fails



🔄 Event Processing
- Events pushed to queue (BullMQ)
- Worker aggregates:
- Impressions
- Conversions
- Stored for analytics


🧩 SDK Usage
```js
import FeatureClient from "flagforge-sdk";

const client = new FeatureClient({ userId: "123" });

await client.init();

if (client.isEnabled("newDashboard")) {
  // show feature
}
```


🛠️ Advanced Features
- Gradual rollout strategy
- Kill switch (instant disable)
- Multi-tenant support
- Audit logs (change history)
- Real-time updates via WebSockets


⚠️ Edge Cases Handled
- Redis failure → fallback to DB
- Invalid rules → safe defaults
- Missing user attributes
- Mid-session rollout changes


📈 Scaling Considerations
- Redis for high read throughput
- Horizontal scaling with stateless services
- Queue-based async processing
- CDN caching for SDK responses (optional)

🔐 Security
- JWT authentication
- Rate limiting per user/IP
- Input validation
- Access control for admin dashboard

🧪 Future Improvements
- Advanced analytics dashboard
- ML-based rollout optimization
- Feature dependency graph
- Multi-region deployment


📌 Resume Highlight

Built FlagForge, a production-grade feature flagging and experimentation platform with rule-based targeting, deterministic rollouts, Redis caching, and SDK integration.

📄 License

MIT License


---

