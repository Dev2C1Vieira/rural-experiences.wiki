## 1. Executive Summary

**Product:** Mobile marketplace (**iOS/Android**) + **API (Laravel)** + **Web back-office** for management.  

**Main complexities:**
- **Availability management** / booking **concurrency**
- **Payment flows**, **commissions**, and **refunds**
- **Provider verification** and **content moderation**
- **GDPR compliance / data privacy**
- **Discoverability** (search + maps)

**Quick recommendations:**
- **React Native (Expo)** for the MVP mobile app  
- **Laravel API** with **Sanctum** for token-based authentication  
- **Stripe Connect + PaymentIntents** for payments and compliance (**SCA**)  
- **AWS S3** for file storage  
- **FCM / Expo-notifications** for push notifications  

🔗 **References:**  
- [Stripe Docs](https://docs.stripe.com)  
- [Expo Docs](https://docs.expo.dev)  
- [Laravel](https://laravel.com) 

---

## 2. Problem Analysis (Functional Complexity)

The marketplace has **two sides** (**clients + providers**) with different states and permissions — **RBAC (Role-Based Access Control) is mandatory**.

### Key Challenges
- **Real-time bookings:** risk of **double bookings** if no locking or atomic verification is applied.  
- **Payments:** the platform **retains commissions**, must **pay providers (payouts)**, and handle **refunds** while complying with **legal obligations** (**SCA/PSD2 in the EU**).  
  - 🔗 [Stripe Docs](https://docs.stripe.com)  
- **User-generated content (UGC):** photos, reviews → need for **moderation**, **secure uploads**, and **version control**.  
- **Location-based features:** interactive maps, proximity search, address autocomplete, and route planning — **API costs must be considered** (**Google Maps / Mapbox**).  
  - 🔗 [Google for Developers](https://developers.google.com/maps)  
- **Personal data:** user records, booking history, payment data → must follow **GDPR**:  
  - **User rights** (access, erasure, portability)  
  - **Minimal retention**  
  - **Consent logging**  
  - 🔗 [European Commission — GDPR](https://commission.europa.eu/law/law-topic/data-protection_en)

---

## 3. Functional Requirements (Summary)

### Clients
- **Register/Login** (email, Google, Apple), **profile management**, and **saved payments** (tokenized).  
- **Search / filter / map-based listings**.  
- **Experience pages**: view details, reviews, availability, pricing.  
- **Booking flow**: select date/time, number of participants, confirm reservation.  
- **Payments** at the end of the booking flow.  
- **Notifications** (push/email).  
- **Booking history** (past & upcoming).  
- **Chat / contact provider**.  

### Providers
- **Onboarding**: document submission + verification (KYC).  
- **Create / edit listings**: photos, languages, price, capacity, availability calendar.  
- **Manage bookings**: accept/reject when needed.  
- **Billing & invoices**.  
- **Dashboard**: revenue, bookings, per-listing performance metrics.  

### Admin
- **User management** (clients & providers).  
- **Provider validation**.  
- **Moderation**: listings, reviews, media.  
- **Reports & analytics**.  
- **Commission configuration**.  

---

## 4. Non-Functional Requirements

- **Scalability**: support growth of listings and seasonal traffic peaks.  
- **High availability**: **99.9% uptime** for the API (in mature stages).  
- **Security**: **TLS**, OWASP protections, **rate limiting**, and **audit logging**.  
- **Latency**: responses under **200–300ms** for listings/search.  
- **Observability**: structured logs, metrics, traces, and alerting.  
- **Compliance**: **GDPR** — consent management, right-to-erasure, data portability.  
  - 🔗 [European Commission — GDPR](https://commission.europa.eu/law/law-topic/data-protection_en)  

---

## 5. Proposed Architecture (Overview)

**Client (Expo React Native)** ⇄ **HTTPS** ⇄ **API Gateway / Load Balancer** ⇄ **Laravel (stateless API)**  

### Supporting Services
- **Relational Database**: MySQL / MariaDB (bookings, users, listings).  
- **Cache / Queue**: Redis (caching, locks, queues).  
- **File Storage**: **AWS S3** (images, documents).  
  - 🔗 [AWS Documentation](https://docs.aws.amazon.com)  
- **Search**: Algolia (fast) or Elasticsearch for text and faceted search.  
- **Payments**: **Stripe Connect + PaymentIntents** (payouts, commissions, SCA compliance).  
  - 🔗 [Stripe](https://stripe.com)  
- **Push Notifications**: FCM (via **Expo Notifications** / `react-native-firebase`) for Android & iOS.  
  - 🔗 [Firebase](https://firebase.google.com)  
- **Webhooks**: endpoints for payments, payout status, and external notifications.  

### Infrastructure Notes
- **Containerized architecture** (Docker).  
- **Automated deployments (CI/CD)**.  
- Production setup should consider:  
  - **RDS** (managed relational database).  
  - **ECS / EKS / AppRunner** for scalable services.  
  - **CloudFront + S3** for asset delivery.  
  - **Daily backups** for databases and storage.  

---

## 6. Technology Decisions (Pros & Cons)

### Mobile
- **Expo (React Native)**:  
  - ✅ Faster development.  
  - ✅ Supports **EAS builds** and integration with **expo-notifications**.  
  - ✅ Excellent for MVP.  
  - ⚠️ Can migrate to **bare workflow** later if native modules are required.  
  - 🔗 [Expo Docs](https://docs.expo.dev)  

### Backend
- **Laravel**:  
  - Mature ecosystem.  
  - Strong ORM (**Eloquent**).  
  - Queue & jobs support (**Horizon**).  
  - Easy integration with Redis.  

### Authentication
- **Laravel Sanctum** for API tokens (lightweight, suitable for SPA/mobile apps).  
- Use **Laravel Passport** only if **advanced OAuth2** is required.  
  - 🔗 [Laravel](https://laravel.com)  

### Payments
- **Stripe Connect** for marketplace payouts & compliance.  
- Use **PaymentIntents** to handle **SCA** (Strong Customer Authentication).  
  - 🔗 [Stripe](https://stripe.com)  

### Maps
- Compare **Google Maps vs Mapbox** in terms of **features & costs**.  
  - Google: pricing by SKU.  
  - Mapbox: pricing tiers & MAU-based pricing.  
- ⚠️ Run a **cost estimation spike** based on expected traffic volume.  
  - 🔗 [Google for Developers](https://developers.google.com/maps)  

---

## 7 — Data Modeling (Essential Entities — Summary)

Below are the **main tables** and **key fields** (simplified):  

- **users**  
  `(id, name, email, password_hash, role, photo, phone, verified_at, created_at)`  

- **providers**  
  `(id, user_id, company_name, docs_status, payout_account_id, rating, created_at)`  

- **listings**  
  `(id, provider_id, title, description, price_cents, currency, duration_minutes, capacity, location_lat, location_lng, address, status, created_at)`  

- **listing_images**  
  `(id, listing_id, s3_key, order)`  

- **availability_slots**  
  `(id, listing_id, start_datetime, end_datetime, seats_available)`  
  - Alternative: use **recurrence rules + overrides** for reduced redundancy.  

- **bookings**  
  `(id, listing_id, user_id, provider_id, start, end, pax, status (pending/confirmed/cancelled/completed), total_cents, currency, payment_intent_id, created_at)`  

- **payments**  
  `(id, booking_id, stripe_charge_id, amount_cents, fee_cents, status, refunded_amount_cents)`  

- **reviews**  
  `(id, booking_id, user_id, rating, comment)`  

- **transactions**  
  - **Ledger for the platform**: fees, payouts, refunds.  

### Notes
- Store only **file references (S3 keys)** in the database — never raw blobs.  
- For **complex availability**, prefer modeling with **rules + overrides** (less redundancy) or **daily indexed slots** for faster checks.  

---

## 8 — API Endpoints (Main Examples)

The API should follow **REST principles** and support **idempotency** for critical POST operations.  

```http
POST   /api/auth/register          # user registration  
POST   /api/auth/login             # login (returns token)  

GET    /api/listings               # search + filters (q, category, lat,lng, radius, price_min,max, duration)  
GET    /api/listings/{id}          # get listing details  

GET    /api/providers/{id}         # provider profile  

POST   /api/bookings               # create booking  
                                   # body: { listing_id, start, pax, payment_method }  
                                   # idempotency-key recommended  

POST   /api/payments/stripe-intent # create Stripe PaymentIntent / handle SCA  
POST   /api/webhooks/stripe        # Stripe webhook (confirm, capture, refund)  

GET    /api/provider/dashboard     # provider’s bookings & revenue (RBAC protected)  

POST   /api/admin/listings/{id}/approve # admin action: approve listing 
``` 

---

## 9 — Critical Flows (Booking + Payment) — Recommendations

### Recommended Booking Flow (simplified)

1. **Client selects date/time** → client requests availability with `listing_id` & desired slot.  
2. **API checks atomically** (DB transaction + row locking OR Redis lock) to reserve a **temporary hold**.  
3. **Create booking** with status = `pending`.  
4. **Call Stripe PaymentIntent** (with `capture_method = automatic` or `manual`, depending on rules).  
   - Always use an **idempotency key**.  
5. **On payment success (webhook):**  
   - Set booking → `confirmed`  
   - Schedule notifications  
   - Update provider dashboard  
6. **On payment failure:**  
   - Release hold  

🔑 **Technical Points:**  
- Use **Stripe PaymentIntent** to handle **SCA/3DS** automatically.  
  - [Stripe Docs](https://docs.stripe.com)  
- For **marketplace payments**, use **Stripe Connect** to split funds and pay providers:  
  - **Collect-then-transfer** OR **Direct charges**  
  - Evaluate the best model (**destination vs separate charges**) depending on **tax requirements** and **user experience**.  
  - [Stripe Connect](https://stripe.com)  
- **Cancellations & refunds:**  
  - Define clear **cancellation policies**.  
  - Implement **automatic + manual workflows** (with admin overrides).  
  - Ensure **audit logging** for compliance.  

---

## 10 — Concurrency / Availability (Technical)

To **prevent double bookings**:  
- **Optimistic locking** using a version field, OR  
- **`SELECT ... FOR UPDATE`** inside a DB transaction to lock slots, OR  
- **Redis-based locks (Redlock)** for quick availability checks, followed by confirmation in DB.  

### Async Work
- Use **queues** (Laravel Queues + Redis) for asynchronous jobs:  
  - Emails  
  - Webhooks  
  - Report generation  

### API Idempotency
- Critical APIs (especially **payments**) must support **idempotency**.  
- Accept and enforce the **`Idempotency-Key`** header to avoid duplicate operations.  

---

# 11 — Security & GDPR

### Core Security Practices
- Enforce **HTTPS** on all traffic.  
- Apply **HSTS** and secure **HTTP headers**.  
- Passwords hashed with **bcrypt** or **Argon2**.  
- Protection against **OWASP Top 10** vulnerabilities:  
  - Input validation  
  - Prepared statements (SQL injection prevention)  
  - **CSRF** tokens for web  
  - Proper **CORS configuration**  

### GDPR Compliance
- Store only the **minimum required data**.  
- Maintain **consent logs** for all users.  
- Provide **endpoints for data export** and **account deletion (right to erasure)**.  
- Regularly review **European Commission regulations** for compliance.  
  - [European Commission — GDPR](https://commission.europa.eu/law/law-topic/data-protection_en)  

---

## 12 — Infrastructure & DevOps Recommendations

### Environments
- **Local** → development  
- **Staging** → testing/pre-production  
- **Production** → live environment  

### Containers
- Use **Docker** with **multi-stage builds** to create small, efficient images.  

### CI/CD
- Implement pipelines with **GitHub Actions** or **GitLab CI** for:  
  - Automated tests  
  - Linting & static analysis  
  - Build & deploy  

### Infrastructure
- **AWS Services** recommended:  
  - **RDS** (Relational Database Service)  
  - **ECS/EKS** or **AppRunner** for container orchestration  
  - **S3** for file storage  
  - **CloudFront** for CDN & asset distribution  
- **Backups:**  
  - Daily **RDS backups**  
  - Regular **snapshots**  

### Observability
- **Errors:** Sentry  
- **Metrics:** Prometheus + Grafana  
- **Logs:** ELK stack or AWS CloudWatch  

### Job Monitoring
- Use **Laravel Horizon** to monitor queue jobs.  

### Secrets Management
- Store credentials in **AWS Parameter Store** or **Secrets Manager**.  
- ❌ Never commit credentials to source control.  

📚 Reference: [AWS Documentation](https://docs.aws.amazon.com)  

---

## 13 — Testing & QA

### Backend
- **Unit tests** with **PHPUnit**  
- **Integration tests** for business logic  
- **Contract tests (API)** for consistency and stability  

### Mobile
- **End-to-end (E2E) tests** with **Detox (React Native)** or **Appium**  
- **Unit & component tests** with **Jest**  

### Payment & Webhooks
- Test **Stripe webhooks** and **payment flows** in **sandbox mode**  

### Performance
- Conduct **load testing** on **search and listing endpoints** to validate scalability  

---

## 14 — MVP — Minimum Launch Priorities

### Essential Features for MVP
- **Basic authentication** (email + social logins)  
- **Create & view listings** with basic pages  
- **Search + simple map view**  
- **Booking flow with payment (Stripe) and confirmation**  
- **Simple provider dashboard** (reservations + calendar)  
- **Admin features**: approve/reject providers and listings  

### Deferred Features (post-MVP / v1+)
- **Native chat** between clients and providers  
- **Advanced multi-language support**  
- **Complex search facets & filters**  
- **Accounting system integrations**  
- **Advanced reporting & analytics**  

---

## 15 — Epics / High-Level Backlog (Example)

### Discovery & Specs
- Define **OpenAPI specifications**  
- Create **mobile wireframes**  
- Document **business rules** (cancellations, fees)  

### Infrastructure & Authentication
- Basic **infrastructure setup**  
- **CI/CD pipelines**  
- **Sanctum authentication** + **RBAC**  

### Listings & Media
- **CRUD** for listings  
- **File upload** to S3  
- **Thumbnails & image management**  

### Search & Maps
- **Geo-search** and filters  
- Map integration  

### Booking & Availability
- Implement **locking mechanisms**  
- Calendar model  
- Booking endpoints  

### Payments
- **Stripe Connect** + **PaymentIntents**  
- Webhooks handling  
- Provider payouts  

### Provider Dashboard & Admin Panel
- Manage bookings, revenue, metrics  
- Admin approval/rejection workflows  

### QA & Testing
- Unit / integration / E2E tests  
- Performance testing  
- **GDPR compliance review**  
- System hardening  

---

## 16 — Key Risks & Mitigation

### Map / API Costs
- Risk: **High API costs** at scale (Google Maps / Mapbox)  
- Mitigation:  
  - Cache **geocoding results**  
  - Limit API calls  
  - Evaluate **Mapbox vs Google**  
  - 🔗 [Google for Developers](https://developers.google.com/maps)  

### Payments / Chargebacks
- Risk: failed transactions or disputes  
- Mitigation: use **Stripe Connect**, implement clear **policies** and **full logging**  
  - 🔗 [Stripe](https://stripe.com)  

### Double Bookings
- Risk: overlapping bookings  
- Mitigation: **atomic locking** + concurrency tests  

### GDPR Non-Compliance
- Risk: legal penalties  
- Mitigation: legal audit, defined **data request processes**, **consent logs**  
  - 🔗 [European Commission — GDPR](https://commission.europa.eu/law/law-topic/data-protection_en)  

---

## 17 — Immediate Technical Checklist / Next Concrete Steps

### Write Specifications
- Create **OpenAPI specs** for all main API routes.  

### Technical Spike / Proof-of-Concept
- **Authentication** using **Laravel Sanctum**  
  - 🔗 [Laravel](https://laravel.com)  
- **Concurrent bookings**: test `SELECT FOR UPDATE` vs **Redis lock**  
- **Stripe sandbox integration**: create **PaymentIntent + Connect flow**  
  - 🔗 [Stripe Docs](https://docs.stripe.com)  
- **Map provider cost estimation**: evaluate expected traffic for **Google Maps vs Mapbox**  
  - 🔗 [Google for Developers](https://developers.google.com/maps)  

### Repository & CI
- Create **monorepo** for **mobile / backend / infra** with basic CI setup  

### Storage & Security
- Configure **S3 buckets** and policies:  
  - **Server-side encryption**  
  - **Lifecycle rules**  
  - 🔗 [AWS Documentation](https://docs.aws.amazon.com)  

### Policies & MVP Planning
- Define **cancellation / commission policies** and enforce in **data model**  
- Plan **MVP features** and **acceptance criteria**  

