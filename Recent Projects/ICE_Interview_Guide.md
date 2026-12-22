# ICE — Interview Notes (draft)

> **Status:** raw notes, not yet a full interview guide. Will be expanded later into the same layout as the OmniYogi and Willow guides.
> **Last updated:** 2026-12-21
> **On my resume as:** ICEINSURANCE, at **Ensuredit, Gurugram** (Senior Software Engineer, Jan 2022 – Aug 2022)

**Legend:** ✅ = I told this from memory · 📄 = from my resume · ❓ = don't know yet, fill in later

---

## 1. What the business was ✅
ICE was an **insurance aggregator** platform: it brought many insurance companies onto one platform.

1. A user comes to our platform and enters the **basic details needed to buy an insurance policy**, for example the details of their vehicle.
2. We take that request and send **one request to each insurer** integrated on our platform.
3. Each insurer sends back a **quotation**.
4. We collect the quotations and **show them to the user**.
5. The user compares them, **chooses one insurer** and **buys the policy**.
6. We had a **complete checkout process**: payment, transaction and notifications.

Insurers integrated: about **6**, for example **Bajaj Allianz, Go Digit, Tata AIG**, and others ❓ (full list).

## 2. Architecture ✅
- **Serverless architecture.**
- **Each insurer had its own Lambda.** The integration code for one insurer was deployed on its own AWS Lambda function.
- **API Gateway** in front: we called each insurer's Lambda through API Gateway.
- The Lambdas were used to **fetch quotations**, **complete payment and transactions**, and **send notifications**.

```
                         ┌──► API Gateway ──► Lambda: Bajaj Allianz ──► Bajaj Allianz API
 User ──► ICE platform ──┼──► API Gateway ──► Lambda: Go Digit      ──► Go Digit API
 (vehicle details)       ├──► API Gateway ──► Lambda: Tata AIG      ──► Tata AIG API
                         └──► ... one Lambda per insurer (~6)
                                   │
              quotations collected ▼
         User compares → chooses one → checkout → payment → policy → notification
```

**From my resume** 📄
- Backend APIs built with **NestJS**, frontend **React.js**, databases **MongoDB** and **PostgreSQL**.
- Microservices and serverless: **AWS Lambda, API Gateway, CloudWatch, S3**. Deployed with **GitLab CI/CD**.
- **Led a user data migration from MongoDB to PostgreSQL**, fixed data inconsistencies, ~**25%** better database performance.
- Made the **insurance-quote listing APIs 30% faster** through query and architecture improvements.

## 3. Problem I faced: insurer APIs slower than 30 seconds ✅
- **What happened:** some insurer APIs sometimes took **more than 30 seconds** to answer.
- **Why it failed:** API Gateway has a timeout limit of about 30 seconds, so the request failed at API Gateway even though the Lambda could have waited longer.
- **How we solved it:** ❓ I don't remember. Find out or decide what I'll say before using this story.

**Facts to check before an interview** (AWS limits, as I understand them):
- REST API integration timeout: **29 seconds** by default. Since 2024, Regional and private REST APIs can request a higher limit.
- HTTP API: maximum **30 seconds**.
- Lambda itself can run for up to **15 minutes**, so the limit was API Gateway, not Lambda.

**Usual ways to solve it** (options to study, **not** what we did):
| Option | How it works |
|---|---|
| Asynchronous request + polling | Return a request ID right away, keep fetching quotes in the background, the frontend polls a "get quotes" endpoint |
| Show quotes as they arrive | Push each quote to the user when it's ready (WebSocket), instead of waiting for the slowest insurer |
| Per-insurer timeout | Show the quotes that came back in time, mark the slow insurer "quote unavailable", don't fail the whole page |
| Queue between steps | SQS or Step Functions run the slow insurer calls outside the request |
| Cache quotes | Reuse a recent quote for the same vehicle details, if the insurer allows it |

## 4. Facts to fill in later ❓
| # | Question | My answer |
|---|---|---|
| 1 | How was the 30-second problem actually solved? | |
| 2 | What exactly did I build? Which Lambdas or APIs were mine? | |
| 3 | Who called the insurer Lambdas: the frontend, or a NestJS backend? In parallel? | |
| 4 | Where were quotes and policies stored: MongoDB or PostgreSQL? | |
| 5 | How did payment work: which payment gateway, and what if payment succeeded but policy creation failed? | |
| 6 | How were notifications sent: email, SMS, which service? | |
| 7 | How did the MongoDB → PostgreSQL migration work, and what was the ~25%? | |
| 8 | What made the quote-listing APIs 30% faster? | |
| 9 | Team size, my role, was it live, how many users? | |
| 10 | Insurance types: only vehicle (car, bike), or health and others too? | |

## 5. Revision log
| Date | Change |
|---|---|
| 2026-12-21 | First notes: business flow, serverless architecture, 30-second API Gateway problem, resume facts |
