# Amr Sherif

**Cybersecurity student at Beni Suef National University (expected 2028). I build and ship web applications.**

I learn by building. Two platforms I designed, built and deployed myself are live right now, and I keep a set of small defensive security tools in Python.

## Shipped

### [Servix](https://servix-rouge.vercel.app) - service-provider marketplace
Find a provider by profession and city, send a request and message them directly. Built with Next.js and deployed on Vercel, with Supabase for authentication and data, an admin dashboard for users, providers, requests and reports, 31 languages, place data for 250 countries and territories, and per-language pages written for search.

### [3pqary](https://3pqary.vercel.app) - Arabic learning platform for school students
Lessons, books, exams and subscriptions, with an admin panel to manage the content. React + Vite + Supabase.

### [Portfolio](https://amr-sherif-11.github.io/portfolio/) - hand-written HTML, CSS and JavaScript.

## Security tooling

Four defensive tools I wrote and tested on my own systems. Python, standard library only, MIT licensed. Each one has a tagged release, GitHub Actions running its test suite on every push, a real sample run in its README, and a write-up that covers the design, the measured results and the limits. 48 unit tests across the four, run on Python 3.8 through 3.13.

**[loghawk](https://github.com/Amr-Sherif-11/loghawk)** - reads Apache and Nginx access logs and flags attack probes: SQL injection, path traversal, Log4Shell, scanner user agents, brute force and directory enumeration.
[![CI](https://github.com/Amr-Sherif-11/loghawk/actions/workflows/ci.yml/badge.svg)](https://github.com/Amr-Sherif-11/loghawk/actions/workflows/ci.yml) [![release](https://img.shields.io/github/v/release/Amr-Sherif-11/loghawk)](https://github.com/Amr-Sherif-11/loghawk/releases) [![license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/Amr-Sherif-11/loghawk/blob/main/LICENSE)
[Write-up](https://github.com/Amr-Sherif-11/loghawk/blob/main/WRITEUP.md)

**[secretscout](https://github.com/Amr-Sherif-11/secretscout)** - finds hard-coded API keys, tokens and private keys in a source tree, masks them in the report, and exits non-zero so CI stops the commit.
[![CI](https://github.com/Amr-Sherif-11/secretscout/actions/workflows/ci.yml/badge.svg)](https://github.com/Amr-Sherif-11/secretscout/actions/workflows/ci.yml) [![release](https://img.shields.io/github/v/release/Amr-Sherif-11/secretscout)](https://github.com/Amr-Sherif-11/secretscout/releases) [![license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/Amr-Sherif-11/secretscout/blob/main/LICENSE)
[Write-up](https://github.com/Amr-Sherif-11/secretscout/blob/main/WRITEUP.md)

**[headeraudit](https://github.com/Amr-Sherif-11/headeraudit)** - one GET request, then a pass/warn/fail report on security headers, cookie flags and TLS, scored out of 100.
[![CI](https://github.com/Amr-Sherif-11/headeraudit/actions/workflows/ci.yml/badge.svg)](https://github.com/Amr-Sherif-11/headeraudit/actions/workflows/ci.yml) [![release](https://img.shields.io/github/v/release/Amr-Sherif-11/headeraudit)](https://github.com/Amr-Sherif-11/headeraudit/releases) [![license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/Amr-Sherif-11/headeraudit/blob/main/LICENSE)
[Write-up](https://github.com/Amr-Sherif-11/headeraudit/blob/main/WRITEUP.md)

**[iocsift](https://github.com/Amr-Sherif-11/iocsift)** - extracts and defangs indicators of compromise (IPs, domains, URLs, hashes, CVEs) from incident notes.
[![CI](https://github.com/Amr-Sherif-11/iocsift/actions/workflows/ci.yml/badge.svg)](https://github.com/Amr-Sherif-11/iocsift/actions/workflows/ci.yml) [![release](https://img.shields.io/github/v/release/Amr-Sherif-11/iocsift)](https://github.com/Amr-Sherif-11/iocsift/releases) [![license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/Amr-Sherif-11/iocsift/blob/main/LICENSE)
[Write-up](https://github.com/Amr-Sherif-11/iocsift/blob/main/WRITEUP.md)

## Tools I work with
TypeScript, JavaScript, Next.js, React, Supabase (Postgres), HTML/CSS, Python, C++, Git

## Contact
- LinkedIn: https://www.linkedin.com/in/amr-sherif-70946a389
- Email: amrsherifx11@gmail.com
