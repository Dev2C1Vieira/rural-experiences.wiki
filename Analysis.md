# 1 — 📌 Resumo Executivo

**Produto:**  
Marketplace **móvel (iOS/Android)** + **API (Laravel)** + **Back-office web** para gestão.

---

## 🔑 Principais complexidades
- Gestão de **disponibilidade/concorrência** de *bookings*  
- Fluxo de **pagamentos / comissões / reembolsos**  
- **Verificação** e **moderação** de prestadores  
- **GDPR / privacidade**  
- **Discoverability** → *search* + mapas  

---

## ⚡ Recomendações rápidas
- **React Native (Expo)** para MVP mobile  
- **Laravel API** com **Sanctum** para autenticação via token  
- **Stripe Connect + PaymentIntents** para pagamentos e conformidade (**SCA**)  
- **AWS S3** para ficheiros  
- **FCM / Expo-notifications** para push  

---

## 🔗 Referências
- [Stripe Docs](https://docs.stripe.com)  
- [Expo Docs](https://docs.expo.dev)  
- [Laravel](https://laravel.com)  