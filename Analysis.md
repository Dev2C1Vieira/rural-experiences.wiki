# 1 — Executive Summary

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
