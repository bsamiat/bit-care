# BitCare - Transparent Charity Platform

**BitCare** is a decentralized charity management platform built on the **Stacks blockchain**, designed to bring **transparency**, **accountability**, and **trust** into the donation ecosystem. This smart contract ensures that every donation is traceable, and fund utilization is milestone-driven and publicly verifiable on-chain.

## Key Features

- **Role-Based Access Control**
  - Admin, Moderator, and Beneficiary roles enforce structured permission levels.
- **Beneficiary Registration & Management**
  - Moderators can onboard verified beneficiaries with clear funding goals.
- **Transparent Donation Tracking**
  - Direct STX donations recorded immutably on-chain.
- **Milestone-Based Fund Utilization**
  - Admins approve fund usage proposals tied to specific milestones.
- **On-Chain Auditing**
  - Every transaction, donation, and utilization step is recorded and queryable.

## Architecture Overview

| Actor        | Capabilities |
|--------------|--------------|
| **Admin**     | Approves fund utilization proposals, assigns roles |
| **Moderator** | Registers beneficiaries |
| **Beneficiary** | Submits fund utilization proposals |
| **Donor**     | Sends STX to registered beneficiaries |

All operations are governed by a strict permission system to prevent misuse.

## Data Models

### Roles

```clojure
{ user: principal } => { role: uint }
```

### Beneficiaries

```clojure
{ id: uint } => {
  name: string-utf8(50),
  description: string-utf8(255),
  target-amount: uint,
  received-amount: uint,
  status: string-ascii(20)
}
```

### Donations

```clojure
{ id: uint } => {
  donor: principal,
  beneficiary-id: uint,
  amount: uint,
  timestamp: uint
}
```

### Fund Utilization

```clojure
{ id: uint } => {
  beneficiary-id: uint,
  milestone: uint,
  description: string-utf8(255),
  amount: uint,
  status: string-ascii(20)
}
```

## Core Functions

### Role Management

- `set-role(user, role)` — Assign a role to a user (Admin only).
- `remove-role(user)` — Remove a user's role (Admin only).

### Beneficiary Management

- `register-beneficiary(name, description, target-amount)` — Register a new beneficiary (Moderator only).
- `get-beneficiary(id)` — Fetch details of a specific beneficiary.

### Donation Workflow

- `donate(beneficiary-id, amount)` — Make a donation in STX to a beneficiary.
- `get-donation-by-id(id)` — Retrieve donation details.
- `get-donation-count()` — View total number of donations.

### Utilization Tracking

- `add-utilization(beneficiary-id, description, amount)` — Propose a fund usage milestone (Admin only).
- `approve-utilization(beneficiary-id, milestone)` — Approve proposed fund utilization (Admin only).
- `get-utilization-by-id(id)` — View utilization entry.
- `get-utilization-count()` — View total number of utilization entries.

## Error Handling

| Error Name                   | Code     | Description                            |
|-----------------------------|----------|----------------------------------------|
| `ERR-NOT-AUTHORIZED`        | `u100`   | Unauthorized operation attempt         |
| `ERR-ALREADY-REGISTERED`    | `u101`   | Redundant registration request         |
| `ERR-NOT-FOUND`             | `u102`   | Record not found in map                |
| `ERR-INSUFFICIENT-FUNDS`    | `u103`   | Not enough STX to complete operation   |
| `ERR-BENEFICIARY-NOT-FOUND` | `u104`   | Invalid beneficiary reference          |
| `ERR-UTILIZATION-NOT-FOUND` | `u105`   | Utilization record not found           |
| `ERR-INVALID-INPUT`         | `u106`   | Fails validation checks                |

---

## Deployment Notes

Upon deployment:

- The deployer is assigned as the contract `Admin` and `Owner`.
- The contract owner can then assign roles and manage access.

```clojure
(initialize-contract)
```

> **Security Consideration:** Role management ensures no user can escalate privileges arbitrarily. Contract owner cannot modify their own role.

## About Stacks

[Stacks](https://www.stacks.co/) brings smart contracts and dApps to Bitcoin. BitCare leverages Stacks to ensure every donation and utilization is anchored in Bitcoin’s immutable security
