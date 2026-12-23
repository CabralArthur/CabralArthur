# Arthur Cabral

**Senior Full-Stack Software Engineer** · Recife, Brazil (UTC-3)

I build and run production web systems for payments, healthcare and banking. In 5+ years I've gone from junior engineer to technical lead, working mainly with TypeScript, React, Node.js and PostgreSQL.

[Portfolio](https://arthurcabral.com.br) · [Resume](https://arthurcabral.com.br/cv/arthur-cabral-cv.pdf) · [LinkedIn](https://www.linkedin.com/in/cabralarthur/) · [Email](mailto:arthurcabral.dev@gmail.com)

## Selected engineering work

### Amigo Pay: payments for medical clinics

Clinics ran their payments through manual processes. I was a core engineer on the platform that moved them into the clinic's own software: PIX, bank slips and card terminals, with each payment tied to a patient and an appointment.

Payment status had to stay correct across several financial providers. I planned, built and launched the in-clinic payment terminal, and worked on provider integrations, webhooks and polling, reconciliation, and role-based access and one-time passwords on sensitive operations.

**R$ 7.5M in total payment volume in the platform's first year, and over R$ 23M (about US$ 4M) through the terminal to date**, inside a product used by 200+ clinics. The platform also helped close a strategic contract that increased the company's monthly revenue by 30%.

### Datamétrica: real-time assistant for Banco do Brasil's contact center

Contact-center agents need a reliable answer while the customer is still on the line. I lead the architecture of the assistant that gives them one, with its source, and I'm the technical lead for a team of 13 engineers.

I designed the hybrid search inside PostgreSQL with pgvector instead of adding a separate vector database, which lowered infrastructure cost and kept the system on a single stack. An event-driven pipeline generates answers during the call.

**Average handle time is down 8%.**

### Independent work

- **[Vobbi](https://vobbi.com.br):** AI phone agents that answer calls, query company systems and hand off to a person. I built the whole product alone, including database-level tenant isolation and telephony over Twilio or SIP.
- **[RetailVolts](https://www.retailvolts.com/):** co-founder and engineer. It started with sentiment analysis of social media posts about stocks (my undergraduate thesis) and now builds LLM and n8n pipelines that structure company content so ChatGPT and Perplexity can cite it.

Most of this code is private. I'm glad to walk through the design decisions on a call.

## Tools I use most

**Product:** TypeScript, React, Next.js, Node.js, NestJS, Python, FastAPI<br>
**Data and infrastructure:** PostgreSQL, Redis, MongoDB, AWS, Docker, GitHub Actions<br>
**AI features:** RAG, pgvector, OpenAI and Claude APIs

I'm open to full-time remote roles and work in English every day.
