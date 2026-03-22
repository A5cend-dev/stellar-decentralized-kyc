# stellar-decentralized-kyc
Verify once, reuse everywhere — a self-sovereign KYC identity system on Stellar
> Verify once. Use everywhere. A self-sovereign identity and KYC system powered by Stellar — giving users full control over their verified credentials.

![Stellar](https://img.shields.io/badge/Stellar-Network-blue?logo=stellar)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📌 Overview

Traditional KYC (Know Your Customer) processes are repetitive, expensive, and data-privacy nightmares. Users submit personal documents to every platform they join. This system creates a portable, verifiable, user-controlled identity — verified once, reused across any participating platform using Stellar's decentralized infrastructure.

### Key Features
- **One-Time Verification** — Submit documents once, use identity across all platforms
- **Selective Disclosure** — Share only what each platform needs (age, nationality, etc.)
- **On-Chain Credential Anchoring** — Verification proofs stored immutably on Stellar
- **Issuer Network** — Multiple trusted KYC providers can issue credentials
- **Revocation Support** — Credentials can be revoked if identity is compromised
- **SEP-0010 Auth** — Stellar-native authentication standard
- **Zero-Knowledge Ready** — Architecture supports ZK proof integration

---

## 📁 Folder Structure

```
stellar-decentralized-kyc/
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   │   ├── identity.js         # Identity creation & retrieval
│   │   │   ├── verification.js     # KYC submission & status
│   │   │   ├── credentials.js      # Credential issuance & query
│   │   │   └── auth.js             # SEP-0010 auth flow
│   │   ├── services/
│   │   │   ├── stellarService.js   # Account & tx management
│   │   │   ├── kycService.js       # Document verification logic
│   │   │   ├── credentialService.js # VC issuance & validation
│   │   │   └── documentService.js  # Encrypted document storage
│   │   ├── models/
│   │   │   ├── Identity.js
│   │   │   ├── Credential.js
│   │   │   ├── VerificationRequest.js
│   │   │   └── Issuer.js
│   │   └── middleware/
│   │       ├── sep0010.js           # Stellar Web Auth
│   │       └── consentCheck.js
│   └── config/
│
├── frontend/
│   └── src/
│       ├── components/
│       │   ├── IdentityCard/
│       │   ├── DocumentUpload/
│       │   ├── CredentialBadge/
│       │   └── ConsentModal/
│       ├── pages/
│       │   ├── CreateIdentity.jsx
│       │   ├── VerifyKYC.jsx
│       │   ├── MyCredentials.jsx
│       │   └── ShareCredential.jsx
│       └── hooks/
│           ├── useIdentity.js
│           └── useCredential.js
│
├── contracts/
│   ├── identity_registry.rs        # Soroban: on-chain identity registry
│   └── credential_anchor.rs        # Soroban: credential hash anchoring
│
├── identity/
│   ├── verifiers/
│   │   ├── documentVerifier.js     # Doc authenticity checks
│   │   └── livenessVerifier.js     # Face match / liveness
│   └── credentials/
│       ├── vcSchema.json           # W3C Verifiable Credential schema
│       └── vcIssuer.js             # VC signing & issuance
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── ISSUER_INTEGRATION.md
│   └── PRIVACY_MODEL.md
│
└── tests/
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/your-org/stellar-decentralized-kyc.git
cd stellar-decentralized-kyc && npm install
cp .env.example .env && npm run dev
```

---

## 🔐 Privacy Model

Documents are **never stored on-chain**. Only cryptographic hashes of verified credentials are anchored to Stellar. Users hold their own credential keys and choose what to disclose to each platform.

---

## 📄 License

MIT © 2025 — Built on the Stellar Network
