# Eric White | PMP | CISM | ITIL | CSM

**Director, Technical Program Management**  
TPM for AI, Cloud Infrastructure & Security  
San Francisco Bay Area | [edwhite@gmail.com](mailto:edwhite@gmail.com) | [LinkedIn](https://www.linkedin.com/in/edwhite)  
Open to: Remote · Hybrid · SF Bay Area (on-site)

## What I've Delivered

- **Encryption at platform scale:** drove encryption coverage from 10% to 80%+ across 100+ engineering teams and 300+ services at Salesforce ([what stalled it, and what moved it](https://github.com/ChefPlex/learning-notes/blob/main/lessons-from-large-scale-encryption-programs.md))
- **Faster fixes:** cut mean time to remediate critical vulnerabilities from ~30 days to ~10 across 300+ platform services ([how the time came down](https://github.com/ChefPlex/security-program-playbooks/blob/main/vulnerability-remediation-runbook.md))
- **A regulatory deadline met:** took the EU Digital Services Act program to go-live ahead of the February 2024 enforcement date, with status to executive leadership and briefings to the board three or four times a year
- **Program management where there was none:** built it in Salesforce's cryptography group ([how](https://github.com/ChefPlex/learning-notes/blob/main/building-program-management-where-there-was-none.md)), then defined the TPM operating model adopted across 10+ engineering orgs
- **People:** led a 15+ TPM practice at Taos, owning reviews, compensation recommendations and escalations ([how I ran it](https://github.com/ChefPlex/learning-notes/blob/main/running-a-tpm-practice.md))
- **Audits carried through:** at Talamel, a signed SOC 2 Type I and a delivered Type II attestation, both with no exceptions, and a stalled HIPAA effort completed

## Start Here

If you read three things, read these. They are first-hand: what happened, what I got wrong, and what I changed.

1. [Lessons from large-scale encryption programs](https://github.com/ChefPlex/learning-notes/blob/main/lessons-from-large-scale-encryption-programs.md): what actually stalled a 300-service program, and what moved it
2. [Building program management where there was none](https://github.com/ChefPlex/learning-notes/blob/main/building-program-management-where-there-was-none.md): the cryptography group, from no process to on-time delivery
3. [agent-guardrails](https://github.com/ChefPlex/agent-guardrails): three checks for AI agent workflows, tested, and what each cannot catch

Then, by what you need:

- [Rescuing work that is off track](https://github.com/ChefPlex/tpm-templates/blob/main/rescuing-work-that-is-off-track.md): baseline, negotiate, rebaseline
- [Building the TPM function](https://github.com/ChefPlex/tpm-templates/blob/main/building-the-tpm-function.md): hiring and placing your first TPMs
- [Program status reporting framework](https://github.com/ChefPlex/program-reporting-frameworks/blob/main/program-status-reporting-framework.md): status an executive can act on
- [**I need to…**](https://github.com/ChefPlex/tpm-templates/blob/main/PORTFOLIO-GUIDE.md): a reading path for your situation, across every repo

## About Me

I run technical delivery. When a company doesn't have a delivery function, I build it.

I led platform security programs spanning 100+ engineering teams across AWS and GCP. That work included encryption modernization, PKI, TLS hardening, HSM key lifecycle, regulatory execution, and the slow practical work of keeping large groups aligned when the stakes are real. Before that, more than ten years of infrastructure delivery: data centers, server and storage migrations, and network rollouts.

With AI, I now build what I used to manage, taking an idea all the way to something people use: a working prototype on my own, or production with a team. I also speak the language fluently enough to challenge architectural decisions, write a useful runbook, ask the awkward risk question, and keep engineering, security, compliance, and leadership pointed at the same outcome.

The rest of the time: glass artist, chef, wine person, cat herder.

> A human being should be able to change a diaper, plan an invasion, butcher a hog,
> conn a ship, design a building, write a sonnet, balance accounts, build a wall,
> set a bone, comfort the dying, take orders, give orders, cooperate, act alone,
> solve equations, analyze a new problem, pitch manure, program a computer,
> cook a tasty meal, fight efficiently, die gallantly. Specialization is for insects.
>
> Robert A. Heinlein

The point is range: learn broadly, work competently across domains, and do not confuse narrow specialization with capability.

## About This Account

This is a working portfolio of things I have built, taught, used, or am actively turning into something reusable.

Some of it is AI-assisted by design. That is part of the point.

AI is useful for speed: drafting, structure, code, cleanup, synthesis, and repeatable workflows. It is not a replacement for taste, judgment, domain knowledge, or deciding what is worth publishing.

The bar is simple: if it would not help someone do the work better, it should not be here.

## How I Actually Work

This is the part that does not fit on a resume, so it lives here.

I run my own agent stack. Not a chatbot I ask things, a set of scheduled jobs that produce a morning briefing, triage seven inboxes, stage drafts I review before anything sends, and roll the week up on Sundays. Every run logs cost, duration, token usage, step count, and a failure category into SQLite, because "did it run" and "was it any good" are different questions and only one of them is easy.

The interesting part is not the agents. It is the checking around them.

Before I trust what an agent generates, it passes the deterministic checks that fit that workflow: banned phrases, house style, whether a claim can be traced to a source, whether a PDF actually parses the way an applicant tracking system will read it. Those checks are plain code with tests, not more AI, and each one covers a named failure, not correctness as a whole. When an AI-assisted workflow goes wrong it usually goes wrong confidently, and a second model agreeing with the first is not verification.

A few working rules that came out of getting this wrong:

- **A write path that works is not evidence the read path does.** I have found several controls that were documented, believed live, and doing nothing. A checkbox in a task list is not evidence either half works.
- **A check that has never caught anything is a check nobody has verified.** Three of my columns were read faithfully every day from a table nothing ever wrote to, so the check on them never once failed.
- **When a claim will not settle, check whether it is true before arguing about whether it is allowed.** Cost me three days once, on a line that turned out to describe something that never happened.
- **The rule and the mechanism both existing does not mean they cover the same ground.** I had a style rule enforced on my resume for months while the repos strangers actually read went unchecked.

Same principle as the program work: the plan is not the job, making sure the right thing actually happens is the job. Agents just made it cheaper to find out when it did not.

The stack itself is private, since it is wired into my calendar, mail, and finances. The reusable parts get published here. Three of those checks are in [agent-guardrails](https://github.com/ChefPlex/agent-guardrails). How the stack is put together, and which parts are live, is in [A Personal Agent Stack](https://github.com/ChefPlex/tpm-lab/tree/main/personal-agent-stack).

## What I Work On

```text
Program Management   Building the TPM function, cross-org delivery across 100+ teams, executive reporting, portfolio governance
Infrastructure       Data center and site build-out, server and storage migration, network rollouts, Active Directory and LDAP
Cloud & Platform     AWS, GCP, multi-cloud security, platform adoption and enablement
Platform Security    Encryption in transit and at rest, PKI, HSM, TLS modernization
AI                   AI readiness and governance programs, hands-on AI-native delivery and automation
Trust & Compliance   SOC 2, HIPAA, EU Digital Services Act, Election Support
```

## What You'll Find Here

This account is where I share TPM artifacts, templates, tools, examples, and working notes built or refined through real program work.

Not sure where to start? [**I need to…**](https://github.com/ChefPlex/tpm-templates/blob/main/PORTFOLIO-GUIDE.md) gives a short reading path for your situation, across all of these repos.

| Repo | What It Is |
|:---|:---|
| [agent-guardrails](https://github.com/ChefPlex/agent-guardrails) | Three checks for AI agent workflows that refuse to report a pass they did not earn. A prompt-injection alarm that says plainly it is an alarm and not a defense, a way to catch what a coverage check never counted, and a wrapper around an eval runner (promptfoo) that reports the spread instead of one number |
| [ai-automations](https://github.com/ChefPlex/ai-automations) | Prompts I actually use, and the frameworks for deciding how much AI belongs in a piece of work at all. Includes [frameworks](https://github.com/ChefPlex/ai-automations/tree/main/frameworks) - a 5-tier AI execution maturity model, from human-only to AI-only, where maturity means the right tier rather than the highest, for deciding how much AI belongs in a given activity, the method for mapping a company's work against it, a 19-role 8-phase multi-agent delivery framework, and a tool decision matrix sequenced by return rather than hype. Also the [enterprise RAG program](https://github.com/ChefPlex/ai-automations/tree/main/ai-programs/enterprise-rag-program) - running retrieval as a program rather than an AI experiment |
| [infrastructure-program-playbooks](https://github.com/ChefPlex/infrastructure-program-playbooks) | What I'd hand a TPM taking over a data center, migration, directory or network program in their first week |
| [learning-notes](https://github.com/ChefPlex/learning-notes) | A public notebook. Some of it will turn out to be wrong, which is rather the point |
| [program-reporting-frameworks](https://github.com/ChefPlex/program-reporting-frameworks) | How to write a status report an executive can act on, and a steering deck that forces a decision |
| [security-program-playbooks](https://github.com/ChefPlex/security-program-playbooks) | What I'd hand a TPM taking over an encryption or compliance program in their first week. Includes [enterprise RAG security](https://github.com/ChefPlex/security-program-playbooks/tree/main/enterprise-rag-security) - trust boundary, permission-aware retrieval, and a prompt injection threat model |
| [tpm-lab](https://github.com/ChefPlex/tpm-lab) | Where I work on new projects and new frameworks for running them, and on how to get them done. First drafts: a post-quantum cryptography migration across a large enterprise, what one more change does to the finish date and the cost, optimizing a PMO the business wants more from, running a contract engagement as the vendor, and [testing a small RAG system I run](https://github.com/ChefPlex/tpm-lab/tree/main/running-a-small-rag), weak results included. Also live, not a draft: [a personal agent stack](https://github.com/ChefPlex/tpm-lab/tree/main/personal-agent-stack), run like a program |
| [tpm-templates](https://github.com/ChefPlex/tpm-templates) | The documents a program actually needs, kickoff to close-out, with notes on how each one usually fails |
| [teaching-notes](https://github.com/ChefPlex/teaching-notes) | Explaining technical things to people who don't do them for a living, including the project management course I wrote and taught at Year Up. Slides, handouts, and what actually landed |
| [tpm-toolbox](https://github.com/ChefPlex/tpm-toolbox) | The tools I kept using after the program ended: a tested status-report generator that records which Slack sources it read, and the Slack crawler skill |

Outside the TPM world:

| Repo | What It Is |
|:---|:---|
| [food-wine-farms](https://github.com/ChefPlex/food-wine-farms) | Regional food and wine guides, built and shipped solo. Chef-curated, not scraped |
| [GlassART](https://github.com/ChefPlex/GlassART) | The shop table at Public Glass, written down. The finished work is at artglasssf.com |

## Career Snapshot

### Talamel Health Technologies

**VP of Technical Execution and Innovation (Fractional)**  
June 2026 to present (part-time alongside my last months at Salesforce, which ended in August 2026)

- Directs product execution with the CEO and CTO, from commitment to release
- Designed a 5-tier AI governance framework for a healthcare AI startup, covering a PHI-aware tool decision matrix and a compliance-sequenced adoption roadmap across HIPAA, SOC 2 Type I/II, and BAA chain logic
- Ran parallel SOC 2 and HIPAA audit cycles end to end, from findings through to working directly with the external auditor: took over a SOC 2 Type I already under way and carried it to a signed report, ran the Type II observation window from its June 1 start to a completed audit in September and a delivered attestation with no exceptions, and recovered and completed a stalled HIPAA effort that had no owner
- Led a four-lens codebase audit of the flagship product (architecture, security, backend, QA), surfacing and prioritizing 21 confirmed and 5 plausible issues
- Put AI QA agents into use at the startup, auditing requirements-to-code traceability across three systems; they come from a multi-agent software delivery framework I built on my own (19 roles, 8 phases, tier-selection logic, audit trails)

### Salesforce

**Director, Technical Program Management**  
April 2018 to August 2026

- Drove platform-wide encryption coverage from 10% to 80%+ across 100+ engineering teams and 300+ distributed services, and took one major customer's scope to 97% volume encryption across ~32,000 nodes
- Led TLS 1.3 modernization in two sequenced workstreams, retiring 90% of legacy TLS 1.0/1.1 endpoints across 100+ services
- Ran Platform Security's program governance across 20 programs, 100+ engineering teams and 300+ distributed services, coordinated without direct authority
- Established program management from the ground up in the cryptography group, which had none, and moved it to on-time delivery within 6 months
- Defined the TPM operating model adopted across 10+ engineering orgs, covering intake, status, risk, dependency and escalation
- Drove domain verification controls with a very small engineering team, owning the customer communication needed to land a required control on an existing customer base, highest-risk accounts first
- Directed the EU Digital Services Act (DSA) program to go-live ahead of the February 2024 enforcement deadline, holding response SLAs of 24 hours to 7 days by item type, owning transparency reporting to the EU, with status to executive leadership and the same briefings to the board of directors three or four times a year, on progress and on how the company would meet its ongoing DSA obligations
- Ran Election Support readiness programs across several federal and international election cycles
- Cut mean time to remediate (MTTR) for critical vulnerabilities from ~30 days to ~10 across 300+ platform services
- Ran certificate issuance and secure key lifecycle programs on enterprise HSM infrastructure for a global customer base of 150,000+ organizations, and cut the services needing audit evidence collection from 49 to 5
- Mentored and onboarded 8 to 10 technical program managers across Salesforce
- Recovered an at-risk contract renewal with a major enterprise customer as the escalation point for their security inquiries. The customer renewed

### Taos, an IBM Company

**Senior Technical Program Manager (TPM) / Practice Lead**  
2011 to 2018, with a 2011 to 2013 stint at Restoration Hardware (below)

- Led the Technical Program Manager (TPM) practice: 15+ senior consultant TPMs across multiple clients, owning annual reviews, compensation recommendations and the escalation path
- Managed a $10M+ portfolio across HIPAA, PCI, and SOX programs
- Brought three Blue Shield infrastructure projects in on time; the largest was $7.6M
- Ran a two-year HIPAA and PCI compliance program for City National Bank, to the client's own release calendar and change control
- Supported clients including Salesforce, City National Bank, UCSF, Dolby, Restoration Hardware, and Blue Shield, and owned the dates without owning any of the orgs: each client ran its own release calendar, change control and definition of done
- Security Lead and Project Manager at Kabam (2011): baselined technical operations first, then ran a whole-company security review as a program, wrote the security policy and a 22-page incident response plan, and moved www.kabam.com to HTTPS
- Led infrastructure, compliance, and security-oriented delivery work across client environments
- Hired from the engagement by Restoration Hardware as IT Operations Manager (2011 to 2013), directing technical operations across infrastructure, enterprise applications and security and managing a team of 5, then returned to Taos

### Safeway

**Senior Technical Project Manager**  
2009 to 2011

- Delivered a $2M+ data center storage modernization across SAN infrastructure and fabric upgrades (Brocade, EMC VMAX/VPLEX) in two data centers
- Delivered $1.5M in enterprise network upgrades supporting a 1,100-store electronic pharmacy rollout
- Integrated Safeway.com infrastructure into the primary and disaster-recovery data centers
- Ran the Active Directory upgrade across 41 domain controllers, retiring 28 along the way

### Bar Association of San Francisco

**Director of Information Technology**  
2005 to 2009

- Led enterprise IT operations, infrastructure architecture, vendor management, and strategic technology planning for 8,000 members, on a $1M annual budget with a team of 3
- Rebuilt the membership application: data entry got 25% faster, and it saved $100,000 a year
- Migrated member management from Avectra to iMIS across SQL, ASP.NET and Crystal Reports, and mentored the IT staff through the cutover

## Certifications

- **Certified Information Security Manager (CISM)**, [ISACA](https://www.isaca.org/credentialing/cism) ([verified credential](https://www.credly.com/badges/c365d4a6-3195-4ee2-b374-49930f47ad48/public_url))
- **Project Management Professional (PMP)**, [Project Management Institute](https://www.pmi.org/certifications/project-management-pmp) ([verified credential](https://www.credly.com/badges/b9708c4d-7a45-4e74-b25b-393ab638541e/public_url))
- **ITIL Foundation Certificate in IT Service Management**, [AXELOS](https://www.axelos.com/certifications/itil-service-management)
- **Certified ScrumMaster (CSM)**, [Scrum Alliance](https://www.scrumalliance.org/get-certified/scrum-master-track/certified-scrummaster) ([member profile](https://www.scrumalliance.org/community/profile/ewhite25))

## Training

- **SANS LDR553, Cyber Incident Management**, Security West 2026, [The SANS Institute](https://www.sans.org) ([verified badge](https://www.credly.com/badges/95e7a1e5-6826-4a8c-affa-47c2296189f2/public_url)) ([course notes](https://github.com/ChefPlex/learning-notes/blob/main/sans-ldr553-course-notes.md))

## Currently Thinking About

- How AI/ML security programs are maturing, and where they are still chaotic
- Retrieval systems as enterprise programs, and why the permission model is the architecture decision everyone defers
- How to evaluate an agent's output when there is no gold-standard answer to compare it against
- The TPM role in platform reliability versus pure delivery execution
- Making cryptographic compliance tractable for non-security engineering teams
- How to run the post-quantum migration across a very large enterprise, and how to optimize a PMO the business wants more from
- How to use AI to speed up program work without outsourcing judgment
- How to build tools that people actually use when the program is messy

## Working Principle

The job is not just to write the plan.

The job is to make sure the right work happens, by the right people, at the right time, with enough clarity that everyone understands why it matters.

Open to conversations about TPM leadership, platform security, AI-assisted execution, and program management at scale.

Always happy to connect on [LinkedIn](https://www.linkedin.com/in/edwhite).
