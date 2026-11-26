# Exchangee: a swap app, secured and shipped

[![Live](https://img.shields.io/badge/live-exchangee.in-c6f432?style=for-the-badge&labelColor=333333)](https://exchangee.in)
![Role](https://img.shields.io/badge/role-build%20·%20security%20·%20DevOps-333333?style=for-the-badge)

> **A case study, not the source.** Exchangee is a product of Exchangee Tech Pvt Ltd and its code
> is private. This repo explains what I built, how I secured it and how I run it. It contains no
> company code, keys or server details.

## What it is

**Swap it, don't shop it.** A phone app where people across India (437 cities, mostly students)
exchange things they're done with (books, clothes, sneakers, games) for things they want. They
chat inside the app, send photos and meet at a safe public spot. Nothing is sold, and it's free.

What I built:

- **API:** Node.js 24, Express 5, MongoDB, socket.io (live chat, offers, alerts)
- **App:** Expo / React Native for Android and iPhone, with Sign in with Apple and Google
- **Website:** [exchangee.in](https://exchangee.in), with a waitlist and public profile links
- **Admin:** people, listings, reports, blocked words and photos, and an audit log

## Architecture

```mermaid
flowchart LR
    app["Phone app<br/>Expo · Android + iOS"] -->|HTTPS + socket.io| caddy
    admin["Admin<br/>Cloudflare Workers"] -->|HTTPS| caddy
    site["exchangee.in<br/>Cloudflare Workers"] -->|waitlist| caddy
    subgraph vm["Azure VM, Ubuntu 24.04, Central India"]
        caddy["Caddy<br/>auto-TLS"] --> api["Express 5 API<br/>+ socket.io"]
        api --> clip["CLIP image model<br/>ONNX, on the server"]
    end
    api --> atlas[("MongoDB Atlas<br/>least-privilege user<br/>IP allow-list")]
    api --> push["Push<br/>FCM · APNs"]
    api --> sms["Login SMS<br/>MSG91"]
```

## Security design

### Sign-in

- **OTP codes** are 6 digits and last 5 minutes. They're stored as hashes and compared in constant
  time. Each code allows only a few wrong tries.
- **Per-number limits:** too many codes sent, or too many wrong codes, locks that number for the day
  (429). This stops SMS pumping and brute force.
- **Idle sessions end** on their own.
- Sign in with Apple and Google. Deleting an account **revokes its Apple sign-in**, as App Store
  rule 5.1.1(v) requires.
- The fixed test code that store reviewers need works **only for the reviewer's number** on the live
  server. Every other number gets a real SMS.
- **Email checks:** an address must belong to a domain that accepts mail, and typos like `.con` get
  a "Did you mean…?" prompt.

### Privacy and abuse

- **Phone numbers never leave the server.** One output layer decides what every response contains,
  and phone numbers typed into chat are hidden.
- **On-server image AI:** a CLIP model (ViT-B/32, ONNX via transformers.js) checks every uploaded
  photo for weapons, drugs, alcohol, smoking, nudity and gore. It also checks that a listing photo
  actually shows the item. Photos never go to a third-party API, and it costs nothing per photo.
- **Word filter and banned items**, anti-spam limits per person, block and report, and an admin
  audit log.
- **Push registrations** are capped at 20 a minute per person.

### Server and secrets

- Caddy **overwrites `X-Forwarded-For`** with the real client address, so rate limits can't be dodged
  with a fake header. I learned this one testing SafeQRs.
- The `.env` file is readable only by the service user. Apple keys sit outside the repo, readable
  only by root and the service's group. The app runs as a normal user, not root.
- **MongoDB Atlas:** a database user with `readWrite` + `dbAdmin` on one database only (not
  `atlasAdmin`), and network access limited to the server's IP.
- The server pulls code with a **read-only GitHub deploy key**.
- **Unattended security updates** on the VM.
- **HSTS**, and the website redirects http to https.

### Release safety

`check-release.sh` **refuses to ship** an Android build that:

- isn't signed with the upload key,
- is debuggable,
- allows plain http, or
- doesn't point at the live API.

A real bug led to a similar check for iPhone: four TestFlight builds shipped pointing at
`localhost`, because Metro's cache ignored `EXPO_PUBLIC_*` variables. The iOS build script now
empties the cache and **refuses any bundle that doesn't contain the live server address**.

## DevOps

- **Azure:** a `B2als_v2` VM (2 vCPU, 4 GB) on Ubuntu 24.04 in Central India, with SSH-key-only login.
- **One command** sets up a fresh server: Node 24, Caddy, a systemd service that restarts itself,
  2 GB swap, `.env`, and **nightly database backups** kept for 14 days. A second command updates it.
- **Cloudflare:** DNS for exchangee.in. The website and admin are static Next.js builds on
  Workers, **rebuilt automatically on every merge to `main`**. The API stays DNS-only, so Caddy sees
  the real client IP.
- **Repos:** I split one repo into four (API, app, website, admin) **with full history**, and work
  branch → PR → merge into `main`.
- **Testing:** API tests against a real MongoDB, Maestro end-to-end flows on the phone, and a QA
  pass on a real device before each release.

## How it was built

I built it with an AI coding agent (Claude Code) under my direction. I set the product and security
rules, tested on real phones, and ran the server, the store builds and the releases.

---

**Rikin Rikhi**: Penetration Tester · [LinkedIn](https://linkedin.com/in/rikin-rikhi) · [GitHub](https://github.com/rikinhuh)
