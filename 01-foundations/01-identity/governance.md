In the Notes I looked at what an identity is and how an identity system works. Here I look at the same ideas through a governance lens: who makes sure identity information stays right, and how an organisation would know it does.

| In the Notes | The governance question |
| --- | --- |
| An identity is a set of attributes | Who makes sure the attributes are correct and current? |
| Identifiers point to one identity | Is every identity unique, and can each one be traced to one person or thing? |
| Workforce, customer, partner, human and non-human identities | Does the organisation know every identity it has, of every type? |
| Claims are only as good as whoever made them | Which source is trusted for each piece of identity information? |
| Only collect what you need | Is the organisation allowed to hold this information, and does it need it? |
| Component 6: governance, monitoring and audit | How does the organisation check that all of the above is still true? |

---

## What identity governance means

In this series, identity governance means the principles, policies, responsibilities and oversight that guide how an organisation manages identities and the information about them.

It helps an organisation answer three questions:

- **What identities exist?** Does it know which people, applications, services and other things have identities in its environment?
- **Who is responsible for them?** Is someone accountable for the accuracy, purpose and management of each identity?
- **Can it show it's in control?** Can it prove that identity information is managed properly and that people are doing their part?

Identity governance is not a technology on its own. It sets the expectations and accountability that identity processes and tools need to support. Identity governance and administration (IGA) tools are one way to run parts of it, and come later in the series.

---

## Why it matters

Identity systems are the foundation for access decisions. If the identity information is wrong, incomplete or nobody's job, those decisions are wrong too, even when every technical check passes.

For example, Ram's record still says he works in HR after he moved to Finance. Every system that trusts that record makes the wrong call about him.

These are not just technical problems. They are questions of ownership, accountability, information quality and risk, which is why they need governing.

---

## How it works

Governance isn't a one-off project. It runs as a cycle:

```mermaid
flowchart LR
  A["Set expectations<br/>principles and policy"] --> B["Assign responsibility<br/>owners and roles"]
  B --> C["Operate<br/>processes and technology"]
  C --> D["Check<br/>evidence and oversight"]
  D --> E["Improve<br/>fix gaps"]
  E --> A
```

Each stage needs someone responsible for it, which is why ownership comes up in every section below.

---

## What to govern

At the foundation level, five areas matter. Each one is the governance side of something in the Notes.

### 1. Know what identities exist

The organisation should keep an inventory: a list of every identity of every type, including non-human ones like service accounts and AI agents, regularly compared with the systems that should create identities, such as HR. An identity nobody knows about can't be governed.

### 2. One identity, one person or thing

Each identity should belong to exactly one person or thing, so every action can be traced back to someone. **Shared accounts** break this, because nobody can tell who did what. **Duplicates** break it too: a contractor who becomes an employee can end up with two identities, and the old one is easily forgotten.

ISO/IEC 27002:2022 (control 5.16) gives the same guidance: one identity per person, shared identities only when necessary and approved, no duplicates, and identities removed when no longer needed.

**Quick check**

```quiz
- q: A finance team uses one shared login to approve payments. What's the main governance problem?
  options:
    - The password is probably too weak
    - Nobody can tell which person approved each payment
    - It uses fewer licences than it should
  answer: 2
  why: One identity should belong to one person. With a shared login, actions can't be traced to an individual, so fraud is harder to detect or prove.
```

### 3. Every identity has an owner and a purpose

Every identity should have a clear purpose and someone accountable for it. Who that is depends on the type of identity:

| Identity type | Who is accountable | What they confirm |
| --- | --- | --- |
| Employee | HR and the employee's manager | The person works here, in this role |
| Contractor or guest | A sponsor: the staff member who asked for them | Why they need access, and until when |
| Customer | The business team that runs the customer service | Which information is collected, and why |
| Non-human (service account, application, AI agent) | A named technical owner | What it's for, which system uses it, and whether it's still needed |

An identity without a known owner or purpose can stay in an environment for years without anyone asking whether it's still needed.

**Quick check**

```quiz
- q: A contractor's account has no end date. Who should confirm whether it's still needed?
  options:
    - The IT helpdesk
    - The sponsor who asked for the contractor
    - HR
  answer: 2
  why: Contractors often aren't in the HR system. The sponsor is accountable for why they need access, and until when.
```

### 4. The right source for each piece of information

An authoritative source is the system trusted as the source of truth for a particular piece of information.

| Information | Possible authoritative source |
| --- | --- |
| Employment status, department | HR system |
| Contractor engagement dates | Contractor or vendor management system |
| Application ownership | Application inventory or service register |

An identity directory may store this information or receive it from another system. That doesn't make the directory the authoritative source for every attribute. A source can be authoritative for one attribute and not another: HR is usually trusted for department, but not for email address, which IT assigns.

The organisation should agree which source is trusted for which information, and take data from that source rather than typing it in by hand.

**Quick check**

```quiz
- q: HR says Ram works in Finance. The directory still says HR. What should happen?
  options:
    - Change HR to match the directory
    - Correct the directory, because HR is the trusted source for department
    - Keep whichever was updated most recently
  answer: 2
  why: HR is the authoritative source for department. The directory receives that data, so it's the directory that's out of date.
```

### 5. Only the personal information that's needed

Identity systems hold personal information: names, contact details, employment details and more. For each attribute, the organisation should be able to answer:

- Why is it collected, and is it actually needed?
- Which systems and people receive it?
- How is it protected?
- When is it deleted or de-identified once it's no longer needed?

Which rules apply depends on whose identity it is:

| Rule | When it applies | What it asks |
| --- | --- | --- |
| *Privacy Act 1988* (Cth), Australian Privacy Principles | Organisations covered by the Act. Many small businesses with an annual turnover of $3 million or less are not. | **APP 3:** collect only what's reasonably necessary. **APP 6:** use and disclose it only for the purpose it was collected for. **APP 11:** protect it, and destroy or de-identify it when it's no longer needed (unless a law says to keep it). |
| Employee records exemption | A private-sector employer handling an employee record, directly related to the employment relationship | That handling is exempt from the APPs. It doesn't cover contractors or customers, and a Fair Work Commission decision took the view that it doesn't cover collecting the information in the first place. |
| GDPR, Article 5(1)(c) | Organisations in the EU, or that offer services to or monitor people in the EU | Data must be adequate, relevant and limited to what's necessary. |

So for a private company's staff identities, collecting only what's needed is mostly good practice. For its customer identities, it's usually the law.

**Quick check**

```quiz
- q: A private company with turnover above $3 million copies every employee's date of birth to all its applications. Which statement is most accurate?
  options:
    - It clearly breaks APP 3 for its employees
    - Handling employee records directly related to employment is generally exempt, so this is mainly a good-practice and security problem
    - The Privacy Act doesn't apply to the company at all
  answer: 2
  why: The employee records exemption generally covers this handling. It's still poor practice, because every extra copy of personal data is one more thing that can leak.
```

---

## Who is responsible

Identity governance involves several parts of an organisation. It is not only an IT job.

A common way to organise this is the Three Lines Model from the Institute of Internal Auditors: the people who run the work (first line), the specialists who set expectations and challenge (second line), and independent assurance (third line).

```mermaid
flowchart TB
  GB["Board<br/>governing body"]
  L1["First line<br/>HR, managers, app owners, IAM and IT"]
  L2["Second line<br/>security, risk and privacy"]
  L3["Third line<br/>internal audit"]
  L1 -->|"accountable to"| GB
  L2 -.->|"advice and challenge"| L1
  L2 -->|"accountable to"| GB
  L3 -->|"independent assurance"| GB
```

| Role | Line | Example responsibility |
| --- | --- | --- |
| Board | Governing body | Sets how much risk is acceptable and holds management to account |
| HR | First | Keep employee records accurate and on time |
| Managers and sponsors | First | Confirm their people and contractors, and what they need |
| Application owners | First | Know who should use their application and why |
| IAM and IT teams | First | Run the identity platforms and processes |
| Security, risk and privacy teams | Second | Set expectations, watch the risks, give advice and challenge |
| Internal audit | Third | Check independently that the arrangements work |

The exact split depends on the organisation's size and structure. A useful way to remember it: **IT may operate the identity technology, but the business must provide the context and accountability needed to make the right identity decisions.**

**Quick check**

```quiz
- q: Who gives independent assurance that identity governance is working?
  options:
    - The IAM team
    - The security team
    - Internal audit
  answer: 3
  why: The IAM team runs the processes (first line) and security sets expectations and challenges (second line). Internal audit is independent of both (third line).
```

---

## Where the rules come from

Not every expectation is a legal requirement. It matters where each one comes from:

| Source | Must the organisation follow it? | Example |
| --- | --- | --- |
| Law | Yes, if it applies | Privacy Act, GDPR |
| Contract | Yes, because it agreed to | A customer contract that requires ISO/IEC 27001 certification |
| Standard | Only if the organisation adopts it | ISO/IEC 27001:2022, whose control 5.16 requires the full lifecycle of identities to be managed. A certified organisation decides which controls apply, based on its risks, and records why. |
| Internal policy | Yes, for staff, once approved | The organisation's own access control policy |

The organisation writes its expectations down at three levels:

| Document | What it does | For identities, for example |
| --- | --- | --- |
| Policy | Says what must happen, approved by management | Every identity is unique, owned and traceable |
| Standard | Makes the policy measurable | The attributes that must be recorded, and the authoritative source for each |
| Procedure | Says step by step how to do it | How to register a new service account and its owner |

---

## What can go wrong

| What's missing | What happens | Impact on the organisation |
| --- | --- | --- |
| No inventory of identities | A forgotten guest account stays active for months | Unauthorised access that nobody notices |
| A shared account | Several people use one login, such as a finance team account | Nobody can tell who approved a payment; fraud is harder to detect or prove |
| No owner for a service account | Its owner leaves and nobody takes over | Nobody notices when it's misused, and nobody can safely change it |
| No agreed source for department | The directory still shows Ram in HR | Wrong access decisions; the problem only shows up in an audit |
| Extra personal data on every account | Dates of birth are copied to every application | A bigger breach if any one application is compromised, and a possible privacy breach |

The detailed risks for each part of an identity system come in later topics.

---

## What good looks like

For each area, this is what should be in place. The last two columns separate two different checks: whether the arrangement exists on paper (design), and whether it actually works over time (operation).

| Objective | What should be in place | Shows it's designed | Shows it works |
| --- | --- | --- | --- |
| Know what identities exist | An inventory, regularly compared with HR and the contractor system | Inventory; agreed comparison schedule | Comparison results each period; unmatched accounts followed up |
| One identity, one person or thing | Shared accounts only with approval; duplicates looked for | Approved list of shared accounts | Checks for duplicates; shared-account use records |
| Every identity has an owner and purpose | Owner and purpose recorded for every identity | Owner field required in the register | Share of identities with a current owner; owners confirming each year |
| The right source for each attribute | Agreed sources; data fed from them | Documented list of authoritative sources | Mismatches between systems found and fixed |
| Only the information that's needed | A register of attributes, why each is held and where it goes | Attribute register with purposes | Attributes removed when not needed; deletion records |

A policy or register on its own doesn't prove anything is happening. My Topic 1 lab tries some of these checks on XYZ's data.

**Quick check**

```quiz
- q: XYZ has a written procedure to compare accounts with HR every month. An auditor finds it was last run in March. What kind of problem is this?
  options:
    - "A design problem: the procedure is wrong"
    - "An operating problem: the procedure exists but isn't being followed"
    - No problem, because the procedure is written down
  answer: 2
  why: The design would work if followed. It isn't happening consistently over time, which is an operating problem.
```

---

## Ideas I keep separate

| These two | The difference | Example |
| --- | --- | --- |
| Risk and control | A risk is what could go wrong. A control is what reduces it. | Risk: a forgotten account is misused. Control: compare accounts with HR every month. |
| Owner and operator | The owner is accountable for the decision. The operator runs the system. | The manager owns Ram's access. IT runs the directory. |
| Preventive and detective | Preventive stops a problem happening. Detective finds it afterwards. | Requiring an owner before a service account is created (preventive). Finding accounts with no owner (detective). |
| Design and operation | Would it work as written? Does it actually work over time? | A comparison process is written down (design). It ran every month and the gaps were fixed (operation). |

---

## Where this goes deeper

| Later topic | The governance question it picks up |
| --- | --- |
| Identity lifecycle, identifiers and proofing | Is access added, changed and removed on time when people join, move and leave? |
| Authentication and MFA | Is the strength of sign-in matched to the risk? |
| Authorisation and access control | Does everyone have only the access they need, and no conflicting duties? |
| Privileged access management | Who holds powerful access, and is its use recorded and checked? |
| Non-human identities | Does every service account and AI agent have an owner, a purpose and an end date? |
| Identity governance and administration | Are access reviews done, acted on and evidenced? |


---

## References

- European Union. (2016). *Regulation (EU) 2016/679 of the European Parliament and of the Council of 27 April 2016 (General Data Protection Regulation)*. Official Journal of the European Union, L 119. https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679
- IDPro. (n.d.). *IDPro Body of Knowledge*. Retrieved November 30, 2026, from https://idpro.org/body-of-knowledge/
- Institute of Internal Auditors. (2026). *Assurance and advice in support of effective governance: Three Lines Model* [Statement of position]. https://www.theiia.org/en/resources/statements-of-position/
- International Organization for Standardization & International Electrotechnical Commission. (2022). *Information security, cybersecurity and privacy protection – Information security controls* (ISO/IEC 27002:2022).
- International Organization for Standardization & International Electrotechnical Commission. (2022). *Information security, cybersecurity and privacy protection – Information security management systems – Requirements* (ISO/IEC 27001:2022).
- International Organization for Standardization & International Electrotechnical Commission. (2025). *Information security, cybersecurity and privacy protection – A framework for identity management – Part 1: Core concepts and terminology* (ISO/IEC 24760-1:2025). https://www.iso.org/standard/87485.html
- Office of the Australian Information Commissioner. (2015). *Employee records exemption*. https://www.oaic.gov.au/privacy/privacy-guidance-for-organisations-and-government-agencies/organisations/employee-records-exemption
- Office of the Australian Information Commissioner. (n.d.). *Read the Australian Privacy Principles*. Retrieved November 30, 2026, from https://www.oaic.gov.au/privacy/australian-privacy-principles/read-the-australian-privacy-principles
- *Privacy Act 1988* (Cth). https://www.legislation.gov.au/C2004A03712/latest/text