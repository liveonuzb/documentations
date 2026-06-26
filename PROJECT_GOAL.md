# PROJECT GOAL — Live On Platform

## 1. Loyiha Nima Haqida

**Live On** — sog‘lom turmush, fitness, ovqatlanish, tibbiy maslahat, sport xizmatlari, marketplace, kurslar, obuna, to‘lov, AI yordamchi, community va loyalty tizimlarini bitta platformada birlashtiradigan super-app.

Loyiha oddiy user uchun shaxsiy health/lifestyle assistant bo‘ladi, partnerlar uchun esa biznes workspace bo‘ladi. User app ichida maqsad qo‘yadi, tracking qiladi, workout bajaradi, ovqat rejasini yuritadi, retsept pishiradi, doctor/coach/gym xizmatlarini band qiladi, healthy food yoki sport mahsulotlarini buyurtma qiladi, kurs o‘qiydi, challenge’larda qatnashadi va Live Coin reward oladi. Partnerlar esa o‘z xizmatlari, jadvali, mijozlari, buyurtmalari, daromadi, reklamalari, AI botlari va analytics’ini boshqaradi.

Platforma boshidan **permission-first**, **consent-based**, **audit-ready**, **AI-assisted**, **marketplace-enabled** va **PostgreSQL modular database** tamoyillari bilan loyihalanadi.

## 2. Asosiy Maqsad

Live On’ning asosiy maqsadi:

- Userga sog‘lom hayot bo‘yicha bitta app ichida to‘liq yo‘l xaritasi berish.
- Workout, cardio GPS, ovqatlanish, suv, uyqu, vazn, kayfiyat, dori eslatmasi va progress tracking’ni birlashtirish.
- Userning maqsadi, health profile, odatlari, budgeti, lokatsiyasi va preference’lariga qarab personal reja yaratish.
- Coach, doctor, gym, shop, nutrition provider va course creatorlarni yagona marketplace’da ulash.
- Booking, order, delivery, payment, subscription, wallet, Live Coin va support jarayonlarini yagona ekotizimda boshqarish.
- AI botlar orqali user va partnerlarga tavsiya, tahlil, support, content generation, fraud/safety signal va operational insight berish.
- Admin uchun barcha modullarni verification, moderation, finance, risk, analytics, content, catalog va compliance darajasida nazorat qilish.

## 3. Kimlar Uchun

### User / Member

Oddiy foydalanuvchi o‘z profilini, health ma’lumotlarini, maqsadlarini, tracking tarixini, workoutlarini, ovqat rejasini, booking/order/subscriptionlarini, Live Coin walletini, community profilini va privacy permissionlarini boshqaradi.

### Coach / Trainer

Murabbiylar workspace ochadi, xizmat/paket/kurs sotadi, booking qabul qiladi, mijozlarni yuritadi, workout plan va exercise assignment beradi, progressni consent bilan ko‘radi, CRM va finance paneldan foydalanadi.

### Doctor / Health Specialist

Doctor, dietolog, reabilitolog, ginekolog yoki boshqa specialistlar verificationdan o‘tadi, consultation xizmatlari yaratadi, patient data’ni faqat consent bilan ko‘radi, medical recommendation, diet/rehab/pregnancy/fasting safety guidance beradi.

### Gym & Studio

Gym, studio, yoga, boxing, pilates, basseyn yoki sport klub branch, class, membership, QR/face ID check-in, access rules, facility, trainer, corporate membership va operational analytics’ni boshqaradi.

### Nutrition / Healthy Food Provider

Healthy food providerlar menu, meal, ingredient, allergen, nutrition facts, meal plan, subscription schedule, delivery zone, kitchen operation, stock, quality control va smart substitution’ni boshqaradi.

### Shop / Marketplace Seller

Sellerlar supplement, sport kiyim, equipment, healthy product, variant, inventory, batch/expiry, pricing, delivery, return/refund, promo, product content va store analytics’ni boshqaradi.

### Course Creator

Coach, doctor, dietitian, gym, nutrition provider yoki admin kurs yaratadi, video/PDF/lesson/quiz/certificate joylaydi, kurs sotadi, student progress, course community, live lesson va creator revenue’ni kuzatadi.

### Admin / Backoffice

Admin platformadagi user, partner, verification, moderation, refund, payout, coin, ads, AI, notification, feature flag, policy, export, incident, compliance, exercise/equipment catalog va meal plan template jarayonlarini boshqaradi.

### Support, Finance, Moderator va Staff

Support ticket, dispute, refund, payout, moderation, quality assurance, evidence, SLA va sensitive access loglari alohida permission bilan yuritiladi.

## 4. Katta Modullar Scope’i

### 1. Auth & Access Control

Login, registration, OTP, social login, session, token rotation, account status, role/permission, permission group, platform staff access, workspace staff access, consent-based access, partner verification, device management, 2FA, passkey, risk-based authentication, audit log va security log uchun asosiy modul.

Bu modul barcha platformaning xavfsizlik poydevori. Permission key formati `module.resource.action.scope` bo‘lib, admin/finance/catalog/AI kabi sensitive actionlar 2FA, dangerous permission approval va audit bilan boshqariladi.

### 2. User / Member

User profile, health profile, preferences, onboarding, goal management, personal plan, home dashboard, daily habits, steps/activity, sleep, water, weight, body measurement, progress photos, workout, exercise library, GPS cardio, food tracking, nutrition targets, meal planner, recipes, fasting, women health, pregnancy, postpartum, AI chat, reports, marketplace explore, booking/order/delivery, subscription, payment history, wallet/expenses, Live Coin, promo, favorites, reviews, challenges, achievements, community, notifications, reminders, referral, privacy, settings, support, emergency/safety, social profile, family account, mood tracking va medication reminders’ni qamrab oladi.

Muhim yangi yo‘nalishlar:

- Admin yaratgan multi-language **exercise/equipment catalog** userga video, rasm, technique, safety, muscles, metric/unit schema bilan ko‘rinadi.
- Workout log exercise schema asosida ishlaydi: strength uchun set/reps/kg, running uchun distance/time/pace, swimming uchun laps/distance/time.
- GPS cardio yurish, yugurish, velosiped, hiking va outdoor activitylarni route, split, pace, speed, elevation, privacy zone va fraud signal bilan track qiladi.
- Recipe moduli custom recipe, rasm orqali AI recipe, ingredient/macro, cooking mode, step timer va cooking notificationlarni beradi.
- Admin tayyorlagan meal plan template’ni user o‘ziga assign qiladi, porsiya/hajmlar nutrition targetga qarab scale bo‘ladi, yoqmagan ovqatlar safe replacement bilan almashtiriladi.
- Mood va medication reminderlar privacy-safe tracking va notification bilan yuritiladi.

### 3. Coach / Trainer

Coach workspace, public profile, verification, specialization, staff access, services, packages, pricing, schedule, booking, online/offline session, group classes, client management, client progress, notes, workout plan builder, exercise assignment, meal recommendation, check-in/report, coach chat, CRM, sales pipeline, course management, content upload, AI bot, notifications, reviews, portfolio, ads, Live Coin campaign, earnings, payout, support, dispute, analytics va privacy rules.

Coach user health/progress data’ni faqat user consent bilan ko‘radi. Workout plan builder admin exercise catalog va measurement schema snapshot’iga tayanadi.

### 4. Doctor / Health Specialist

Doctor workspace, profile, public page, verification, specialization, clinic/workplace, staff access, services, pricing, schedule, booking, online/offline consultation, patient management, patient health data access, consultation notes, medical recommendation, diet plan, rehabilitation plan, pregnancy guidance, women health consultation, fasting safety review, follow-up, lab/document upload, prescription/medicine notes, doctor chat, CRM, education content, AI safety assistant, finance, support, analytics, emergency routing va legal safety.

Doctor moduli tashxis va dori masalasida ehtiyotkor: data consent bilan ochiladi, clinical note audit qilinadi, AI final medical advice bermaydi, red flag holatlar real doctor yoki emergency routingga yo‘naltiriladi.

### 5. Gym & Studio

Gym workspace, branch, map, facilities, services, staff, trainer, membership plans, multi-gym support, rules, pricing, class schedule, booking, capacity, QR check-in, validation, attendance, gate integration, reception panel, sales CRM, trial visit, corporate membership, member analytics, chat, notifications, reviews, media gallery, AI operations, ads, Live Coin, finance, payout, support, fraud, waiver, face ID integration, biometric consent, equipment, maintenance, hygiene, incident report va localization.

Gym moduli check-in, class attendance, membership usage va access control’ni subscription/payment/review/analytics bilan bog‘laydi.

### 6. Nutrition / Healthy Food

Nutrition workspace, provider profile, public page, verification, kitchen/branch, delivery zone, menu, meal catalog, calories/macros, ingredients, allergens, recipe, meal plan, goal-based plan, custom meal plan request, doctor/dietitian approved plans, subscription meal delivery, calendar, order/prep/delivery flow, stock, production planning, quality control, packaging, nutrition label, provider chat, CRM, AI menu optimization, customer preferences, reviews, promo, Live Coin, finance, support, traceability, recall, kitchen display, corporate meal plan, smart substitution va loyalty.

Provider meal plan itemlari base quantity, portion rule va replacement group bilan ishlaydi. User dislike/allergen/diet restriction bo‘lsa safe substitution va nutrition snapshot qayta hisoblanadi.

### 7. Shop / Marketplace

Seller workspace, store profile, verification, product catalog, category, brand, supplement/sport nutrition/sport clothes/equipment, product variants, media, labels, compliance, inventory, SKU/barcode, batch/expiry, pricing, discount, bundles, cart/checkout, order fulfillment, delivery, pickup, return/exchange, refund, quality control, product reviews, trust badges, store chat, CRM, AI product assistant, education content, ads, Live Coin, loyalty, subscription products, finance, support, dispute, analytics, integration settings, privacy va fraud control.

Marketplace’da supplement va health claimlar moderation, compliance va trust score bilan nazorat qilinadi.

### 8. Courses / Education

Course platform, creator profile, verification, categories, catalog, public course page, builder, structure, lessons, video upload, PDF/resources, preview, draft/publish, moderation, pricing, discounts, bundles, subscription access, purchase, enrollment, student dashboard, progress, video player, quiz, homework, instructor feedback, certificates, Q&A, chat, live lessons/webinars, events, learning path, AI tutor/content assistant/quiz generator, creator sales, finance, payout, refund, access control, DRM, saved courses, notifications, ads, Live Coin, affiliate, analytics, support, privacy, Telegram bot, cohorts, drip content, exams, localization, SCORM/xAPI, corporate training, legal waivers.

Courses moduli education va monetization layer bo‘lib, coach/doctor/gym/nutrition expertise’ni scalable kursga aylantiradi.

### 9. Subscription / Membership

Membership platform, plan catalog, plan types, builder, pricing, benefits, rules engine, usage limit, access rules, peak/off-peak, branch access, partner inclusion, multi-gym, single gym, class membership, coach/doctor package, healthy food subscription, course access, product subscription, Live On Premium, AI Premium, family/corporate plan, trial, purchase, activation, status, renewal, pause/freeze, cancel, upgrade/downgrade, proration, membership card, QR check-in, usage tracking, partner dashboard, denial reasons, notifications, benefits wallet, Live Coin benefits, promo, referral, partner contracts, settlement, commission, refund, failed payment, fraud, analytics, AI churn/pricing, entitlement mapping, add-ons, app store receipts, billing ledger, dunning, gift cards, tax/fiscal docs, localization, self-service bot va audit evidence.

Bu modul subscription entitlement va benefit access’ning markaziy qoidalarini beradi.

### 10. Booking & Scheduling

Booking platform, booking types, service catalog, availability, time slot, calendar, working hours, blocked time, recurring/one-time schedule, booking creation, confirmation, auto/manual approval, status, details, reschedule/cancel, no-show, waitlist, capacity, participants, payment link, prepaid/pay later/free booking, packages, membership-based booking, limits, location/online booking, meeting link, notes/forms/requirements/consent/document upload, reminders, calendar sync, staff/resource assignment, conflict detection, check-in, attendance, completion, feedback, follow-up, chat, history, search/filter, support, dispute, refund, analytics, AI assistant, promo, Live Coin reward va privacy rules.

Booking canonical lifecycle time slot, hold, idempotency, cancellation/no-show policy snapshot va payment/subscription references bilan yuritiladi.

### 11. Orders & Delivery

Orders platform, order types, cart, checkout, order creation, status, details, order items, split logic, provider panel, acceptance/rejection, prep workflow, packing, label/invoice, delivery type, address, zone validation, fee, ETA, scheduled/express delivery, pickup, courier assignment, status tracking, live delivery, route/map, proof of delivery, contactless delivery, failed delivery, cancellation, refund, partial refund, return/exchange, wrong/missing/damaged item, complaint, dispute, support chat, notifications, history, reorder, subscription order generation, meal plan schedule, inventory reservation, stock deduction, out-of-stock, pricing snapshot, promo, Live Coin redemption, cashback, payment sync, settlement, fraud, rating trigger, AI assistant, analytics, localization, Telegram self-service, geocoding, dispatch, multi-stop routing, cold chain, ID verification, substitution approval, SLA compensation, external sync va audit evidence.

Orders canonical flow marketplace va nutrition buyurtmalarini payment, delivery, support, review va analytics bilan bog‘laydi.

### 12. Wallet & Payment System

Payment platform, payment providers, saved method token, checkout payment, status, confirmation, callbacks/webhook, ledger, double-entry accounting, user payment account, partner balance, platform balance, internal money, commission, split, settlement, payout, refund, invoice, receipt, corporate billing, tax/accounting, currency, retry, grace billing, auto-renewal, promo code, Live Coin integration, cashback calculation, discount allocation, wallet top-up/withdrawal, expense sync, payment notifications, finance admin, partner finance, accountant panel, reports, reconciliation, fraud/risk, audit, finance access control, sensitive data protection, webhook security, idempotency, exports, AI finance/fraud insight.

Bu modul moliyaviy canonical source hisoblanadi. To‘lov, refund, payout, settlement va ledger boshqa modullarda reference/event orqali ishlatiladi.

### 13. Live Coin / Loyalty

Live Coin platform, coin wallet, ledger, transaction types, balance types, earning rules, daily rewards, workout/steps/food/water/sleep/fasting/women/pregnancy/challenge/achievement/referral rewards, order/booking/subscription/course cashback, partner promo coin, admin/sponsored campaign, targeting, budget, redemption rules, limits, gym/coach/doctor/healthy food/shop/course/subscription redemption, expiration, expiry notification, reversal, refund handling, pending/locked coin, manual grant/revoke, adjustment, loyalty levels, streak, badge, leaderboard, seasonal reward, spin/mystery reward, winback, VIP, corporate/family loyalty, coin notifications, history, statement, saved money, value rules, legal disclaimer, no cash-out, coin transfer rules, marketplace eligibility, partner acceptance, discount allocation, settlement, analytics, AI reward/fraud insight, audit, admin/partner/support tools, integrations, legal policy, Telegram, quest/mission, reward catalog, voucher exchange, campaign simulator, partner reward marketplace, family coin controls, offline QR reward, data export va compliance.

Live Coin real pul emas, cash-out qilinmaydi va crypto/investment emas. User-to-user transfer, reward catalog va gift/token exchange fraud check, limit, audit va notification bilan yuritiladi.

### 14. AI Bots Platform

AI platform barcha botlar uchun yagona layer: User bot, Coach bot, Doctor bot, Gym bot, Shop bot, Nutrition bot, Course bot, Admin bot, Support bot, Finance bot, Ads bot. Bot registry, workspace binding, access control, context engine, scoped data, consent-based access, prompt template/versioning, persona/language settings, chat, conversation, message history, AI memory, tool calling, tool permission, marketplace/workout/meal/progress/finance/booking/order/support/content/course/sales/analytics tools, knowledge base/RAG, FAQ, medical safety, product/gym/course knowledge, safety layer, medical/fitness/nutrition/supplement/finance guardrails, ad disclosure, response moderation, human handoff, emergency routing, usage limits, premium access, billing, model routing/fallback/cache, voice/image/food photo/receipt/progress/document AI, bot analytics, feedback, evaluation, audit, privacy, retention, admin/partner panels, automation, notifications, reports, churn/fraud/recommendation AI, localization, rate limit, sandbox/release/incident/compliance, Telegram/WhatsApp channels, workflow builder, tool registry, structured output validation, vector indexing, prompt injection defense, PII/PHI redaction, human review queue, model registry, secrets, token budget, observability, golden tests, synthetic data, batch jobs, AI data export/delete, consent receipts va lifecycle evidence.

AI hech qachon permission va consentdan tashqariga chiqmasligi kerak. Medical, finance, supplement va safety javoblarda guardrail majburiy.

### 15. Ads & Promotion

Ads platform, advertiser account, campaign builder, ad group, creative, placement, targeting, budget, bidding, impression/click/conversion tracking, promoted listing, home banner, map pin, search boost, category sponsorship, sponsored challenge, push/email/social campaign, promo code, campaign moderation, ad billing, wallet/payment integration, partner analytics, fraud detection, frequency cap, consent, AI ad copy/optimization, sponsored disclosure, admin ads control va reports.

Reklama organic recommendation’dan ajratiladi va user consent/policy qoidalari bilan yuritiladi.

### 16. Community & Challenges

Community profile, posts, media, likes, comments, social feed, follow/friends, groups, moderation, challenges, daily/weekly/monthly/corporate/family/Ramazon/women/pregnancy challenges, challenge builder, rules, eligibility, enrollment, progress tracking, automatic verification, manual submission, approval, leaderboard, rewards, badge, sponsor rewards, reward eligibility, achievements, streak, events, community chat, partner spaces, content sharing rules, report/abuse, auto moderation, banned words, body shaming protection, misinformation control, verified content tags, notifications, recommendations, AI community/moderation/challenge/motivation assistants, analytics, fraud detection, Live Coin integration, ads integration, privacy, wearable/health app sync va GPS/geofence verification.

Community private health/finance/women/pregnancy data’ni avtomatik public qilmaydi. Challenge rewardlar fake activity, GPS spoofing va QR abuse tekshiruvlari bilan beriladi.

### 17. Messaging & Notifications

Messaging platform, conversation, direct chat, provider chat, support chat, booking/order/course/community chat, group/internal chat, admin notes, message types, attachments, voice, location, search, unread/read receipt, reactions, pinned messages, templates, quick replies, auto replies, AI reply draft, AI summary, human handoff, assignment, chat status, SLA, labels, priority, moderation, sensitive data detection, medical safety messaging, privacy, retention, audit, notification platform, push/in-app/email/SMS, WhatsApp/Telegram future, notification center, categories, templates, variables, localization, deep links, preferences, quiet hours, DND, critical notification, reminder engine, workout/water/fasting/meal/sleep/women/pregnancy/booking/order/delivery/payment/subscription/coin/challenge/course/security/partner/admin notifications, marketing consent, rate limiting, queue, scheduling, retry, fallback, analytics, AI optimization, support routing, access control, medication dose reminders va mood check-in reminders.

Notificationlar transactional, critical, reminder va marketing turlarga ajraladi; marketing uchun consent kerak.

### 18. Reviews & Trust

Reviews platform, review types, rating, text/media review, verified/unverified review, eligibility, window/edit/delete rules, moderation, report/appeal, partner reply, public display, sort/filter, helpful votes, highlights, rating breakdown, coach/doctor/gym/shop/product/nutrition/course/delivery/support reviews, complaint system, evidence upload, status, assignment, resolution, trust score engine, partner/product/coach/doctor/gym/nutrition/course/courier trust score, badges, fraud/fake review detection, body shaming/medical claim moderation, admin panel, analytics, AI summary/moderation, privacy and audit.

Verified review source module event bilan tasdiqlanadi: booking completed, order delivered, course purchased/completed, check-in completed.

### 19. Admin / Backoffice

Admin dashboard, navigation, platform overview, user/partner management, verification queues, coach/doctor/gym/shop/nutrition/course creator review, permission group, staff, admin access, audit/security log viewer, content moderation, medical/supplement/ad/community/review moderation, trust/badge, complaint, dispute, support, refund, finance, payout, settlement, commission, invoice, payment reconciliation, subscription/membership/order/delivery/booking/course admin control, Live Coin admin, coin campaigns, manual coin adjustment, dynamic gift catalog/redemption fulfillment, ads admin, AI admin, prompt/safety/cost/knowledge base, notification admin, system configuration, feature flags, localization, category/tag/location/media/search/recommendation, fraud/risk/case/penalty, corporate/courier, reports/export/privacy/sensitive access, policy/versioning/announcement/app version, integration/webhook/incident/maintenance, admin analytics/SLA/task queue/audit/compliance, MFA/break-glass/maker-checker/impersonation/data masking/service accounts/API keys/approval rules/saved views/workload/bulk action/change request/versioning/rollback/release/runbook/postmortem/status page/import/correction/master data/search/knowledge/QA/evidence/performance/cost/AI copilot governance, exercise/equipment catalog admin va meal plan template admin.

Admin module barcha high-risk actionlarni permission, maker-checker, 2FA va audit bilan boshqaradi.

### 20. Analytics & Reports

Analytics platform, metrics catalog, KPI definitions, event tracking/schema, data pipeline, real-time/batch analytics, data warehouse/marts, dashboard builder, report/export/share/schedule, executive/admin/partner/user analytics, cohort/segmentation/journey/onboarding/health/goal/workout/food/fasting/women/pregnancy/coach/doctor/gym/shop/nutrition/course/booking/order/delivery/subscription/payment/revenue/payout/commission/coin/ads/AI/community/challenge/reviews/trust/support/dispute/fraud/security/operational/notification/messaging/search/recommendation/map/content/funnel/conversion/retention/churn/LTV/ARPU/unit economics/city/partner/category/cohort revenue/A-B testing/experiment/anomaly/alert/forecast/AI insight/data access/partner isolation/anonymization/privacy/data quality/reconciliation/audit/API/BI integration.

Analytics sensitive data’ni aggregate/anonymized ko‘rinishda ishlatadi va report/export actionlari audit qilinadi.

### 21. Integrations

Payment, maps, GPS tracking, SMS, email, push, health integrations, wearable import, storage/CDN, AI providers, video call, calendar, webhook, API gateway, external accounts, sync jobs, provider health, credential rotation, media processing, Telegram/WhatsApp, delivery provider, barcode/POS/warehouse, face ID/gate hardware, BI tools, monitoring, incident, rate limit, retries, idempotency, logs va admin configuration.

Integrations moduli external providerlar bilan ishlashni stable, observable, secure va retry/idempotency friendly qiladi.

### 22. Support & Dispute

Support ticket, support channels, ticket messages, assignment, SLA, priority, categories, evidence, order/booking/payment/subscription/course/gym/shop/nutrition/doctor/coach complaints, refund request references, dispute center, escalation, resolution actions, compensation, partner/user communication, knowledge base, quick replies, AI support summary/reply/routing, CSAT, analytics, repeated issue detection, abuse/fraud signals, audit, export va compliance evidence.

Support platformadagi barcha operational muammolarni bir joyga yig‘adi va resolutionni payment, order, booking, coin, partner penalty yoki admin action bilan bog‘laydi.

## 5. Asosiy User Journey

1. User ro‘yxatdan o‘tadi, OTP/social login orqali tasdiqlanadi, session/device/token xavfsiz yuritiladi.
2. Onboardingda goal, health profile, allergy, diet restriction, activity level, sport tajribasi, city, language, unit va notification preference yig‘iladi.
3. User personal plan oladi: calorie/protein/water/step/workout/fasting targets.
4. Home dashboard bugungi progress, mood, medication, sleep, workout, fasting, Live Coin, wallet va AI tavsiyalarni ko‘rsatadi.
5. User workout boshlaydi, admin exercise catalogdan mashq tanlaydi, exercise schema bo‘yicha metric log qiladi.
6. User running/cycling/walking activityni GPS bilan track qiladi, route privacy va fraud signals bilan saqlanadi.
7. User meal plan tanlaydi yoki admin tayyor template’ni o‘ziga assign qiladi; porsiya/hajm user targetlariga moslanadi.
8. User yoqmagan ovqatni replacement bilan almashtiradi; allergen, diet restriction va macro delta tekshiriladi.
9. User custom recipe yaratadi yoki rasm orqali AI personalized recipe oladi; cooking mode timer/notification bilan ishlaydi.
10. User coach/doctor/gym class/consultation booking qiladi, order beradi, subscription sotib oladi yoki kursga yoziladi.
11. Payment Wallet modulida yuradi, order/delivery/booking statuslari notification orqali keladi.
12. User tracking, order, booking, course, challenge orqali Live Coin oladi, coin transfer qiladi yoki dynamic gift/reward catalogga almashtiradi.
13. User community/challenge’da qatnashadi, review qoldiradi, supportga murojaat qiladi.
14. AI bot userga progress, workout, meal, marketplace, booking, order, finance va support bo‘yicha yordam beradi, lekin consent va safety guardrail doirasida.

## 6. Partner Journey

1. Partner workspace ochadi: coach, doctor, gym, shop, nutrition provider yoki course creator.
2. Verification uchun hujjat, sertifikat, license, business/kitchen/gym/store ma’lumotlari yuklanadi.
3. Admin review approve/reject qiladi, status, trust badge va public listing ochiladi.
4. Partner xizmat, menu, product, course, class, schedule, price, promo va staff accessni sozlaydi.
5. Partner booking/order/subscription/customer/client/patient/student flowlarini yuritadi.
6. Partner AI bot, CRM, analytics, ads, Live Coin campaign va finance paneldan foydalanadi.
7. Payout/settlement Wallet & Payment modulida yuradi, support/dispute/review/trust score bilan bog‘lanadi.

## 7. Admin Journey

Admin platformani boshqarish uchun:

- User va partner statuslarini ko‘radi.
- Verification queue, moderation queue, refund/payout approvals, support escalation va risk casesni yuritadi.
- System settings, feature flags, localization, category/tag, media, search va recommendationlarni boshqaradi.
- Exercise/equipment catalog yaratadi, media, translation, metric/unit schema, publish/version workflowlarini nazorat qiladi.
- Meal plan template yaratadi, portion scaling, replacement rules, disliked food swap va nutrition safety validationni boshqaradi.
- Live Coin reward rules, campaign, gift catalog, redemption fulfillment va fraud signalni boshqaradi.
- AI prompt, safety, usage, cost, knowledge base va bot analyticsni boshqaradi.
- Analytics/export/privacy/evidence/compliance reportlarni permission va audit bilan yuritadi.

## 8. Database Va Arxitektura Maqsadi

Har bir katta modul uchun alohida `N.0 Module DB.md` fayli mavjud. Bu DB hujjatlar PostgreSQL strukturani, table vazifasini, asosiy columnlarni, indexlarni, cross-module reference’larni va xavfsizlik checklistlarini belgilaydi.

Asosiy DB tamoyillari:

- Har modul o‘z canonical data’siga ega.
- Cross-module bog‘lanishlar reference, snapshot yoki event orqali qilinadi.
- Payment/refund/payout canonical source — Wallet & Payment.
- Booking canonical lifecycle — Booking & Scheduling.
- Order lifecycle — Orders & Delivery.
- Review eligibility source event bilan tekshiriladi.
- Sensitive health, GPS, women health, pregnancy, patient, finance va AI context data consent bilan ochiladi.
- Plan/template/schema o‘zgarsa active user data buzilmasligi uchun snapshot/version history saqlanadi.
- High-risk actionlar audit log, permission, 2FA yoki maker-checker approval bilan yuritiladi.
- Append-heavy tracking/log tables uchun index, retention va partitioning ehtiyoji hisobga olinadi.
- Ledger, payment callback, booking create, reward event va webhooklarda idempotency majburiy.

## 9. Privacy, Security Va Safety Maqsadlari

Live On health va finance data bilan ishlagani uchun privacy va safety birinchi darajali talab:

- Health, GPS route/location, mood, medication, women health, pregnancy, progress photo va patient data default private.
- Partnerlar userning faqat kerakli minimal data’sini ko‘radi.
- Coach/doctor faqat assigned/client/patient relation va consent bilan sensitive data ko‘radi.
- AI context ishlatishdan oldin user privacy setting va consent tekshiriladi.
- Public route sharing start/end privacy zone bilan maskalanadi.
- AI medical diagnosis, prescription, medication stop/replacement yoki extreme diet bo‘yicha final advice bermaydi.
- Pregnancy, fasting, women health, injury, emergency va red flag symptomlarda safety warning va doctor/emergency routing bo‘ladi.
- Review, community, ads, product claim, supplement claim va medical content moderationdan o‘tadi.
- Payment tokens, bank details, meeting links, documents va private files encrypted/private storage’da saqlanishi kerak.
- Data export/delete/retention, audit evidence va sensitive access logs compliance uchun tayyor bo‘ladi.

## 10. Business Va Monetization Maqsadlari

Platforma bir nechta revenue oqimiga tayyorlanadi:

- Coach, doctor, gym, nutrition, shop va course marketplace commissionlari.
- Booking, order, course, subscription va membership paymentlari.
- Partner payout va settlement modeli.
- Live On Premium va AI Premium.
- Multi-gym membership, healthy food subscription, coach package, doctor package, product subscription.
- Ads & Promotion: promoted listing, banner, search boost, map pin, sponsored challenge, sponsored recommendation.
- Course sales, webinar, workshop, event va corporate training.
- Corporate wellness membership, family plans, company meal plan va employee challenges.
- Live Coin cashback/reward retention mexanikasi, lekin real cash-out emas.

## 11. AI Maqsadi

AI Live On’da yordamchi layer bo‘ladi, asosiy decision maker emas. AI quyidagilarni bajaradi:

- Userga personal workout, meal, recipe, progress va marketplace tavsiya.
- Coachga workout draft, client insight, follow-up, sales script.
- Doctorga patient summary, consultation prep, note draft va safety check.
- Gymga sales, class attendance, peak time va retention insight.
- Shopga product recommendation, support reply, inventory insight.
- Nutrition providerga menu optimization, macro explanation, substitution.
- Course creatorlarga outline, lesson script, quiz, student insight.
- Support/admin/financega ticket summary, fraud/anomaly insight va report explanation.

AI har doim permission, consent, safety guardrail, human handoff, audit log va cost/rate limit bilan ishlaydi.

## 12. Platformaning Yakuniy Ko‘rinishi

Live On yakunda quyidagi narsalarni bitta ekotizimga birlashtiradi:

- Personal health/lifestyle tracking app.
- Fitness/workout/cardio GPS tracker.
- AI-powered personal assistant.
- Coach, doctor, gym, nutrition, shop va course marketplace.
- Booking/order/delivery/subscription/payment platformasi.
- Live Coin loyalty va reward ecosystem.
- Community, challenges, social sharing va trust/review layer.
- Partner CRM, finance, ads va analytics workspace.
- Admin/backoffice, moderation, compliance va data governance platformasi.

## 13. Loyiha Qoidalari

- Har yangi feature mavjud modul va DB ownership chegarasiga mos qo‘shiladi.
- Sensitive flowlarda consent, permission, audit, verification yoki moderation ko‘rsatilishi kerak.
- User-facing flowlar privacy-first bo‘lishi kerak.
- AI outputlar guardrail, source/context va human handoff bilan loyihalanadi.
- Payment va coin flowlarda ledger/idempotency/fraud check talab qilinadi.
- Admin-created catalog/template/content publishdan oldin review/versioningdan o‘tadi.
- Partnerlar boshqa partner yoki user private data’sini ko‘ra olmaydi.
- Marketplace’da trust, review, refund, support va compliance flowlar alohida ko‘rsatiladi.

## 14. Hujjat Manbalari

Bu maqsad hujjati quyidagi repository hujjatlariga asoslangan:

- `0.Main Modules.md`
- `1.0 Auth & Access Control.md` va `1.0 Auth & Access Control DB.md`
- `2.0 User Member.md` va `2.0 User Member DB.md`
- `3.0 Coach  Trainer.md` va `3.0 Coach  Trainer DB.md`
- `4.0 Doctor Health Specialist.md` va `4.0 Doctor Health Specialist DB.md`
- `5.0 Gym & Studio.md` va `5.0 Gym & Studio DB.md`
- `6.0 Nutrition Healthy Food.md` va `6.0 Nutrition Healthy Food DB.md`
- `7.0 Shop Marketplace.md` va `7.0 Shop Marketplace DB.md`
- `8.0 Courses Education.md` va `8.0 Courses Education DB.md`
- `9.0 Subscription Membership.md` va `9.0 Subscription Membership DB.md`
- `10.0 Booking & Scheduling.md` va `10.0 Booking & Scheduling DB.md`
- `11.0 Orders & Delivery.md` va `11.0 Orders & Delivery DB.md`
- `12.0 Wallet & Payment System.md` va `12.0 Wallet & Payment System DB.md`
- `13.0 Live Coin Loyalty.md` va `13.0 Live Coin Loyalty DB.md`
- `14.0 AI Bots Platform.md` va `14.0 AI Bots Platform DB.md`
- `15.0 Ads & Promotion.md` va `15.0 Ads & Promotion DB.md`
- `16.0 Community & Challenges.md` va `16.0 Community & Challenges DB.md`
- `17.0 Messaging & Notifications.md` va `17.0 Messaging & Notifications DB.md`
- `18.0 Reviews & Trust.md` va `18.0 Reviews & Trust DB.md`
- `19.0 Admin Backoffice.md` va `19.0 Admin Backoffice DB.md`
- `20.0 Analytics & Reports.md` va `20.0 Analytics & Reports DB.md`
- `21.0 Integrations.md` va `21.0 Integrations DB.md`
- `22.0 Support & Dispute.md` va `22.0 Support & Dispute DB.md`
- `AGENTS.md` repository workflow va documentation qoidalari uchun tekshirildi
