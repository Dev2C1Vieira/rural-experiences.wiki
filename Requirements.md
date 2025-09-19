## Functional Requirements

| **Category** | **Actor** | **Requirement ID** | **Description** | **Priority** | **Acceptance Criteria** |
|--------------|-----------|------------------|----------------|-------------|------------------------|
| **Authentication & User Management** | Client | FR-001 | User registration and login (**email, Google, Apple**) | High | User can create account, login, and manage profile with multiple auth methods |
|  | Client | FR-002 | User profile management | High | User can update personal info, payment methods, preferences |
|  | Client | FR-003 | Password recovery | High | User can reset password via email or SMS |
|  | Client | FR-004 | Two-Factor Authentication (**2FA**) | Medium | User can enable 2FA for added security |
|  | Client | FR-005 | Consent management (**GDPR**) | High | User must accept data use policy during registration |
|  | Provider | FR-006 | Provider onboarding with document verification (**KYC**) | High | Provider can submit documents, get verified status, complete profile |
|  | Admin | FR-007 | User and provider management | High | Admin can view, edit, suspend, activate user/provider accounts |
| **Listings & Content Management** | Provider | FR-008 | Create and edit experience listings | High | Provider can add photos, descriptions, pricing, capacity, languages |
|  | Provider | FR-009 | Manage availability calendar | High | Provider can set available dates/times, block dates, manage capacity |
|  | Provider | FR-010 | Draft listings before publishing | Medium | Provider can save listings as drafts before publishing |
|  | Provider | FR-011 | Upload media (photos + video) | Medium | Provider can upload multiple photos and optional video |
|  | Client | FR-012 | Browse and search experiences | High | Client can search by location, filters, view on map, see details |
|  | Client | FR-013 | View detailed experience pages | High | Client can see photos, descriptions, reviews, availability, pricing |
|  | Admin | FR-014 | Content moderation | Medium | Admin can approve/reject listings, moderate reviews, manage content |
| **Booking Management** | Client | FR-015 | Make reservations | High | Client can select date/time, specify party size, complete booking |
|  | Client | FR-016 | Choose booking type (instant or request approval) | High | Booking flow adapts per listing rules |
|  | Client | FR-017 | View booking history | Medium | Client can see past and upcoming bookings with details |
|  | Provider | FR-018 | Manage incoming bookings | High | Provider can accept/reject bookings, view booking details |
|  | Provider | FR-019 | Provider dashboard | High | Provider can view revenue, booking metrics, performance data |
|  | Client/Provider | FR-020 | Booking status notifications | Medium | Users receive push/email notifications for booking updates |
|  | Platform | FR-021 | Cancellation policies | High | System supports flexible/moderate/strict cancellation policies |
| **Payment & Financial** | Client | FR-022 | Secure payment processing | High | Client can pay with saved payment methods, handle **SCA/3DS** |
|  | Platform | FR-023 | Commission and fee management | High | Platform can automatically deduct commissions, handle payouts |
|  | Provider | FR-024 | Revenue tracking and payouts | High | Provider can view earnings, receive payouts, download statements |
|  | Provider | FR-025 | Tax and invoice management | High | Provider can issue/download invoices with VAT/IVA |
|  | Platform | FR-026 | Refund processing | Medium | System can handle cancellations and process refunds per policy |
| **Communication** | Client/Provider | FR-027 | In-app messaging | Medium | Users can communicate through platform messaging system |
|  | Client/Provider | FR-028 | Proxy email communication (fallback) | Medium | Users can exchange masked emails if chat unavailable |
|  | Platform | FR-029 | System notifications | Medium | Send automated emails/push for bookings, payments, updates |
| **Reviews & Ratings** | Client | FR-030 | Leave reviews and ratings | Medium | Client can rate and review experiences after completion |
|  | All | FR-031 | Display reviews and ratings | Medium | Show aggregated ratings and individual reviews |
| **Location & Mapping** | Client | FR-032 | Map-based search | High | Client can search and view experiences on interactive map |
|  | Client | FR-033 | Location-based filtering | High | Client can filter by proximity, address, region |
| **Admin & Analytics** | Admin | FR-034 | Platform analytics and reporting | Medium | Admin can view platform metrics, user analytics, financial reports |
|  | Admin | FR-035 | Commission configuration | Low | Admin can set and adjust commission rates by category/provider |
|  | Admin | FR-036 | Alerts for anomalies | Medium | System notifies admin of unusual activity (high cancellations, fraud risk) |

<br>
---
<br>

## Non-Functional Requirements

| **Category** | **Requirement ID** | **Description** | **Target Metric** | **Priority** |
|--------------|------------------|----------------|-----------------|-------------|
| **Performance** | NFR-001 | API response times for listings/search | p95 < 300ms | High |
|  | NFR-002 | Mobile app launch time | < 3 seconds | Medium |
|  | NFR-003 | Image loading optimization | < 2 seconds for listing images | Medium |
|  | NFR-004 | Map rendering performance | < 1 second initial load | Medium |
|  | NFR-005 | System throughput | Support ≥ 200 req/s sustained | High |
| **Scalability** | NFR-006 | Support concurrent user growth | Handle 10x user base growth | High |
|  | NFR-007 | Handle seasonal booking peaks | Support 5x traffic during peak seasons | High |
|  | NFR-008 | Database query optimization | Maintain performance with 100k+ listings | Medium |
| **Availability** | NFR-009 | System uptime | 99.9% availability for API | High |
|  | NFR-010 | Graceful degradation | Core booking flow works during partial outages | High |
|  | NFR-011 | Database backup and recovery | Daily backups, RPO 24h, RTO 4h | Medium |
| **Security** | NFR-012 | Data encryption | TLS 1.3 for all communications | High |
|  | NFR-013 | OWASP & CWE/SANS compliance | Mitigation of Top 10 + Top 25 risks | High |
|  | NFR-014 | Payment security | PCI DSS compliance via Stripe | High |
|  | NFR-015 | API security | Rate limiting, RBAC, JWT/Sanctum | High |
|  | NFR-016 | Password security | Bcrypt/Argon2 hashing, complexity rules | Medium |
|  | NFR-017 | Suspicious access detection | Alerting for brute-force/login anomalies | Medium |
| **Compliance** | NFR-018 | GDPR compliance | Full regulation compliance | High |
|  | NFR-019 | Consent logging | Store user consent records | High |
|  | NFR-020 | Data retention policies | Implement lifecycle management | Medium |
|  | NFR-021 | Audit logging | Full audit trail for financial transactions | High |
|  | NFR-022 | Right to erasure | Users can request full deletion | High |
|  | NFR-023 | Data portability | Users can export their data | Medium |
|  | NFR-024 | Provider KYC verification | Collect documents for payouts (**Stripe Connect**) | High |
| **Usability** | NFR-025 | Mobile responsiveness | Native-like mobile experience | High |
|  | NFR-026 | Multi-language support | Support **Portuguese & English** initially | Medium |
|  | NFR-027 | Accessibility | WCAG 2.1 AA compliance for web | Low |
|  | NFR-028 | Offline capability | View past bookings offline | Low |
| **Reliability** | NFR-029 | Payment processing reliability | 99.95% successful completion | High |
|  | NFR-030 | Booking concurrency handling | Prevent double-bookings via locks | High |
|  | NFR-031 | Data consistency | ACID compliance for transactions | High |
| **Monitoring & Observability** | NFR-032 | Application monitoring | Error tracking & alerting (Sentry, etc.) | Medium |
|  | NFR-033 | Performance monitoring | Track latency, throughput, SLAs | Medium |
|  | NFR-034 | Business metrics tracking | Monitor bookings, revenue, activity | Medium |
|  | NFR-035 | Incident response metrics | MTTD < 10 min, MTTR < 1h | Medium |
| **Integration** | NFR-036 | Payment gateway integration | Stripe Connect with marketplace features | High |
|  | NFR-037 | Mapping services integration | Google Maps or Mapbox integration | High |
|  | NFR-038 | Push notification services | FCM/APNS integration for mobile notifications | Medium |
|  | NFR-039 | File storage integration | AWS S3 for images and documents | Medium |

