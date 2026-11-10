---
title: "Privacy Policy"
layout: "legal"
type: "page"
translationKey: "privacy"
updated: "Last Updated: November 10, 2026"
tldr: "Your chats are encrypted end-to-end on your device before being stored. We cannot read your messages. We collect minimal data necessary to provide the service."
---

## 1. Introduction

This Privacy Policy explains how chuk.chat ("we," "us," or "our") collects, uses, and protects your information when you use our AI chat application and services.

We take your privacy seriously and have designed our service with privacy as a core principle.

## 2. Controller

The controller for data processing according to Art. 4(7) GDPR is:

<!-- TODO Inhaber: add the legal form and the owner when they are clear. -->
Dietrich Munier, Chuk Development<br>
c/o MDC Management#5731<br>
Welserstraße 3<br>
87463 Dietmannsried, Germany<br>
Email: [privacy@chuk.chat](mailto:privacy@chuk.chat)

We did not appoint a data protection officer, because the law does not require one for us. <!-- TODO check: is no DPO needed? -->

## 3. Visiting this website, hosting and Cloudflare

### 3.1 Hosting and server logs

This website (chuk.chat) runs on a server that we operate ourselves with the nginx web server. <!-- TODO: add the hosting provider and the server location, and the data processing agreement if applicable. -->

When you open the website, the web server automatically records these data in log files (server logs):

- IP address of the device that sends the request (for access through Cloudflare, the IP address of the Cloudflare server)
- Date and time of the access
- The page or file that you open, and the HTTP method
- HTTP status code and the quantity of data sent
- Referrer (the page that you visited before), if your browser sends it
- Browser identifier (user agent)

**Purpose:** To deliver the website, to keep the server secure, to find and stop attacks, and to analyze errors.

**Legal basis:** Art. 6(1)(f) GDPR. Our legitimate interest is a secure website that works correctly.

**Storage period:** We delete the server logs when we no longer need them for these purposes. If we need logs to investigate a security incident, we keep them until the investigation is complete. <!-- TODO: set a concrete retention for the nginx/Docker logs on the server and add it here. The repo (nginx.conf, docker-compose.yml) configures no rotation; nginx writes to stdout, so the retention depends on the Docker log driver on the server. -->

This website uses no tracking or analytics scripts.

### 3.2 Cloudflare

For this website and our services, we use the content delivery network and the security services of Cloudflare, Inc., 101 Townsend St, San Francisco, CA 94107, USA ("Cloudflare"). All requests to the website go through Cloudflare servers. Cloudflare processes the connection data of your request (in particular IP address, time, requested address, browser identifier). Cloudflare does this to deliver the content quickly, to encrypt the connection and to stop attacks (for example DDoS attacks). Cloudflare also hides email addresses on the website from automated spam collectors. For this, your browser loads a small script from Cloudflare.

**Legal basis:** Art. 6(1)(f) GDPR. Our legitimate interest is to provide our website and services quickly, securely and with protection against attacks.

Cloudflare is certified under the EU-U.S. Data Privacy Framework (DPF). The transfer to the USA is based on the adequacy decision of the EU Commission (Art. 45 GDPR). For more information, see the [Cloudflare privacy policy](https://www.cloudflare.com/privacypolicy/).

## 4. Information We Collect

### 4.1 Account Information

When you create an account, we collect:

- Email address (stored in plaintext in Supabase database)
- Display name (optional, stored in plaintext)
- Password (stored as a secure hash, never in plaintext)

**Important:** Your email and username are stored in standard database format (not encrypted) as this is necessary for authentication and email communication. Only your chat messages are encrypted.

### 4.2 Chat Data

All your chat messages and conversations are encrypted end-to-end using AES-256-GCM encryption on your device before being sent to Supabase. This means:

- Your encryption key is derived from your password and never leaves your device
- We store only encrypted data and cannot decrypt your messages
- Only you can read your chat history

### 4.3 Usage Information

We collect the following usage data for billing and service operation:

- Subscription status and payment information (processed securely via Stripe)
- **Token Usage Data:** For each AI message, we log:
  - Input tokens (prompt length)
  - Output tokens (response length)
  - Model name used (e.g., "deepseek-r1-0528", "qwen3-235b-a22b")
  - Provider name (e.g., "DeepSeek", "Qwen")
  - Timestamp

This data is stored in Supabase to calculate your usage and billing. We do NOT store the actual message content in these logs - only the token counts and metadata.

**Operational metrics (PostHog):** To keep the service running we send pseudonymous technical events to PostHog: model and provider used, token counts, latency, cost, HTTP status, error type, API endpoint and app version. Your account is replaced by a keyed hash (HMAC) that PostHog cannot trace back to you. These events never contain your prompts, AI responses, email address, name, IP address or payment identifiers.

**We do NOT collect:** Advertising identifiers, device fingerprints, or the content of your messages for analytics. There is no tracking script on this website and no analytics SDK in the apps.

### 4.4 Third-Party AI Services

When you use AI features, your data is processed by specialized third-party services:

- **Text Generation (LLMs):** Messages are sent either to OpenRouter, which routes them to open-weight AI model providers only, or directly to one of these inference providers: Fireworks AI, RunAnywhere or DeepInfra. Through OpenRouter, other inference providers can also process a request. **We only support open-weight models** (e.g., Llama, Mistral, Qwen, DeepSeek). Closed/proprietary models (Claude, GPT-4, Gemini) are not available. **Model training is disabled** - your data is not used to train AI models.
- **Speech-to-Text:** Audio is processed by Whisper running on Groq infrastructure for transcription. Audio is not stored after transcription.
- **Image Generation:** Image prompts and, for image editing, the source image are processed by Replicate. Generated images are delivered to you.
- **Web Search:** When the AI searches the web, the search query is sent to the Brave Search API. Your account data is not sent with it.
- **Embeddings:** Text that must be searchable by meaning is converted into vectors by DeepInfra or Fireworks AI.
- **Web Page Reading:** When the AI opens a web page and our own fetcher cannot load it, the page address is sent to Firecrawl, which loads the page for us.
- **Text-to-Speech:** Text is converted to speech using Inworld TTS. Generated audio is delivered to you but not permanently stored.
- **Voice and Video Modes (Coming Soon):** Real-time voice and video communication will be processed through LiveKit infrastructure. Audio/video streams are transmitted in real-time but not permanently stored.

**Zero Data Retention (ZDR):** We only offer AI model providers that do not store your prompts or AI responses:

- **Through OpenRouter:** We only offer a model on a provider that OpenRouter lists as a zero-data-retention endpoint, and every request carries OpenRouter's zero-data-retention requirement, so OpenRouter only routes it to such endpoints. See [OpenRouter's ZDR policy](https://openrouter.ai/docs/guides/features/zdr).
- **Direct providers:** Fireworks AI, RunAnywhere and DeepInfra each state in their own policy that they process prompts and responses only in memory for the request and do not store them or use them for training. They keep only metadata such as token counts for billing. We use them only for open-weight models, which these policies cover.

Links to each provider's ZDR policy are in section 13.

**Important:** Your prompts and AI responses pass through our API but are not stored in plaintext in Supabase (encrypted only). We recommend not sharing sensitive personal information in AI conversations.

## 5. How We Use Your Information

We use collected information to:

- Provide and maintain the Service
- Calculate usage and generate billing based on token consumption (input/output tokens per model)
- Process your subscription and payments
- Send important service updates and security notifications
- Improve and optimize the Service
- Provide customer support
- Detect and prevent fraud or abuse

**We do not sell your personal information to third parties.**

## 6. Legal Basis for Processing (GDPR Art. 6)

We process your personal data on the following legal bases:

- **Contract Performance (Art. 6(1)(b) GDPR):** Processing of account data, chat data, payment information, and usage data is necessary to provide our Service and fulfill our contractual obligations to you.
- **Legitimate Interest (Art. 6(1)(f) GDPR):** We process data for fraud detection, security measures, and service improvement, including the pseudonymous operational metrics sent to PostHog. Our legitimate interest is maintaining a secure and functional service.
- **Legal Obligation (Art. 6(1)(c) GDPR):** We may process data to comply with legal requirements such as tax regulations and law enforcement requests.
- **Consent (Art. 6(1)(a) GDPR):** Where required, we obtain your explicit consent before processing. You may withdraw consent at any time with effect for the future.

**Obligation to provide data (Art. 13(2)(e) GDPR):** The law does not require you to give us data. But for the contract, we need your email address and a password. For a subscription, Stripe also needs your payment data. Without these data, we cannot create an account and cannot provide the Service. The display name is optional. When you visit the website, the processing of connection data (section 3) is technically necessary to show the page.

## 7. Data Security

We implement industry-standard security measures to protect your data:

- **End-to-End Encryption:** All chat data is encrypted with AES-256-GCM before storage
- **Secure Authentication:** Passwords are hashed using bcrypt with strong work factors
- **HTTPS/TLS:** All data transmission is encrypted using TLS 1.3
- **Secure Infrastructure:** Hosted on Supabase with SOC 2 Type II compliance
- **Regular Security Audits:** We regularly review our security practices

## 8. Data Retention

We retain your data as follows:

- **Account Data:** Retained until you delete your account
- **Chat Data:** Stored encrypted until you delete individual chats or your account
- **Token Usage Logs:** Retained for billing purposes and deleted when your account is deleted
- **Payment and invoice data:** Stripe stores the payment data. We keep invoices and accounting records for as long as German tax and commercial law requires (usually up to ten years, § 147 AO, § 257 HGB).
- **Operational metrics (PostHog):** The pseudonymous events stay at PostHog for as long as we need them for operation and error analysis. They contain no data that identifies you directly. <!-- TODO: check the retention in the PostHog project and add it here. api_server configures no retention (services/analytics.py only sets the host). -->
- **Website server logs:** see section 3.1
- **Emails to support:** We delete them when your request is complete and no statutory retention duty applies.

We do not retain error logs, crash reports, or access logs in Supabase.

## 9. Your Rights

You have these rights about your personal data:

- **Access (Art. 15 GDPR):** You can ask whether we process data about you and which data. You can get a copy.
- **Rectification (Art. 16 GDPR):** You can ask us to correct wrong data and to complete incomplete data.
- **Erasure (Art. 17 GDPR):** You can ask us to delete your data. You can also delete your account and all related data yourself in the app. If the law requires us to keep data, we block the data instead of deleting it.
- **Restriction of processing (Art. 18 GDPR):** You can ask us to limit the processing of your data, for example while we check if the data are correct.
- **Data portability (Art. 20 GDPR):** You can ask us to give you the data that you gave us in a structured, commonly used and machine-readable format, or to send them to another controller. You can also export your chats yourself in the app.
- **Objection (Art. 21 GDPR):** see the notice below.
- **Withdrawal of consent (Art. 7(3) GDPR):** You can withdraw a consent at any time with effect for the future. This does not change the lawfulness of the processing before the withdrawal.

To use these rights, send an email to [privacy@chuk.chat](mailto:privacy@chuk.chat) or use the account settings in the app.

<div class="legal-box">

**Right to object according to Art. 21 GDPR**

If we process your data on the basis of Art. 6(1)(f) GDPR (legitimate interest), you have the right to object to this processing at any time, for reasons that come from your particular situation. This applies in particular to the server logs and Cloudflare (section 3), the operational metrics sent to PostHog, and measures for security and abuse detection. After an objection, we stop this processing. Exceptions: we can show compelling legitimate grounds that override your interests, rights and freedoms, or the processing is necessary to establish, exercise or defend legal claims.

If we process your data for direct marketing, you can object to this at any time without giving a reason. At the moment, we do not process your data for direct marketing.

The objection needs no specific form. An email to [privacy@chuk.chat](mailto:privacy@chuk.chat) is sufficient.

</div>

**Complaint (Art. 77 GDPR):** You have the right to lodge a complaint with a supervisory authority. The responsible authority for us is:<br>
Unabhängiges Landeszentrum für Datenschutz Schleswig-Holstein (ULD)<br>
Holstenstraße 98, 24103 Kiel<br>
https://www.datenschutzzentrum.de<br>
Email: mail@datenschutzzentrum.de

We do not use automated individual decision-making, including profiling, according to Art. 22 GDPR.

## 10. Cookies and Tracking

Our website uses minimal cookies for essential functionality:

- **Authentication cookies:** To keep you logged in
- **Preference cookies:** To remember your theme and settings

We do not use advertising cookies or third-party tracking scripts. Cloudflare can set technically necessary cookies to protect against attacks (see section 3.2). The legal basis for technically necessary cookies is § 25(2) no. 2 TDDDG. No consent is necessary for them.

## 11. Children's Privacy

Our Service is not intended for children under the age of 16. We do not knowingly collect personal information from children under 16. If you believe we have collected information from a child under 16, please contact us immediately.

In accordance with GDPR Article 8, users must be at least 16 years old to use our Service in the European Union.

## 12. International Data Transfers

Your data may be stored and processed in Supabase infrastructure located in different countries. Several of the services listed in section 13 (for example OpenRouter, DeepInfra, Fireworks AI, Replicate, Groq, Firecrawl, PostHog and Cloudflare) are based in the United States. Transfers to these providers are based on the EU-U.S. Data Privacy Framework where the provider is certified, and otherwise on the EU Commission's standard contractual clauses (Art. 46(2)(c) GDPR).

## 13. Third-Party Services

We use the following third-party services:

- **OpenRouter:** AI model routing and access. [Privacy Policy](https://openrouter.ai/privacy) · [Zero Data Retention](https://openrouter.ai/docs/guides/features/zdr)
- **DeepInfra:** AI inference and embeddings, directly and via OpenRouter. [Privacy Policy](https://deepinfra.com/privacy) · [Zero Data Retention](https://docs.deepinfra.com/account/data-privacy)
- **Fireworks AI:** AI inference and embeddings. [Privacy Policy](https://fireworks.ai/privacy-policy) · [Zero Data Retention](https://docs.fireworks.ai/guides/security_compliance/data_handling)
- **RunAnywhere:** AI inference. [Privacy Policy](https://www.runanywhere.ai/legal/privacy) (includes the zero data retention commitment)
- **Replicate:** Image generation and editing. [Privacy Policy](https://replicate.com/privacy)
- **Brave Search:** Web search for AI answers. [Privacy Policy](https://search.brave.com/help/privacy-policy)
- **Firecrawl:** Loading web pages the AI opens, as a fallback. [Privacy Policy](https://www.firecrawl.dev/privacy-policy)
- **PostHog:** Pseudonymous operational metrics, see section 4.3. [Privacy Policy](https://posthog.com/privacy)
- **Groq:** Speech-to-text transcription. [Privacy Policy](https://groq.com/privacy-policy/)
- **Inworld:** Text-to-speech generation. [Privacy Policy](https://www.inworld.ai/privacy-policy)
- **LiveKit:** Real-time voice and video (coming soon). [Privacy Policy](https://livekit.io/legal/privacy)
- **Cloudflare:** CDN, protection against attacks and email obfuscation for the website, see section 3.2. Cloudflare, Inc., USA, DPF certified. [Privacy Policy](https://www.cloudflare.com/privacypolicy/)
- **Supabase:** Database and authentication. [Privacy Policy](https://supabase.com/privacy)
- **Stripe:** Payment processing. [Privacy Policy](https://stripe.com/privacy)
- **Lexoffice:** Invoice generation. [Privacy Policy](https://www.lexoffice.de/datenschutz/)
- **Mailbox.org:** Email service. [Privacy Policy](https://mailbox.org/en/data-protection)
- **Hetzner:** API server hosting. [Privacy Policy](https://www.hetzner.com/legal/privacy-policy)

## 14. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. We will notify you of significant changes by email or through the app. The current version on this page always applies.

## 15. Contact Us

If you have questions or concerns about this Privacy Policy or our data practices, please contact us:

Email: [privacy@chuk.chat](mailto:privacy@chuk.chat)
Support: [support@chuk.chat](mailto:support@chuk.chat)
