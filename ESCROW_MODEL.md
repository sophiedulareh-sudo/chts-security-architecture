# Zero-Custody Escrow Specification vs. Centralized Deposit Pools
# 零资金池担保模型 vs 传统中心化上押资金池深度对比

> **Official Security Guides / 安全专栏**：[https://tog889.com/guides/](https://tog889.com/guides/) · **Live Anti-Scam Checker / 防骗自测**：[https://tog889.com/check](https://tog889.com/check)

---

## 1. Why Traditional Escrow Groups Fail / 为什么传统「公群上押」频频暴雷？

In informal Telegram/messenger escrow groups, merchants and buyers are required to deposit USDT into an operator-controlled wallet ("上押 / 押金池"). That design introduces four structural failure modes:

1. **Custodial Rug-Pull Risk**: A single operator or compromised admin key controls the entire deposit pool.
2. **Withdrawal Friction ("下押退不出来")**: Operators stall or invent arbitrary penalties when merchants try to withdraw deposits.
3. **Clone Groups & Fake Support Bots**: Scammers copy group names, avatars, and usernames to intercept payments before victims realize the group is fake.
4. **Screenshot Forgery & Rule Drift**: Verbal terms edited mid-chat lead to unverifiable disputes.

---

## 2. Side-by-Side Architecture Comparison / 架构级逐项对比

| Dimension / 对比维度 | Traditional Centralized Escrow Groups (传统上押公群) | CHTS Zero-Custody Snapshot Escrow (已全量开放) | CHTS 2-of-3 On-Chain Co-Custody (最终安全审计中 · 即将开放) |
| :--- | :--- | :--- | :--- |
| **Platform Deposit Pool (资金池)** | Large centralized pool held by operator | **Zero (0 USDT held by platform)** | **Zero platform-only pool** (immutable on-chain contract) |
| **User Private Keys (私钥归属)** | Custodial or opaque admin wallets | **100% local on user device** (Self-Custody TRON wallet) | **100% local on user device** |
| **Can Platform Unilaterally Take Funds?** | Yes — single point of failure | **Mathematically Impossible** | **Mathematically Impossible** (requires 2-of-3 quorum) |
| **Rule Tampering Prevention** | Informal chat messages | **Immutable Snapshot + Red/Blue Line Diff** | **On-Chain Bound Term Hash + Snapshot** |
| **Anti-Fake Group Verification** | Easily cloned usernames/avatars | **Exclusive Anti-Counterfeit QR + Public Escrow Hall + Safety Numbers** | **Exclusive QR + Verified On-Chain Contract Address** |
| **Dispute Evidence Integrity** | Easily photoshopped screenshots | **HMAC Cryptographic Message Seals + 4D Anti-Sybil Trust Score** | **HMAC Seals + Cryptographic 2-of-3 Arbitration** |

---

## 3. Factual Status Commitment / 严格真实进度声明

- **Available Right Now**: All users and trade group owners can immediately use **Zero-Custody Snapshot Escrow** (red/blue custom rule diff, reusable templates, exclusive anti-counterfeit QR code, public escrow hall) together with the **Personal Self-Custody TRON Mainnet Wallet**.
- **Coming Soon (Audit Sprint)**: **TRON TRC20-USDT 2-of-3 on-chain smart-contract co-custody** is in final security audit and stress testing. It is **not** locking live funds prior to audit completion and public contract verification.
