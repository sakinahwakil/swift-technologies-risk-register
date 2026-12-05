# Swift Technologies Cybersecurity Risk Assessment and Risk Register

A risk assessment and risk register for **Swift Technologies**, a **fictional** software company. This is a personal portfolio project. The company and its details are invented, and no real organization is assessed.

## Company profile

Swift Technologies is a fictional 30-person company that builds scheduling software for offices. It runs on Amazon Web Services (AWS) and holds employee and HR records. It is preparing for a SOC 2 audit because it wants to show customers it takes security seriously. Staff work remotely.

## Method

1. **Define the scope.** I described the company, its data and its systems.
2. **Identify risks** across people, process, technology, vendors and compliance.
3. **Score each risk** with a 5x5 matrix: **Score = Likelihood x Impact**, each from 1 to 5.
4. **Assign an owner and a treatment plan** to every risk.
5. **Map controls** to the NIST Cybersecurity Framework 2.0.

| Scale | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Likelihood | Rare | Unlikely | Possible | Likely | Almost certain |
| Impact | Low | Moderate | Significant | High | Critical |

**Rating bands:** 1-5 Low, 6-11 Medium, 12-19 High, 20-25 Critical. Ties are ranked by higher impact, then by risk ID.

## Summary for leadership: top 5 risks

1. **Weak access controls or excessive permissions** (Risk 1, score 16, owner: Head of Engineering). One mistake or a stolen password could give many unauthorized people access to customer data. Recommended action: Require multi-factor authentication, limit each person's access to what their role needs, and review access every quarter.
2. **One person holds critical knowledge or access** (Risk 7, score 16, owner: CTO). Someone who has sole access could leave, which would leave the company without critical knowledge and access to information. Recommended action: Document key systems, share access with a backup person, and cross-train staff.
3. **Passwords or API keys leaked in code** (Risk 12, score 16, owner: Head of Engineering). API keys left in code could give attackers direct access to the company's systems, causing a major breach. Recommended action: Scan repositories for hidden secrets, then store keys in a secret manager.
4. **No separation between developing and deploying** (Risk 14, score 16, owner: CTO). When one person can write and deploy code without review, it becomes a major control gap. Recommended action: The person who writes a change must not be the only one who can release it. This is mandatory.
5. **Former employees keep access after they leave** (Risk 2, score 15, owner: People Ops Lead). A former employee having access to company systems and customer data after they leave is a major security risk. Recommended action: Use an offboarding checklist to remove all access within 24 hours of an employee's departure.

## Full register (ranked by score)

| ID | Risk | Category | L | I | Score | Rating | Owner |
|---|---|---|---|---|---|---|---|
| 1 | Weak access controls or excessive permissions | Technology | 4 | 4 | 16 | High | Head of Engineering |
| 7 | One person holds critical knowledge or access | People | 4 | 4 | 16 | High | CTO |
| 12 | Passwords or API keys leaked in code | Technology | 4 | 4 | 16 | High | Head of Engineering |
| 14 | No separation between developing and deploying | Process | 4 | 4 | 16 | High | CTO |
| 2 | Former employees keep access after they leave | Process | 3 | 5 | 15 | High | People Ops Lead |
| 13 | Security policies are missing or out of date | Compliance | 5 | 3 | 15 | High | Security Lead |
| 11 | Denial-of-service attack | Technology | 3 | 4 | 12 | High | Head of Engineering |
| 3 | Phishing or social engineering of staff | People | 4 | 3 | 12 | High | Security Lead |
| 4 | Weak logging and monitoring | Technology | 3 | 3 | 9 | Medium | Head of Engineering |
| 5 | Personal devices used for work | Technology | 3 | 3 | 9 | Medium | IT Admin |
| 6 | Customer security commitments are not met | Compliance | 3 | 3 | 9 | Medium | CEO |
| 8 | Unpatched software and dependencies | Technology | 3 | 3 | 9 | Medium | Head of Engineering |
| 9 | Cloud misconfiguration exposes data | Technology | 3 | 3 | 9 | Medium | Head of Engineering |
| 15 | No tested incident response plan | Process | 3 | 3 | 9 | Medium | Security Lead |
| 10 | Lost or stolen company laptop | Technology | 3 | 2 | 6 | Medium | IT Admin |

Owners, treatment plans and control mappings for each risk are in [`risk_register.csv`](risk_register.csv).

## Notes

- Likelihood and impact scores are my own judgments for this fictional company.
- NIST CSF references use version 2.0 categories.
- AI tools were used to help structure and draft parts of this project. I reviewed and adjusted the scores and text.
