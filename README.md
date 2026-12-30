<h1 align="center">Siddharth Sheth</h1>

<p align="center">
  Third-year Computer Science student at NIT Surat · Class of 2028<br>
  <strong>Open to Summer 2027 internships in software engineering and applied AI</strong>
</p>

<p align="center">
  <a href="https://siddharth-sheth.vercel.app/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/siddharth-sheth-007873319">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:shsheth2006@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/siddharth2512/">LeetCode</a>
</p>

I build **backend systems and full-stack applications**, with a focus on reliability and applied AI. At VaultStack AI, I worked on regulatory search and recommendation systems. I also independently designed and shipped a production platform that a US nursery uses to manage orders, payments and inventory.

## Areas of interest

- **Backend engineering & databases** — Designing APIs and transaction boundaries that keep data consistent when requests overlap, fail or get retried.
- **Distributed systems & reliability** — Understanding how failures spread across services, tracing them through logs and metrics, and verifying that recovery actually worked.
- **Applied AI & information retrieval** — Combining structured queries with semantic search, evaluating retrieval quality and tracing generated claims back to source documents.
- **Full-stack product engineering** — Working directly with users to turn complex workflows into software they can navigate easily, especially when something goes wrong.

> **[ChaosPilot v1.0](https://github.com/siddharth251206/ChaosPilot)** · [Case study](https://siddharth-sheth.vercel.app/project/chaospilot)
>
> In one lab run, all 275 orders succeeded. Checkout was still slow enough to trip the latency alert.
>
> I built ChaosPilot to trace failures like this across services. Go checks Prometheus metrics and groups alerts into incidents. A LangGraph investigator suggests a cause. Recovery needs a policy check and operator approval, then Go verifies it against fresh metrics.

## Engineering work

**VaultStack AI** · AI Engineering Intern · Jun–Oct 2026

- Turned regulatory PDFs into structured PostgreSQL records using FastAPI and LLM extraction. I combined SQL and vector retrieval, then checked citations against the rule IDs each query returned.
- Built a recommendation pipeline that checks rights eligibility before ranking candidates. I wrote 290+ automated tests covering extraction, ranking and budget constraints.

**Fillmore Valley Nursery** · Freelance Full-Stack Developer · 2026

- Independently delivered a Next.js and Supabase platform for a US nursery, from the first sales lead through quotes, orders, payments and inventory.
- Used unique Stripe Checkout session IDs to prevent duplicate ledger entries on retries. PostgreSQL row locks keep concurrent stock updates in sequence, with an audit record in the same transaction.

## Selected projects

| Project | Engineering focus |
| --- | --- |
| [**SkyBuddy**](https://github.com/siddharth251206/SkyBuddy) | Built an offline-first Android airport companion with my team. I worked on the indoor map and A* routing around blocked corridors. |
| [**MindSettler**](https://github.com/siddharth251206/Mindsettler_GWOC-26) | Led a four-person team to build a therapy booking platform in one month. We used database transactions and a unique slot constraint to prevent double bookings. |
| [**ContentFlow Studio**](https://github.com/siddharth251206/GenAI-Content-Creation) | My solo project for drafting articles from uploaded documents. I scoped retrieval to each Firebase user with a separate Pinecone namespace. |

## Recognition

- **PowerMind Hackathon winner** · Our SkyBuddy team placed first out of roughly 70 teams and won ₹1,00,000 at Adani × CDC SVNIT.
- **Amazon ML Summer School 2026** · Selected for a cohort of 3,000 participants.
- **GWOC ’26 runner-up** with MindSettler · **Genesis GenAI Build Challenge finalist** with ContentFlow Studio.

## Around campus

**[ACM NIT Surat](https://acmnitsurat.in/)** · I designed the UI/UX for the entire site and actively maintain it. Most of my development time went into the leaderboard, team finder and admin panel. I also developed APIs, helped shape the backend architecture and set up CI with GitHub Actions.

**[DotSlash 10.0](https://hackatdotslash.co.in/)** · Co-developed the website for ACM NIT Surat’s 30-hour national hackathon.

As a **technical mentor for Genesis 2.0**, I help Track Nebula teams extract data from images, audio and text. We work through how to tell whether a mistake came from the input, preprocessing or the extraction model.
