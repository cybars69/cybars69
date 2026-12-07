<div align="center">

<h1>Arsalan Sheikh</h1>

<p><strong>I build software that holds up. Lately, some of it thinks.<br/>I supervise both.</strong></p>

<p>
  <a href="https://arsalan.sh"><img src="https://img.shields.io/badge/arsalan.sh-1C1A16?style=for-the-badge" alt="Website: arsalan.sh"/></a>
  <a href="https://arsalan.sh/resume/"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-F5D547?style=for-the-badge" alt="Résumé"/></a>
  <a href="https://www.linkedin.com/in/arsalan-a-sheikh/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>
  <a href="mailto:a@arsalan.sh"><img src="https://img.shields.io/badge/a%40arsalan.sh-4C956C?style=for-the-badge" alt="Email: a@arsalan.sh"/></a>
</p>

<img src="https://komarev.com/ghpvc/?username=cybars69&style=flat-square&color=1C1A16" alt="Profile views"/>
<br/>
<sub>A good share of those views are me, checking how this README looks.</sub>

</div>

---

## `$ whoami`

```yaml
name:        Arsalan Sheikh
role:        Forward Deployed Engineer at Gruve, embedded at Bio-Rad
translation: I go where the spreadsheet is
from:        Kashmir
degree:      Electrical Engineering, IIT Hyderabad
uses_degree: to know which end of the laptop charger goes in the wall
also:        Founder & CTO of a tutoring institute since 2020
natural_enemies:
  - final_v3_FINAL_use_this_one.xlsx
  - "it works on my machine"
  - floating-point money
```

I walk into a business, learn how the work gets done, and leave it running on software. Backend, frontend, infrastructure, integrations, and the part where someone has to ask *"wait, why do we print this?"*

---

## What I do all day

```mermaid
flowchart LR
    A["A process held together by<br/>email, Excel and one person<br/>who must never take leave"] --> B["I ask annoying<br/>questions"]
    B --> C["Software"]
    C --> D{"Did it survive<br/>actual users?"}
    D -- "yes" --> E["That person<br/>takes a holiday"]
    D -- "no" --> F["I learn something<br/>and write a blog post"]
    F --> B
```

**9 internal applications shipped or piloted in the first 60 days, across 6 business units.** Approvals, audit trails, procurement, dashboards, and an iPad app for event booths where the Wi-Fi is more of a rumour.

[How that went →](https://arsalan.sh/projects/bio-rad-internal-tools/)

---

## Numbers, because adjectives are free

| What | Before | After | Comment |
|:--|--:|--:|:--|
| Call transcription delay | ~10 s | **under 1 s** | The cloud provider's own team had called the old design the best possible. I was six months into my first job and didn't know I was supposed to agree. |
| Airline pricing batch job | 170 s | **40 s** | It was one big job. Now it's many small jobs with trust issues and a retry queue. |
| Memory for one data job | 10 GB | **800 MB** | Built for 3,000 rows. Received 7 million. Nobody told the dictionary. |
| Manual work per safety notice | 8–10 h | **1–2 h** | Also 50+ manual emails, may they rest in peace. |
| WhatsApp chats handled without staff | – | **95%** | 35 businesses use it daily. The other 5% get a human, who has now had lunch. |
| Video delivery cost per hour watched | managed service | **~99% less** | My estimate at list prices. Yes, I built a streaming pipeline instead of paying for one. Yes, I'm fine. |

---

## Things I've built

Client names are left out, because I enjoy being invited back.

<table>
<tr>
<td width="50%" valign="top">

### 🛒 [A commerce platform](https://arsalan.sh/projects/commerce-platform/)

Every store gets its own Worker, its own data and its own problems. AI assistants can run the shop through **176 tools**, all behind proper permissions, because I've met AI assistants.

House rule: **a billing problem never blocks a checkout.** Your invoice is your business. Your customer's cart is sacred.

</td>
<td width="50%" valign="top">

### 💬 [A WhatsApp booking agent](https://arsalan.sh/projects/booking-agent/)

Version one: an agent framework and eight services.
Version two: one process and plain Python.

Guess which one has **35 businesses** on it. A non-technical owner is set up in **15 minutes**, which is less time than version one took to explain.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎬 [A private video platform](https://arsalan.sh/projects/members-video-platform/)

Upload, queue, ffmpeg, adaptive streaming from 360p to 1080p, AES-128 on every segment, and links tied to the viewer's session.

Copy the link and send it to a friend. Go on. It plays **nothing**.

</td>
<td width="50%" valign="top">

### 🏔️ [A stays marketplace](https://arsalan.sh/projects/hospitality-marketplace/)

For a remote valley in Kashmir. Guests book, hosts get paid, and three separate apps agree on who's sleeping where.

That last part is called distributed consistency. Hosts call it *"not having two families at the door."*

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏥 [A clinic queue system](https://arsalan.sh/projects/clinic-queue-platform/)

Reception desk, waiting-room TVs, online bookings, and token slips that print **without a dialog box**.

I've fought race conditions, OAuth and DNS. The printer was still the final boss.

</td>
<td width="50%" valign="top">

### 🖨️ [A print-shop order board](https://arsalan.sh/projects/work-order-board/)

Most order software adds stages, managers and assignment rules. This one deletes them.

**50 orders a day**, on a workflow so simple that nobody has asked me for a workflow.

</td>
</tr>
</table>

[All the others →](https://arsalan.sh/projects/)

---

## Open source

**[aeo-skills](https://github.com/cybars69/aeo-skills)**: agent skills that check whether ChatGPT, Claude, Gemini and friends can get a clean answer out of your website. SEO, but the reader is a robot and it skims even harder than people do.

**[nonslop-sidebar](https://github.com/cybars69/nonslop-sidebar)**: teaches AI coding agents to build a sidebar a human can use. An entire skill about sidebars. I had seen things.

```bash
npx skills add cybars69/nonslop-sidebar --skill nonslop-sidebar
```

Both are young and have a star count you could call *exclusive*. You can fix that.

---

## Things that broke, documented for your enjoyment

- 🪙 [The invoice that was one paisa off](https://arsalan.sh/blog/the-invoice-that-was-one-paisa-off/). A hundredth of a rupee. I took it personally.
- 🧠 [Built for 3,000 rows, fed 7 million](https://arsalan.sh/blog/ten-gigabytes-to-eight-hundred-megabytes/). A love story between a Python dictionary and all of the RAM.
- 🏗️ [One commerce platform, three architectures in eight months](https://arsalan.sh/blog/one-commerce-platform-three-architectures/). The third one is the good one. I also said that about the second one.
- 🎙️ [Two days to build, three weeks to make it keep up](https://arsalan.sh/blog/streaming-mic-audio-three-attempts/). The most accurate project estimate I've ever published.
- 🔌 [Every product gets an MCP server](https://arsalan.sh/blog/every-product-gets-an-mcp/). Seven servers, and the OAuth bugs they passed around like a cold.
- 🌐 [Diagnosing someone else's outage from the outside](https://arsalan.sh/blog/diagnosing-an-outage-from-outside/). No logs, no access, thirty vantage points, and one theory I had to retract in public, like a gentleman.

[More writing →](https://arsalan.sh/blog/)

---

## The toolbox

<p>
  <img src="https://skillicons.dev/icons?i=python,ts,fastapi,nodejs,express,react,nextjs,astro" alt="Python, TypeScript, FastAPI, Node.js, Express, React, Next.js, Astro"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,rabbitmq,aws,azure,gcp,cloudflare" alt="PostgreSQL, MongoDB, Redis, RabbitMQ, AWS, Azure, Google Cloud, Cloudflare"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=workers,docker,nginx,grafana,prometheus,githubactions,linux" alt="Cloudflare Workers, Docker, Nginx, Grafana, Prometheus, GitHub Actions, Linux"/>
</p>

<details>
<summary><strong>Opinions included at no extra charge</strong></summary>

<br/>

| Tool | Relationship status |
|:--|:--|
| PostgreSQL | Married. |
| Cloudflare Workers | I've put things on there that Cloudflare should probably know about. |
| Python | First love. Still texts. |
| TypeScript | We argue every day and the code is better for it. |
| Redis | "Just a cache", said everyone, shortly before it wasn't. |
| RabbitMQ | Holds my messages. Doesn't judge. |
| Agent frameworks | It's not them, it's the eight services. |
| Claude & Gemini | Talented colleagues. Need supervision. Never take lunch. |
| Kubernetes | Not pictured. Sleeping well. |

</details>

<details>
<summary><strong>House rules</strong></summary>

<br/>

1. Money is an integer. If I see a float near a price, I will leave the room.
2. Every retry needs a limit. This also applies to meetings.
3. The webhook will arrive twice. Plan for it. It's planning for you.
4. An agent gets tools, limits and logs, the same as any intern.
5. If the model can make an expensive mistake, a person clicks the button.
6. The best feature is the one we talked each other out of.
7. "Temporary" is the most permanent word in software.

</details>

---

## The museum

Smaller, older and stranger. Please don't touch the exhibits.

| Exhibit | What it does | Curator's note |
|:--|:--|:--|
| [web-cloner](https://github.com/cybars69/web-cloner) | Clones an entire site's structure | One star. A classic. |
| [word-to-video](https://github.com/cybars69/word-to-video) | Finds a word everywhere in a PDF and makes a video of it | I don't know what these videos are called. I can confirm they exist. |
| [img-channel-splitter](https://github.com/cybars69/img-channel-splitter) | Splits an image into R, G and B | Also one star. A dynasty. |
| [Web-BLE-Img-Transfer-Test](https://github.com/cybars69/Web-BLE-Img-Transfer-Test) | Sends a picture from a browser to an e-paper display over Bluetooth | Because cables were too easy. |
| [creative-art](https://cybars69.github.io/creative-art) | Generative art in p5.js | Maths, but it's having a nice time. |
| Telanon | Anonymous messages | Deceased. Survived by one screenshot. |

---

## FAQ

<details>
<summary>Are you an AI engineer?</summary>
<br/>
I'm a software engineer. Some of the software has opinions now. It still needs a queue, a database and someone to answer for it.
</details>

<details>
<summary>Can you just quickly add…</summary>
<br/>
No. But tell me what you're trying to get done, and there's a decent chance we'll delete something instead.
</details>

<details>
<summary>What's a forward deployed engineer?</summary>
<br/>
An engineer they let talk to people.
</details>

<details>
<summary>What's with the username?</summary>
<br/>
Every engineer ships one decision they can't roll back.
</details>

---

<div align="center">

### Got a process that runs on email, Excel and hope?

That's my favourite kind. **[a@arsalan.sh](mailto:a@arsalan.sh)**

[Website](https://arsalan.sh) · [Work](https://arsalan.sh/projects/) · [Writing](https://arsalan.sh/blog/) · [Résumé](https://arsalan.sh/resume/) · [LinkedIn](https://www.linkedin.com/in/arsalan-a-sheikh/)

<sub>No spreadsheets were harmed in the making of this profile. Several were retired with full honours.</sub>

</div>
