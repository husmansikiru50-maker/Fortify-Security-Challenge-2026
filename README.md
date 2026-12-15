# FORTIFY 2026 — Web Security Assessment

A practical cybersecurity learning and assessment project documenting my participation in the **FORTIFY 2026 Security Challenge**.

This repository organizes assessment methodology, authorized testing activities, technical observations, evidence, vulnerability reports, remediation recommendations, and lessons learned.

> **Important:** This repository distinguishes confirmed findings from unverified observations and functionality issues. A response code or missing header alone does not automatically establish an exploitable vulnerability.

## Project objectives

- Practise structured and responsible web application security assessment.
- Understand HTTP security controls, authentication, authorization, sessions, and APIs.
- Validate potential weaknesses safely and within the authorized scope.
- Collect clear, sanitized evidence.
- Write reproducible reports with proportionate severity and practical remediation.
- Build hands-on experience relevant to web security and security operations.

## Authorized challenge targets

| Application | Target |
|---|---|
| Cubbes Web Application | https://web.cubbes.app |
| UTME Test | https://utme-test.gocacademy.live/ |
| NITHUB Audio Collection | https://nithub.unilag.edu.ng/audio |
| NITHUB Event | https://nithub.unilag.edu.ng/event |
| NITHUB Forms | https://nithub.unilag.edu.ng/forms |

Only the assets explicitly listed by the organizers are in scope. A related hostname is not automatically authorized; obtain written confirmation before testing it.

## Repository map

```text
assessments/       Individual target reports and evidence
learning-notes/    Technical notes from the assessment
screenshots/       Sanitized screenshots organized by target
SCOPE.md           Authorized assets and boundaries
METHODOLOGY.md     Assessment workflow
TOOLS.md           Tools and their purpose
```

## Assessment status

### Cubbes Web Application
**Target:** https://web.cubbes.app  
Areas explored include HTTP security headers and framing behaviour, CORS response behaviour, access-control checks using researcher-owned accounts, password-reset account enumeration, registration workflow, and a dashboard API error observation.

Key qualification: iframe rendering was observed, but a sensitive clickjacking action was not demonstrated. An API request returned HTTP 500, but the hostname `app.cubbes.app` was not explicitly listed in the supplied scope. Do not treat that API observation as an in-scope vulnerability without written authorization.

See [`assessments/cubbes/report.md`](assessments/cubbes/report.md).

### NITHUB Audio Collection
**Target:** https://nithub.unilag.edu.ng/audio  
Areas explored include HTTPS redirect behaviour, HSTS header inspection, CORS behaviour, cross-account project access using researcher-owned accounts, UUID identifiers, and JWT payload inspection.

Key qualification: the initial request was reported to redirect to an HTTP URL. Preserve the full `curl -IL` output before claiming the entire redirect chain. The tested cross-account project request was denied with HTTP 403. JWT payload decoding does not verify a token's signature or establish overall token security.

See [`assessments/nithub-audio/report.md`](assessments/nithub-audio/report.md).

### UTME Test
**Target:** https://utme-test.gocacademy.live/  
Assessment is in progress. No vulnerability is claimed in this repository until a behaviour is safely reproduced and its security impact is validated.

See [`assessments/utme-test/report.md`](assessments/utme-test/report.md).

### NITHUB Event and NITHUB Forms
These are listed challenge targets. Their assessment reports remain pending until testing is completed.

## Tools

- Kali Linux — testing environment
- Firefox — application exploration
- Firefox Developer Tools — network and storage inspection
- cURL — HTTP requests, headers, and redirect inspection
- Burp Suite — HTTP request and response analysis, where used
- VirtualBox — virtualized testing environment
- Base64 decoder — local JWT payload inspection for learning

Only list a tool as used in a report when it was actually used for that assessment.

## Reporting standard

Each validated finding should include:
1. Title and affected component
2. Severity and rationale
3. Description
4. Security impact
5. Exact reproduction steps
6. Proof-of-concept URL or request, where appropriate
7. Sanitized evidence
8. Remediation recommendations

Observations that do not establish a security vulnerability should be recorded as observations or testing notes, not presented as confirmed vulnerabilities.

## Responsible testing

- Stay strictly within the organizer-provided scope.
- Use accounts owned by the researcher.
- Do not access sensitive data belonging to other users.
- Do not modify or delete other users' data.
- Do not disrupt service availability or other users' activities.
- Avoid destructive testing.
- Do not publish passwords, active JWTs, cookies, personal identifiers, or private user data.
- Obtain written scope confirmation before testing unlisted hostnames.

## Researcher

**SikSec**  
Cybersecurity learner | Web Security | Ethical Hacking | SOC Operations

GitHub: [husmansikiru50-maker](https://github.com/husmansikiru50-maker)

---

**Disclaimer:** This repository documents educational and authorized security assessment activities. It does not grant permission to test systems outside the explicitly authorized challenge scope.
