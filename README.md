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

I started with web design. I still love getting the details of an interface right, but working on a client’s order platform got me interested in what happens behind the checkout button. What if two people buy the last item at once? What if the payment goes through and the response never arrives?

Those questions led me to **distributed systems, database transactions and reliability engineering**. I’m also interested in how to check an AI-generated answer against its sources.

> **Currently building · [ChaosPilot](https://siddharth-sheth.vercel.app/project/chaospilot)**<br>
> I’m learning Go by building a control API and simulated order and payment services. I can trace requests across services and distinguish timeouts from explicit failures. Next I want to inject faults with Toxiproxy and measure how quickly Prometheus metrics reveal a problem.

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

I co-developed the [ACM NIT Surat](https://acmnitsurat.in/) and [DotSlash 10.0](https://hackatdotslash.co.in/) websites with Aayush Prasad. I maintain the chapter site and set up its GitHub Actions CI.

As a **technical mentor for Genesis 2.0**, I help Track Nebula teams extract data from images, audio and text. We work through how to tell whether a mistake came from the input, preprocessing or the extraction model.
