<div align="center">

<img src="assets/banner-security-architecture.png" alt="CHTS Zero-Trust Security Architecture & Zero-Custody Escrow Whitepaper" width="100%" />

<br/>

<h1>CHTS Security Architecture &amp; Zero-Custody Whitepaper</h1>

<p><strong>零信任端对端加密通讯架构 · 不碰资金防跑路担保模型 · Ed25519 官方客户端验签规范</strong></p>

<p>
  <a href="https://tog889.com/guides/"><img src="https://img.shields.io/badge/Security_Guides-tog889.com%2Fguides-CFA155?style=for-the-badge" alt="Security Guides" /></a>
  <a href="https://tog889.com/experience"><img src="https://img.shields.io/badge/Verify_Live_UI-Isolated_Demo-18B86A?style=for-the-badge" alt="Verify Live UI" /></a>
  <a href="https://tog889.com/team"><img src="https://img.shields.io/badge/Investors_%26_Auditors-Connect-2563EB?style=for-the-badge" alt="Investors and Auditors" /></a>
</p>

</div>

> **Documentation-Only Repository / 纯架构白皮书仓库声明**  
> This repository publishes the **verifiable security design, threat model, and zero-custody escrow architecture** of **CHTS** ([https://tog889.com](https://tog889.com)) for technical due diligence by investors, security researchers, enterprise partners, and privacy-conscious users. **No proprietary source code is included.**

---

## 1. End-to-End Zero-Trust Architecture Overview / 零信任整体架构

```mermaid
flowchart TD
    U1["User Device A<br/>24-Word Cold Identity<br/>Local TRON Private Key"] -->|"Signal X3DH + Double Ratchet<br/>Ciphertext + HMAC Dispute Seal"| R["CHTS Relay & Trust Layer<br/>Zero Readable Chat Plaintext<br/>Zero User Deposit Pool<br/>Zero Private Keys"]
    R -->|"Ciphertext Relay + Snapshot Hash"| U2["User Device B<br/>Local Key Shredding<br/>Safety Number Verification"]
    U1 -. "Self-Custody Mainnet Sign (Live)<br/>2-of-3 Smart Contract (Final Audit)" .-> CHAIN["TRON Mainnet (TRC20-USDT / TRX)<br/>Platform Never Holds Custodial Pool"]
    U2 -. "On-Chain Verification" .-> CHAIN
```

---

## 2. Six Core Security & Verifiability Pillars / 六大核心安全支柱

### Pillar 1 · Zero-Phone Cold-Wallet Identity (零手机号冷钱包式账号)
- Users register and recover accounts solely with a **24-word recovery code** — no mobile number, email binding, or identity document required.
- Servers store only an **irreversible cryptographic hash** for account lookup, eliminating SIM-swap attacks, phone-number leaks, and telecom-linked deanonymization.

### Pillar 2 · Signal X3DH / Double-Ratchet E2EE & Bidirectional Key Shredding (真端对端加密与密钥粉碎)
- **1-on-1 Chats**: Protected by the Signal X3DH key agreement and Double-Ratchet protocol, providing both forward secrecy and post-compromise recovery.
- **Private Encrypted Groups**: Protected by Sender-Key group encryption, scaling cleanly alongside **5,000 / 500,000 / 5,000,000-member supergroups**.
- **Bidirectional Deletion**: Deleting a message or session destroys corresponding local decryption material rather than merely hiding rows in a cloud database.

### Pillar 3 · Safety Numbers & HMAC Tamper-Proof Dispute Seals (安全码防中间人与密文防篡改封条)
- Counterparties can verify out-of-band **Safety Numbers** to rule out man-in-the-middle impersonation before high-value trades.
- Every encrypted transaction message can carry an **HMAC tamper-proof dispute seal**: while CHTS servers remain blind to plaintext during normal messaging, a victim submitting an official dispute report can cryptographically prove the exact authentic message text — defeating fake screenshot fabrications.

### Pillar 4 · Zero-Custody Escrow & Self-Custody TRON Wallet (零资金池防跑路架构)
- **Live Today — Zero-Custody Snapshot Escrow**: Locks immutable transaction terms, highlights any modification via **red/blue line-by-line rule diffs**, supports reusable templates and exclusive anti-counterfeit QR verification — while holding **0 user deposit funds**.
- **Live Today — Self-Custody TRON Mainnet Wallet**: Private keys remain strictly inside the user's device secure enclave / local storage, coupled with automated **USDT address-poisoning detection**.
- **In Final Security Audit — TRON 2-of-3 On-Chain Co-Custody**: Upcoming smart-contract multi-party escrow undergoing final audit & stress testing so the platform can never unilaterally withdraw funds.
- 👉 Deep dive: [ESCROW_MODEL.md](./ESCROW_MODEL.md)

### Pillar 5 · Offline Anti-Fraud Engine & 1,000-Point 4D Anti-Sybil Trust Score (端侧防骗与 4 维反刷信誉)
- Local on-device risk scanning flags impersonation patterns, malicious external links, and look-alike wallet tail-number poisoning without sending private chats to third-party APIs.
- Public counterparty reputation is computed across **4 anti-sybil dimensions (1,000 points max)**: Fulfillment Record, Counterparty Reviews, Compliance & Dispute History, and Account Age — preventing wash-trading score inflation.

### Pillar 6 · Offline Ed25519 Dual-Signed Releases & Emergency Outage Continuity (离线双重验签与断服应急通信)
- Native **Windows** and **Android** installers are verified via offline **Ed25519 dual signatures** to defend against CDN/mirror tampering (official iOS native client currently undergoing certification & signing).
- Built-in **Emergency Outage Continuity** combines encrypted multi-route fallback, nearby direct relay, and automatic message reconciliation when primary connectivity is disrupted.

---

## 3. Visual Architecture Summary / 产品安全界面预览

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/poster-encrypted-chat.png" alt="Signal E2EE Architecture Visual" width="100%" />
      <br/>
      <strong>Signal E2EE · Server Sees Only Ciphertext</strong>
    </td>
    <td width="50%" align="center">
      <img src="assets/poster-escrow-wallet.png" alt="Zero-Custody Escrow & Self-Custody TRON Visual" width="100%" />
      <br/>
      <strong>Zero-Custody Escrow × Local TRON Wallet</strong>
    </td>
  </tr>
</table>

---

## 4. Technical Due Diligence & Security Policy / 尽调与安全联络

- 📄 Read the detailed Zero-Custody Escrow vs. Centralized Deposit Pool specification: **[ESCROW_MODEL.md](./ESCROW_MODEL.md)**
- 🛡️ Read our Anti-Impersonation & Official Verification Policy: **[SECURITY.md](./SECURITY.md)**
- 💼 Institutional investors, security auditors, and strategic partners requesting a live technical walkthrough: visit **[https://tog889.com/team](https://tog889.com/team)** and message **CHTS Assistant (`CHTS助手`)** in the official client.

---

## 🧭 Official CHTS Showcase Repositories on GitHub / CHTS 官方展示系列仓库

- 🚀 **[chts-app](https://github.com/sophiedulareh-sudo/chts-app)** — Official Product Showcase, Investor Memo & Global Co-Founding Partner Hub（官方产品展示 · 投资人与合伙人招商主页）
- 🔐 **[chts-security-architecture](https://github.com/sophiedulareh-sudo/chts-security-architecture)** — Open Security Whitepaper, Zero-Custody Escrow Architecture & Ed25519 Verification（零信任架构白皮书与零资金池技术规范）
- 🛡️ **[chts-crypto-escrow-guide](https://github.com/sophiedulareh-sudo/chts-crypto-escrow-guide)** — USDT/TRC20 Anti-Scam Escrow Playbook & 5M Encrypted Supergroup Migration Guide（防假公群防骗手册与超级加密大群迁移指南）
