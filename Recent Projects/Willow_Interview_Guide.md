# Willow — Interview Revision Guide

> **Last updated:** 2026-12-20 · **Client:** Pearson (through MagicEdtech, Jan 2024 – Apr 2026)
> **On my resume as:** "Willow: Learning Framework and Learning Objective Management system"
> Some facts are still missing. Fill in [1.5 Facts to fill in](#15-facts-to-fill-in) first.

**How to use this doc**
- **30 minutes before an interview:** Part 1 (pitch) → Part 7 cheat sheet → top 5 questions.
- **Full revision (2 hours):** read Parts 1–5 in order, then cover the answers in Part 6 and speak them aloud.

**Legend**

| Mark | Meaning | In the interview |
|---|---|---|
| ✅ | Confirmed: from my memory or resume | Say it as fact |
| 🧩 | Typical design for this kind of system, **not confirmed** for Willow | Say "a common way to do this is…" or confirm it first |
| ❓ | I need to fill this in | Say "I don't remember the exact detail" |
| 💬 | A line to speak aloud | Uses confirmed facts, or is worded as "I would" |

> ⚠️ **Client confidentiality:** describe the problem, your work and general patterns. Don't share Pearson code, internal URLs, real data or screenshots. If pushed, say: *"I can't share client internals, but I can explain the design approach."*

---

## Table of contents
1. [Part 1 — Pitch, role & key facts](#part-1--pitch-role--key-facts)
2. [Part 2 — Domain: frameworks, objectives & standards](#part-2--domain-frameworks-objectives--standards)
3. [Part 3 — Architecture](#part-3--architecture)
4. [Part 4 — Component deep dive](#part-4--component-deep-dive)
5. [Part 5 — Trade-offs & what I would improve](#part-5--trade-offs--what-i-would-improve)
6. [Part 6 — Interview Q&A bank & STAR stories](#part-6--interview-qa-bank--star-stories)
7. [Part 7 — Cheat sheet & revision log](#part-7--cheat-sheet--revision-log)

---

# Part 1 — Pitch, role & key facts

## 1.1 The 30-second pitch
> 💬 "Willow was one of the services in Pearson's microservices platform. It managed **learning frameworks** and **learning objectives**: in simple words, what a student should learn, in what structure and in what timeframe. I built APIs for it with **NestJS** and **DynamoDB**. Two problems made it interesting. First, curriculum standards get updated over time, so we had to **compare deeply nested JSON** to see what changed. I wrote the utilities for that, and they cut debugging and validation time by about 40%. Second, objectives link to each other **many-to-many**, even across frameworks, and we used **AI search** to find likely matches."

## 1.2 The 2-minute version (problem → solution → architecture → challenge → result)
1. **Problem:** Learning content has to follow a curriculum. Curricula are large, nested, different in each school system (US, UK), and revised from time to time.
2. **Solution:** One service, Willow, that owns the frameworks and objectives, so other Pearson services can work with it instead of each keeping its own copy.
3. **Architecture:** Next.js and NestJS, data stored as JSON in DynamoDB, sign-in through OpenID Connect with Microsoft login, Jenkins for CI/CD and CloudWatch for monitoring.
4. **Challenges:**
   - Finding what changed between two versions of a deeply nested JSON framework.
   - Linking related objectives without making someone search through all of them.
5. **Result:** Debugging and validation time fell by about 40% with the diff utilities, and the refactored core modules were easier to maintain.

## 1.3 My role & ownership
- ✅ Developed APIs for learning frameworks and learning objectives.
- ✅ Engineered the utility functions that diff deeply nested JSON.
- ✅ Refactored core modules for maintainability and performance.
- ✅ Led code reviews and joined system design discussions (across all four projects: H5P, ELM, AIP, Willow).
- ❓ Team size, time spent on Willow, and which modules were mine alone.

> ⚠️ Say "**I** built" only for the first three. For login, AI search and the overall architecture, say "**we** used" unless you built that part yourself.

## 1.4 Key facts — know these by heart
| What | Value | Status |
|---|---|---|
| Client | Pearson (education company) | ✅ |
| Type | One service among many microservices | ✅ |
| Owns | Learning Frameworks (LF) and Learning Objectives (LO) | ✅ |
| Backend / frontend | NestJS / Next.js | ✅ |
| Database | DynamoDB, LF and LO kept as JSON | ✅ |
| LO structure | Nested inside a framework | ✅ |
| LO links | Many-to-many, within one LF or across LFs | ✅ |
| Link suggestions | AI search narrows down the candidates | ✅ |
| Standards | Fetched as JSON, compared with the previous version | ✅ |
| Login | OpenID Connect → Microsoft login → authenticator app | ✅ |
| CI/CD, monitoring | Jenkins, CloudWatch | ✅ |
| Measured result | ~40% less debugging and validation time | ✅ |

## 1.5 Facts to fill in
Most important first. Update the tables and 💬 lines when you remember.

| # | Question | Where it matters | My answer |
|---|---|---|---|
| 1 | Which AI search was it: **Azure AI Search**, OpenSearch, or embeddings and a vector DB? | 4.4, Q15 | ❓ |
| 2 | Where does the **40%** come from? What was the time before and after? | 4.3, Q10 | ❓ |
| 3 | Were the diff utilities used to compare old and new **standards**, or other JSON as well? | 4.3, Story 1 | ❓ |
| 4 | Which 3–5 endpoints did I build? | 4.1 | ❓ |
| 5 | DynamoDB: one table or several? Any keys or GSIs I remember? | 4.2, Q6 | ❓ |
| 6 | Who used the UI: curriculum specialists, content authors, admins? | 2.1, Q1 | ❓ |
| 7 | Which services did Willow talk to, and how: REST, events, queues? | 3.2, Q18 | ❓ |
| 8 | Where did the standards JSON come from? | 2.3 | ❓ |
| 9 | What was wrong in the modules I refactored, and what improved? | Story 3 | ❓ |
| 10 | Team size, how long I was on it, whether it was live | 1.3, Q25 | ❓ |

---

# Part 2 — Domain: frameworks, objectives & standards

Interviewers won't know this domain. Explain it in two sentences before any technical talk.

## 2.1 The two main concepts
- **Learning Framework (LF)** ✅: the structured plan of what a student has to study, with a **timeframe** to complete it.
- **Learning Objective (LO)** ✅: one item inside that plan. LOs are **nested**, like chapters and sub-chapters.

A made-up example:
```
LF: Grade 5 Mathematics                      (timeframe: one school year)
 ├── LO: Fractions
 │    ├── LO: Understand equivalent fractions  ◄── linked ──┐
 │    └── LO: Add fractions with unlike denominators        │
 └── LO: Decimals                                           │
      └── LO: Convert fractions to decimals                 │
                                                            │
LF: Grade 6 Mathematics                                     │
 └── LO: Ratios                                             │
      └── LO: Describe equivalent ratios  ◄─────────────────┘
```

> 💬 "Think of a framework as the syllabus for a subject and a timeframe, and objectives as the nested topics inside it. 'Add fractions with unlike denominators' is an objective inside 'Fractions', inside Grade 5 Maths."

## 2.2 Two different relationships
This is the key insight of the data model. Say it early.

| | Hierarchy (nesting) | Links |
|---|---|---|
| Question it answers | Where does this LO sit? | What is this LO related to? |
| Shape | Tree: parent → children | Graph: many-to-many |
| Scope | Inside one LF | Same LF **or another LF** |
| Example | Fractions → Equivalent fractions | Equivalent fractions ↔ Equivalent ratios |

> 💬 "The nesting is a tree, but the links form a graph. The nested data reads naturally as JSON. The links don't belong inside the tree, because one objective can relate to many others, even in another framework."

## 2.3 Why standards change
- ✅ School systems such as the US and the UK have predefined standards that are updated from time to time.
- ✅ We fetched them as JSON and compared them with the previous version to see what changed.
- Background: in the US, standards are adopted **state by state** (many are based on Common Core). England has a **National Curriculum** organised in **key stages**.
- 🧩 There is an industry format for exchanging standards as JSON: **CASE** (Competencies and Academic Standards Exchange, from 1EdTech). It has a framework document, its items, and associations between items, which is very close to LF, LO and links. ❓ Don't claim Willow used it unless you confirm it.

**Why a change matters:** if an objective is removed or reworded, the links and content that depend on it may be wrong. So the question is never only "is it different?" but "**what** changed, and what does it affect?"

---

# Part 3 — Architecture

## 3.1 Diagram
```
                      ┌──────────────────────────┐
                      │ Microsoft login (OIDC)   │
                      │ + authenticator app      │
                      └────────────▲─────────────┘
                                   │ redirect, then back with a login result
 ┌──────┐      ┌───────────────────┴───┐      ┌──────────────────────┐
 │ User │ ───► │ Next.js frontend      │ ───► │ Willow API (NestJS)  │
 └──────┘      └───────────────────────┘      │  • frameworks (LF)   │
                                              │  • objectives (LO)   │
 ┌───────────────────────┐   JSON             │  • LO links          │
 │ Curriculum standards  │ ─────────────────► │  • JSON diff         │
 │ (US, UK, ...)         │                    └──┬───────┬────────┬──┘
 └───────────────────────┘                       │       │        │
                                                 ▼       ▼        ▼
                                          ┌──────────┐ ┌──────┐ ┌───────────┐
                                          │ DynamoDB │ │ AI   │ │ Other     │
                                          │ (JSON)   │ │search│ │ Pearson   │
                                          └──────────┘ └──────┘ │ services  │
                                                                └───────────┘
        Jenkins: build and deploy   ·   CloudWatch: logs, metrics, alarms
```
The boxes are confirmed ✅. The exact connections between them are simplified 🧩.

## 3.2 Willow as one microservice among many
- ✅ Willow was one of many Pearson services and interacted with others.
- **Why a separate service makes sense:** frameworks and objectives are shared reference data. One owner means one source of truth.
- 🧩 **How services usually talk:** REST when the caller needs an answer now, events when others only need to know that something changed (for example "framework updated").

> 💬 "Willow owned one clear domain, frameworks and objectives. Other services went through its API rather than its database, so we could change how we stored the data without breaking them."

❓ Confirm that other services really used only the API before you say the line above.

## 3.3 Tech stack — why, and the alternative
| Layer | Choice | Why it fits | Alternative |
|---|---|---|---|
| Backend | **NestJS** | Modules, dependency injection, validation and guards give a large team one structure | Express: lighter, but every team invents its own structure |
| Frontend | **Next.js** | React with routing and server rendering built in | Plain React SPA |
| Database | **DynamoDB** | Managed, flexible JSON documents, fast key lookups | MongoDB: richer queries on nested data. PostgreSQL: natural many-to-many joins |
| Login | **OpenID Connect** | Company accounts and MFA, no passwords stored by us | Own username and password: more risk and work |
| CI/CD | **Jenkins** | Common enterprise choice | GitHub Actions, GitLab CI |
| Monitoring | **CloudWatch** | Built into AWS | Datadog, Grafana |

> ⚠️ If you didn't choose the stack, say so: *"The stack was set when I joined. Here's why I think it fit, and where it hurt."* That is a strong answer.

## 3.4 Walkthrough — a standard gets updated
1. ✅ Fetch the new version of the standard as JSON.
2. ✅ Compare it with the previous version.
3. ✅ See what was added, removed or changed.
4. 🧩 A person reviews the changes before they are applied.
5. 🧩 Save as a new version and keep the old one.
6. 🧩 Flag the links that point to changed or removed objectives.

## 3.5 Walkthrough — linking an objective
1. ✅ The user opens an LO they want to link.
2. ✅ AI search filters all LOs down to those that may be related.
3. 🧩 The user reviews the suggestions and picks the right ones.
4. ✅ The link is saved. It can point inside the same LF or to another one.

---

# Part 4 — Component deep dive
*Each component: What → How → ⚠️ Watch out → 💬 Say this*

## 4.1 NestJS APIs
- **What** ✅: REST APIs to manage frameworks and objectives.
- **Typical request path in NestJS:**
```
request → middleware → guard → interceptor → pipe → controller → service → repository → DynamoDB
                       (auth)                (validate)          (business logic)
```
- **Typical endpoints** 🧩 (replace with the real ones ❓):

| Method | Endpoint | What it does |
|---|---|---|
| GET | `/frameworks/:id` | Framework details |
| GET | `/frameworks/:id/objectives` | Its objectives |
| POST | `/frameworks/:id/objectives` | Add an objective |
| PATCH | `/objectives/:id` | Edit an objective |
| GET | `/objectives/:id/related` | Suggested LOs to link |
| POST | `/objectives/:id/links` | Link to another LO |
| DELETE | `/objectives/:id/links/:targetId` | Remove a link |

- ⚠️ **Watch out:** nested objectives need nested validation. In NestJS that means `@ValidateNested()` with `@Type()`. Without `@Type()`, the children aren't validated as you expect.

> 💬 "Controllers stay thin: they take the request and return the response. Business rules live in services, and database access sits behind a repository, so I can unit test the logic with a mocked repository."

## 4.2 Data model in DynamoDB
- **What** ✅: LF and LO are stored in JSON format in DynamoDB.
- **Design question to expect:** one big document per framework, or one item per objective?

| | One item per framework | One item per objective |
|---|---|---|
| Read the whole LF | One read | A query |
| Update one LO | Rewrite a large item | Update a small item |
| Two people editing | Can overwrite each other | Rarely conflict |
| Size limit | **400 KB per item**, a real risk for large LFs | Not a problem |
| Link to an LO | Hard, it's buried in the tree | Easy, it has its own key |

- **How I would model it** 🧩 (a well-known pattern, *not confirmed* as Willow's design):

| PK | SK | Holds |
|---|---|---|
| `LF#math5` | `META` | Framework name, timeframe, version |
| `LF#math5` | `LO#fractions` | Objective, with `parentId` and `order` |
| `LF#math5` | `LO#fractions#equivalent` | Nested objective |
| `LO#equivalent` | `LINK#ratios` | Link from one LO to another |

  - Query `PK = LF#math5` to get the framework and its objectives, then build the tree in code.
  - Query `SK begins_with LO#fractions` to get one branch.
  - Query `PK = LO#equivalent` to get its links.
  - A **GSI** with the keys reversed finds links from the other side. This is the **adjacency list** pattern for many-to-many.
- ⚠️ **Watch out:**
  - If the path is in the sort key, moving a branch means rewriting all its items.
  - GSIs are **eventually consistent**, so a new link may not show up there at once.
  - Avoid `Scan`. It reads the whole table.
  - A single query page returns at most **1 MB**, so paginate.

> 💬 "With DynamoDB you start from the access patterns, not the entities. Here they're: load a framework with its objectives, load one branch, and find everything linked to an objective in both directions. I'd store each objective as its own item, because a full framework could hit the 400 KB item limit, and model links as separate items with a reversed index."

## 4.3 Deep JSON diff (my strongest story)
- **What** ✅: utility functions that compare deeply nested JSON and report the differences.
- **Why it's hard:**
  1. **Any depth.** Objectives are nested, so the code has to be recursive.
  2. **Arrays.** If one item is inserted at the top, comparing by position reports *everything* after it as changed. You need to match items by a **stable ID**.
  3. **Noise.** Key order and fields like `updatedAt` aren't real changes.
  4. **Readable output.** "Not equal" doesn't help. A person needs the path, the old value and the new value.

**A clean version to practise** (written for this guide, not Pearson code):
```js
const isObject = (v) => v !== null && typeof v === 'object';
const has = (obj, key) => Object.prototype.hasOwnProperty.call(obj, key);

// Arrays whose items all have an id are compared by id, not by position
const byId = (arr) => Object.fromEntries(arr.map((item) => [item.id, item]));
const hasIds = (arr) => arr.every((x) => isObject(x) && x.id !== undefined);

function diff(before, after, { ignore = [] } = {}, path = '') {
  if (Object.is(before, after)) return [];

  const comparable =
    isObject(before) && isObject(after) &&
    Array.isArray(before) === Array.isArray(after);
  if (!comparable) return [{ type: 'changed', path, before, after }];

  if (Array.isArray(before) && hasIds(before) && hasIds(after)) {
    before = byId(before);
    after = byId(after);
  }

  const changes = [];
  for (const key of new Set([...Object.keys(before), ...Object.keys(after)])) {
    if (ignore.includes(key)) continue;
    const p = path ? `${path}.${key}` : key;

    if (!has(before, key)) changes.push({ type: 'added', path: p, after: after[key] });
    else if (!has(after, key)) changes.push({ type: 'removed', path: p, before: before[key] });
    else changes.push(...diff(before[key], after[key], { ignore }, p));
  }
  return changes;
}
```

**Example:** one LO reworded, one added at the top, one removed.
```js
const v1 = { title: 'Grade 5 Maths', updatedAt: '2024', objectives: [
  { id: 'fractions', title: 'Fractions', children: [
    { id: 'equiv', title: 'Know equivalent fractions' },
    { id: 'roman', title: 'Read Roman numerals' } ] } ] };

const v2 = { title: 'Grade 5 Maths', updatedAt: '2025', objectives: [
  { id: 'decimals', title: 'Decimals' },
  { id: 'fractions', title: 'Fractions', children: [
    { id: 'equiv', title: 'Understand equivalent fractions' } ] } ] };

console.log(diff(v1, v2, { ignore: ['updatedAt'] }));
```
Result:
```
changed  objectives.fractions.children.equiv.title
removed  objectives.fractions.children.roman
added    objectives.decimals
```

- **Complexity:** O(n) in the total number of nodes, because each is visited once. Matching by ID uses a map, which avoids comparing every item with every other item (O(n²)).
- ⚠️ **Limits to mention before they ask:**
  - Reordering items that have IDs isn't reported. If order matters, compare an `order` field.
  - An LO moved to another parent shows as removed plus added. To detect a move, build one flat map of all IDs first.
  - Duplicate IDs would overwrite each other, so validate them first.
  - Very deep nesting could overflow the call stack. Use an explicit stack instead of recursion.
- **Why not a library?** `deep-diff`, `jsondiffpatch` and `microdiff` exist. ❓ Say why you wrote your own, if you remember. A fair general reason is custom rules: match by ID, ignore certain fields, and produce output that reviewers understand.

> 💬 "Comparing two nested frameworks by eye was slow and easy to get wrong. I wrote recursive utilities that walk both JSON structures and list exactly what was added, removed or changed, with the path to it. The main lesson was about arrays: matching by ID instead of position avoids false changes. It cut our debugging and validation time by about 40%."

❓ Confirm that your version matched by ID before you say that line. If it didn't, say: *"Today I would match by ID."*

## 4.4 AI search for linking objectives
- **What** ✅: before linking an LO, we had to narrow all LOs down to those that might be related, and we used AI search for this.
- **Why normal search isn't enough:** related objectives often use different words. "Equivalent **fractions**" and "equal **ratios**" share almost no keywords.

| Search type | Matches on | Good at | Weak at |
|---|---|---|---|
| Keyword (BM25) | Exact words | Codes, exact terms | Synonyms, different wording |
| Semantic (embeddings) | Meaning | Different wording, same idea | Exact codes, rare terms |
| **Hybrid** | Both, merged | Most real cases | More parts to tune |

- **How it usually works** 🧩 (❓ confirm what Willow used):
  1. Build text for each LO: title + its parents + subject + grade. The parents matter, because "Introduction" means nothing alone.
  2. Turn it into an embedding and index it with metadata.
  3. For a given LO, find the nearest LOs, filtered by subject or grade.
  4. Leave out the LO itself and those already linked.
  5. Show the best matches to a person.
- **Why a person should decide** 🧩: similar isn't the same as related in teaching terms. "Add fractions" and "Subtract fractions" look very close but aren't the same objective.
- **How I would measure it:** take links that experts already made and check how often the right LO appears in the top 10 (**recall@10**). Also track how many suggestions users accept.

> 💬 "An objective could relate to others in any framework, so scrolling through a list wasn't practical. We used AI search to filter down to the likely candidates. It works here because related objectives are often worded differently, which keyword search misses."

**Link to your GenAI work:** this is the *retrieval* half of RAG, without the generation half. It connects well to OmniYogi.

## 4.5 Login with OpenID Connect
- **What** ✅: users were redirected to Microsoft login and confirmed with an authenticator app.
- **OAuth 2.0 vs OpenID Connect:** OAuth is about **access** (what may this app do?). OIDC adds **identity** on top (who is this user?) with an **ID token**.

**Flow (Authorization Code with PKCE, the recommended one):** 🧩
```
1. User opens Willow, isn't logged in
2. App redirects to Microsoft login       (client_id, scope=openid, state, nonce, code_challenge)
3. User signs in + authenticator app      (MFA happens here, our app never sees the password)
4. Microsoft redirects back with a short-lived code
5. App exchanges code + code_verifier for tokens
6. App sends the access token with API calls
7. API validates the token on every request
```

| Token | Purpose | For whom |
|---|---|---|
| ID token | Proves who the user is | The client app |
| Access token | Allows calling an API | The API |
| Refresh token | Gets new access tokens | The client app, kept secret |

- **What the API checks:** signature (with the provider's public keys, JWKS), issuer, audience, expiry, then roles or scopes. In NestJS this sits in a **guard**.
- **Service to service** 🧩: no user is present, so the usual choice is the **client credentials** flow.
- ⚠️ **Common mistakes:** sending the ID token to the API, only *decoding* a JWT without verifying its signature, and skipping the audience check.

> 💬 "We used OpenID Connect with Microsoft login. The user is redirected to Microsoft, signs in and approves in the authenticator app, then comes back to us. The benefit is that we never handle passwords, MFA comes from the company account, and when someone leaves, disabling that one account stops new sign-ins."

## 4.6 CI/CD and monitoring
- ✅ Jenkins for CI/CD and CloudWatch for monitoring.
- 🧩 **Typical pipeline:** checkout → install → lint → unit tests → build → deploy to dev → QA → production approval.
- 🧩 **What I would watch:** error rate, p95 latency, DynamoDB **throttled requests**, and failed imports of standards. Pass a **correlation ID** between services so one request can be followed across logs.

---

# Part 5 — Trade-offs & what I would improve
These are design opinions for "what would you change?". They are **not** claims about faults in Willow.

| # | Topic | Risk | What I would do |
|---|---|---|---|
| 1 | Nested JSON in one document | 400 KB limit, edit conflicts | One item per LO, build the tree in code |
| 2 | Many-to-many in DynamoDB | No joins, links must be readable from both sides | Adjacency list + reversed GSI. With heavy graph queries, consider PostgreSQL or a graph DB |
| 3 | Two people edit the same LO | The last save wins silently | Optimistic locking: `version` attribute + conditional write, return 409 |
| 4 | Standard updated | Links point to removed LOs | Never hard-delete. Mark as retired, flag affected links |
| 5 | Wrong diff applied | Bad data reaches other services | Preview → approve → save as new version → easy rollback |
| 6 | AI search suggests poorly | Wrong links | Person approves, track acceptance rate |
| 7 | Search index out of date | New LOs don't appear | Update the index from **DynamoDB Streams** |
| 8 | Another service is down | Failures spread | Timeouts, retries with backoff, circuit breaker |
| 9 | Frameworks are read often, changed rarely | Repeated DB reads | Cache by framework ID **and version** |

> 💬 "The choice I'd think hardest about is DynamoDB for a graph of links. It's great for loading a framework by key. But a question like 'find everything within three links of this objective' needs many queries. If that became common, I'd look at PostgreSQL with recursive queries or a graph database."

---

# Part 6 — Interview Q&A bank & STAR stories
*Cover the answers, read the question, answer aloud, then check.*

## A. Product & domain
**Q1. What is Willow, in simple words?** → 1.1 and 2.1. The service that manages what students should learn: frameworks and the objectives inside them.

**Q2. What's the difference between a framework and an objective?** → 2.1. The framework is the plan with a timeframe. Objectives are the nested topics in it.

**Q3. What was your exact contribution?** → 1.3.
> 💬 "I built APIs for frameworks and objectives, wrote the JSON diff utilities, and refactored some core modules. I also led code reviews and took part in design discussions."

**Q4. Why not just store the curriculum in a spreadsheet or file?** → Many services need it, it changes over time, and objectives link to each other. You need one source of truth with an API.

## B. Data model
**Q5. How do you store a nested tree in DynamoDB?** → 4.2. One item per LO with a `parentId`, grouped under the framework's partition key.

**Q6. How do you model many-to-many without joins?** → 4.2. Links as separate items + reversed GSI.
> 💬 "I'd store each link as its own item, with the source objective as partition key and the target in the sort key. A GSI with those reversed gives me the links from the other side. Links can also carry data, like the type of relationship or who created it."

**Q7. Why DynamoDB and not MongoDB or PostgreSQL?** → 3.3 and Part 5. Key lookups and managed scaling, against joins and flexible queries.

**Q8. What happens if two people edit the same objective?** → Optimistic locking.
> 💬 "I'd keep a version number on each item. The update carries the version the user read, and DynamoDB writes only if it still matches. If not, the API returns 409 and the user reloads, so nobody's work is silently lost."

**Q9. How do you prevent an LO being linked to itself, or linked twice?** → Check source ≠ target in the service. For duplicates, use a conditional write (`attribute_not_exists`). For a two-way link, sort the two IDs so A–B and B–A give the same key, or write both directions in one transaction.

## C. JSON diff
**Q10. Where does the 40% come from?** → ❓ Prepare this. It's a likely question.
> 💬 "It's an approximate figure for debugging and validation time, before and after we had the utilities. Before, we compared the JSON mostly by hand. After, we got a list of exact changes."

❓ Confirm that this is how the number was worked out. If it's a team estimate, say "our estimate". Don't invent a measurement.

**Q11. Walk me through the algorithm.** → 4.3. Recursive walk over the union of keys: added, removed, or go deeper.

**Q12. How do you compare arrays?** → 4.3. By stable ID, not position.

**Q13. Why not `JSON.stringify(a) === JSON.stringify(b)`?** → It only says yes or no, not *what* changed. Key order also affects it, so two equal objects can look different.

**Q14. What if the file is too large for memory?** → Stream-parse it, index objectives by ID, store a **hash per objective**, and deep-compare only those whose hash changed. Run it as a background job, not inside an API request.

## D. AI search
**Q15. How did the AI search work?** → 4.4. ❓ Fill in the technology.
> 💬 *(if you worked near it but didn't build it)* "I worked with it as a feature rather than building the search engine. Its job was to narrow down candidate objectives by relevance. Here's how I'd design it…"

**Q16. Why not link automatically, without a person?** → Similar wording doesn't mean a real teaching relationship, and wrong links spread to other services. Auto-link only above a high, measured threshold, if at all.

**Q17. How would you evaluate the suggestions?** → recall@10 against expert links, plus the acceptance rate.

## E. Microservices & integration
**Q18. How did Willow communicate with other services?** → 3.2. ❓ Fill in. Sync REST for "I need it now", events for "something changed".

**Q19. An objective is deleted, but other services use it. What now?** → Don't hard-delete. Mark it retired, keep the ID readable, point to the replacement, and publish an event.

**Q20. What if a service you depend on is slow or down?** → Timeout, limited retries with backoff and jitter, circuit breaker, and a fallback. For example, linking could still work by manual search if AI search is down.

**Q21. How do you change an API without breaking other services?** → Only add optional fields, version breaking changes, agree a deprecation date, and use contract tests.

## F. Auth
**Q22. Explain OpenID Connect and how it differs from OAuth.** → 4.5. OAuth = access, OIDC = identity on top.

**Q23. How does the API trust a token?** → 4.5. Verify signature, issuer, audience and expiry, then check the role.

**Q24. Authentication vs authorization here?** → Microsoft login says **who** you are. Willow decides **what** you may do, for example view or edit a framework.

## G. Behavioral
**Q25. How big was the team, and was it live?** → ❓ Fill in.

**Q26. What was the hardest part?** → Story 1 or 2.

**Q27. What would you do differently?** → Part 5. Pick #2, #3 or #4.

**Q28. What did you learn?**
> 💬 "Two things. Learn the domain first: once I saw that nesting is a tree but links are a graph, the technical problems made sense. And small internal tools can matter as much as features. The diff utilities weren't visible to users, but they saved the team time."

**Q29. What was it like working for a client through a consultancy?** → ❓ Use a real example: how requirements arrived, how you handled unclear ones, how you showed progress.

## STAR stories
**Story 1 — Finding what changed (JSON diff)** ✅ *mostly ready*
- **S:** Curriculum standards are updated from time to time. We received them as large, deeply nested JSON.
- **T:** Find exactly what changed from the previous version.
- **A:** I wrote recursive utilities that walk both structures and report each difference with its path.
- **R:** About 40% less debugging and validation time. *Lesson: a good internal tool pays back quickly.*
- ❓ Confirm that the utilities were used for standards, and add one detail only you would know, such as a bug the tool caught.

**Story 2 — Linking objectives (AI search)** 🧩 *needs your part*
- **S:** One objective can relate to many others, inside or outside its framework.
- **T:** Help users find the right ones without going through them all.
- **A:** We used AI search to narrow the candidates. ❓ *What did you do: the API, the filters, the UI?*
- **R:** ❓ *What got better: time, number of links, user feedback?*

**Story 3 — Refactoring core modules** ❓ *needs details*
- **S:** ❓ *What was wrong: duplicated code, one huge service, slow queries?*
- **T:** Make the core modules easier to maintain, and faster, without changing behaviour.
- **A:** ❓ *What did you change? How did you make sure nothing broke?*
- **R:** ❓ *Less code, faster response, fewer bugs?*

> ⚠️ Don't offer Story 3 until it's filled in. "Refactored for maintainability" with no example sounds weak.

---

# Part 7 — Cheat sheet & revision log

## 7.1 One-page cheat sheet
**In one breath:** Willow = Pearson microservice for learning frameworks and objectives → NestJS + Next.js + DynamoDB (JSON) → Microsoft login through OIDC → standards fetched as JSON and diffed against the last version → objectives linked many-to-many with help from AI search.

**My work:** LF/LO APIs · deep JSON diff utilities (~40% less debugging and validation time) · refactored core modules · code reviews.

**Key insight:** nesting is a **tree**, links are a **graph**.

**Diff in one line:** recurse over the union of keys, match arrays by ID, ignore noise, report path + before + after.

**DynamoDB in one line:** start from access patterns, one item per LO, links as an adjacency list with a reversed GSI, 400 KB item limit.

**OIDC in one line:** redirect → sign in + MFA → code → tokens → API verifies signature, issuer, audience, expiry.

**Be careful:** "we used" for AI search and login · know where 40% comes from · no client internals.

**Glossary**
| Term | One line |
|---|---|
| LF | Learning Framework: the study plan with a timeframe |
| LO | Learning Objective: a nested topic inside a framework |
| Standard | Official curriculum a framework follows (US states, UK) |
| CASE | 1EdTech's JSON format for exchanging academic standards |
| OIDC | Identity layer on top of OAuth 2.0 |
| PKCE | Protects the login code from being stolen and reused |
| JWKS | The provider's public keys, used to verify tokens |
| PK / SK | DynamoDB partition key / sort key |
| GSI | Global secondary index: query the table by other keys |
| Adjacency list | Storing graph links as items |
| Optimistic locking | Save only if the version hasn't changed |
| Hybrid search | Keyword + semantic search combined |
| recall@10 | How often the right result is in the top 10 |
| Circuit breaker | Stop calling a failing service for a while |

**Top 5 most likely questions:** (1) What is Willow and what did you do? (2) How did the JSON diff work, and where does 40% come from? (3) How do you model many-to-many in DynamoDB? (4) How did the AI search work? (5) Explain the login flow.

## 7.2 Revision log
| Date | Change |
|---|---|
| 2026-12-20 | First version, from my notes and resume. Open facts listed in 1.5 |
| | |
