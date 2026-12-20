# Dhruva OS

**An offline-first, multi-user Personal Operating System (PWA)** unifying daily execution, habit & biometric tracking, personal finance engineering, and structured knowledge management—engineered on a **₹0 production serverless stack**.

**Live Application:** [https://dhruva-os-three.vercel.app](https://dhruva-os-three.vercel.app)  
**Access Mode:** Private Beta (Invite-Only via Founder Approval Gate)

---

## Why I Built This

Most productivity tools split life across 5–6 disconnected apps (notes, expense trackers, workout timers, bookmark lists, and habit trackers) and break completely without internet. **Dhruva OS** consolidates daily operations into a single installable web & mobile PWA that writes locally first with zero latency, syncs securely across devices with strict database-level tenant isolation, and gives users full data ownership.

---

## System Architecture

```text
[ Browser / Android PWA ]
   ├── React + TypeScript + Vite (Route Code-Splitting + Module Error Boundaries)
   ├── Dexie.js (IndexedDB Offline-First Store + Manual Local-Only Sync Toggle)
   └── Sync Engine (Last-Write-Wins, Soft Deletes, Real-Time Online/Offline Detection)
            │
            ├──► [ Supabase (Auth + PostgreSQL + Strict RLS Firewall) ]
            │       • Per-user isolation enforced at DB layer: auth.uid() = user_id
            │       • Google OAuth + 6-Digit Email OTP (Custom SMTP)
            │
            └──► [ Vercel Single-Gateway Serverless API (/api/index.ts) ]
                    • JWT Auth Verification + Sliding-Window Rate Limiting
                    • AES-256-GCM Encrypted Per-User 2-Way Notion Sync
                    • SSRF-Protected Link Metadata & YouTube oEmbed Engine
                    • Founder Admin Control Center & Beta Invite Gate
                    • OTP-Verified Account Deletion Pipeline
