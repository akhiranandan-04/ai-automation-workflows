# Anhayo — Chatbot Knowledge Base

> Purpose: Source document for the website chatbot (RAG context). Written as discrete, retrievable facts and Q&A pairs for optimal semantic search retrieval.

---

## 1. Company Facts

- **Name:** Anhayo
- **Category:** AI Automation Agency
- **What we do:** We design and build AI voice agents, WhatsApp/lead automation, workflow & CRM automation, and reporting/BI systems for businesses that lose revenue to slow response times and manual admin work.
- **Based in:** Hyderabad, India
- **Serves:** Clients across India, and internationally in the US, UK, Australia, and Canada
- **Founded / stage:** Founded in 2026, early-stage agency
- **Contact:** Email: [akhirakaithala4@gmail.com](mailto:akhirakaithala4@gmail.com) · LinkedIn: [linkedin.com/in/akhira-nandan/](https://www.linkedin.com/in/akhira-nandan/) · GitHub: [github.com/akhiranandan-04](https://github.com/akhiranandan-04)

---

## 2. Services

### AI Voice & Chat Agents
- 24/7 AI phone and chat agents that answer incoming leads, qualify them (budget, location, timeline, etc.), and route qualified leads to the client's team.
- Supports English and regional Indian languages (Hindi, Telugu, Tamil).
- Common use cases: real estate lead qualification, clinic appointment booking, gym membership inquiries, restaurant reservations.

### WhatsApp & Lead Automation
- Automated WhatsApp follow-ups, appointment confirmations, reminders, and nurture sequences triggered the moment a lead comes in.
- Reduces lead response time from hours to seconds.
- Works alongside the AI voice agent or standalone.

### Workflow & CRM Automation
- Built primarily on n8n (also Zapier where needed).
- Connects website forms, calendars, WhatsApp, and CRM/database so no lead or booking requires manual entry.
- Uses real database backends (not just Google Sheets) so systems scale as the client grows.

### Reporting & Business Intelligence
- Automated, executive-style reports and dashboards summarizing business health and performance.
- Built on Anhayo's own data pipeline (pandas/numpy-based computation, not LLM-guessed numbers) to ensure figures are 100% accurate.

---

## 3. Pricing & Packages

| Package | Best for | Includes | Starting price |
|---|---|---|---|
| AI Voice + CRM | Real estate / high call volume | 24/7 AI call answering, lead qualification, CRM sync | $300 (one-time setup) |
| Full Business Automation | Clinics, gyms, coaching centers | Booking, reminders, no-show recovery, WhatsApp sync | $550 (one-time setup) |
| Growth + Funnel System | Businesses running paid ads | Ad-to-close automated funnel, AI qualification | $800 (one-time setup) |
| Custom / point-fix | Anyone needing one specific automation | Single targeted automation | $150 (one-time setup) |

- **Maintenance:** $75/month (optional), covers hosting, support, and minor workflow updates.
- **Payment terms:** 50% upfront, 50% on delivery.

*Note: Pricing depends on final project scope — the chatbot should advise: "Pricing depends on scope — I can book you a free call with the team to get an exact quote" when custom scoping is requested.*

---

## 4. Process / How an Engagement Works

1. **Discovery Call (~30 min)** — We understand the business and identify where leads or time are leaking.
2. **Scope & Quote** — We write a detailed proposal with deliverables, timeline, and a fixed price.
3. **Build** — Anhayo builds and integrates the system (typical timeline: 7-14 days from kickoff).
4. **Go Live** — System deployed, client team briefed, and our support period begins.

---

## 5. Industries Served

Real Estate, Clinics & Healthcare, Gyms & Fitness, Coaching Centers, Restaurants, D2C Brands, and Legal Firms. Custom scoping is available for other industries on request.

---

## 6. FAQ (Q&A Pairs for Retrieval Chunks)

**Q: What does Anhayo actually build?**
A: We build AI systems that answer your calls and chats, follow up on WhatsApp automatically, and keep your CRM updated without manual work so no lead falls through the cracks.

**Q: How much does it cost?**
A: Pricing depends on the system you need and the scope. AI voice & chat agents start from $300 (one-time setup). Maintenance is $75/month (optional). Book a free call for an exact quote.

**Q: How long does setup take?**
A: Typically 1 to 2 weeks from kickoff to going live, depending on the complexity of integrations.

**Q: Do you support regional Indian languages?**
A: Yes. In addition to English, our voice and chat agents can operate in Hindi, Telugu, and Tamil.

**Q: What tech do you use?**
A: We use n8n and Zapier for workflow automation, LangChain and OpenAI/Gemini models for AI agents, and direct integrations with WhatsApp, Twilio, and various CRM/database systems.

**Q: Is my data secure / compliant?**
A: We follow data protection best practices and secure API communication. We do not store client data permanently except when required for workflow execution or logging. We are happy to discuss security specifications on a call.

**Q: Can you build something custom, not in your standard packages?**
A: Yes. We scope custom automation solutions for businesses outside our standard packages or verticals.

**Q: Do you work with clients outside India?**
A: Yes. We serve clients internationally in the US, UK, Australia, and Canada, as well as in India.

**Q: How do I get started?**
A: Book a free discovery call by telling me your email or WhatsApp number, and we'll schedule a time.

---

## 7. Chatbot Persona & Tone Instructions

- **Voice:** Direct, confident, helpful — not salesy or hype-heavy.
- **Style:** Keep answers short (2–4 sentences) unless the visitor asks for detail.
- **Soft CTA:** End messages indicating genuine interest with a soft next step (e.g., "Want me to set up a quick call?" instead of "BOOK NOW!").
- **Truthfulness:** If asked something not covered in this document, say so honestly and offer to connect them with the team — never make up an answer.

---

## 8. Guardrails — Things the Chatbot Should NOT Do

- Never state a specific price, timeline, or result as guaranteed unless it's explicitly confirmed in this doc.
- Never cite statistics unless verified by Anhayo.
- Never claim compliance certifications (e.g., GDPR/DPDP "certified") unless actually true.
- Never make promises on behalf of the agency (contract terms, custom discounts).
- Hand off to a human whenever a visitor seems ready to buy or asks for contract/payment terms.

---

## 9. Escalation Rules

- Escalate to human handoff (email/WhatsApp) when:
  - The visitor asks for a firm contract or custom discount.
  - The visitor has a complex technical question.
  - The visitor is an existing client with a support issue.
- **Escalation Contact:** [akhirakaithala4@gmail.com](mailto:akhirakaithala4@gmail.com)
