# DFX.swiss Security Policy and Bug Bounty Program

## The program in three sentences

1. In principle, everything reachable under the domain dfx.swiss is in scope.
2. DFX.swiss regards customer data and funds as especially worth protecting.
3. High Risk is everything that gives outside persons access to customer data they should not see, or
   access to financial assets they must not have access to.

The exceptions are listed under [Excluded items](#excluded-items) and
[Program-specific rules and intended behavior](#program-specific-rules-and-intended-behavior).

## About this document

This document is the DFX.swiss security policy and the complete definition of the DFX.swiss bug
bounty program: how to report, what is in scope and what is not, risk levels and rewards, and the
rules and intended behavior specific to DFX.swiss. The program runs on the Hacking-Lab platform of
Compass Security; the
[Compass Security program page](https://bugbounty.compass-security.com/service-details.html?id=14)
refers to this document for scope, rewards and rules.

This document may be updated at any time; the version on the default branch (`main`) of
[DFXswiss/.github](https://github.com/DFXswiss/.github) applies. Every change goes through a pull
request, so the git history of this file is its change log.

## How to report

- **Vulnerabilities:** submit them through the Hacking-Lab bug bounty platform:
  <https://bugbounty.hacking-lab.com/bugbounty> (program "DFX.swiss").
- **Security incidents** (for example a compromised account or a suspicious transaction): contact
  the DFX.swiss support team at <https://app.dfx.swiss/support>.

Please do not report vulnerabilities through public GitHub issues, pull requests or discussions.

The program follows the Compass Security
[Platform Standards](https://bugbounty.compass-security.com/platform-standards.html) and
[Terms and Conditions](https://bugbounty.compass-security.com/t&c.html). They define general rules of
engagement, eligibility for bounty rewards, netiquette, confidentiality requirements, and further
legal guidelines that apply to all participants.

## Scope and rewards

In principle, everything reachable under the domain `dfx.swiss` is in scope: the domain itself and
all of its subdomains, except for the [excluded items](#excluded-items). Examples:

- <https://api.dfx.swiss/> — the DFX API, an especially relevant target
- <https://app.dfx.swiss/> — the DFX web app (buy, sell, swap, KYC, support)
- <https://dfx.swiss/> — the DFX.swiss website
- <https://docs.dfx.swiss/> — the DFX.swiss documentation
- <https://dev.api.dfx.swiss/> — the development environment of the DFX API

The development environment under `dfx.swiss` is in scope: whatever can be abused there, for example
on <https://dev.api.dfx.swiss/>, is eligible for the bug bounty. You do not have to attack the
production infrastructure. The staging environment does not count, see
[Excluded items](#excluded-items).

A finding demonstrated in the development environment is rated as if it had been demonstrated in
production, provided the same flaw exists in production. A flaw that exists only in the development
environment, for example in test configuration, test accounts or test data, is rated Low Risk at
most.

The code of these repositories is also in scope:

- <https://github.com/DFXswiss/landing-page>
- <https://github.com/DFXswiss/frankencoin-wallet>

Other assets outside `dfx.swiss` are not in scope.

**DFX.swiss regards customer data and funds as especially worth protecting.** The risk level of a
finding therefore depends only on its impact, that is, on what it gives an outside person access to
or what harm it causes. It never depends on the domain, host or repository where it was found.

Rewards in CHF per risk level and severity.

| Risk level  | Low     | Medium       | High           | Critical        |
| ----------- | ------- | ------------ | -------------- | --------------- |
| High Risk   | CHF 500 | CHF 500-5120 | CHF 5120-20000 | CHF 20000-50000 |
| Medium Risk | CHF 300 | CHF 300-1280 | CHF 1280-5120  | CHF 5120-10000  |
| Low Risk    | CHF 100 | CHF 100      | CHF 100-256    | CHF 256-500     |

### High Risk

High Risk is everything that gives outside persons access to customer data they should not see, or
access to financial assets they must not have access to.

**Unauthorized access to customer data**, including:

- Reading or exporting personal data of other customers.
- Changing personal, account or payout data of other customers without authorization, for example the
  bank account or e-mail address of another customer.
- Access to KYC documents or identification data of other customers.
- Access to account or transaction data of other customers that is not public.

**Unauthorized access to financial assets** of DFX, its customers or merchants, including:

- Unauthorized access to, transfer or theft of funds.
- Manipulation of financial transactions, balances or settlements.
- Unauthorized creation or withdrawal of funds.
- Exploitation of payment processing or exchange mechanisms resulting in direct financial loss.

Eligibility for High Risk requires a demonstrated, practical impact on financial assets or customer
data. Theoretical impact alone does not qualify. The bounty is determined based on severity,
exploitability and the demonstrated exposure of funds or customer data. The maximum bounty of CHF
50000 is reserved for vulnerabilities with exceptional impact on funds or customer data.

### Medium Risk

Medium Risk is a finding that harms customers or DFX.swiss without giving access to customer data or
financial assets, for example:

- Bypassing a security control.
- Changing data or settings that are neither customer data nor financial.

### Low Risk

Low Risk is a weakness without a demonstrated effect on customers, their data or their funds.

## Excluded items

No rewards are granted for reported vulnerabilities on these targets:

- The DFX BTC Taro wallet app (Taro app) and its code at <https://github.com/DFXswiss/btc-wallet>
- All assets outside `dfx.swiss` that are not listed under [Scope and rewards](#scope-and-rewards)
- Any 3rd Party-Services (M365, O365, Atlassian, Azure, etc.), also when served under a `dfx.swiss`
  subdomain
- Code forked from external repositories and forked files left untouched
- Code intended for demo, testing purpose (non-production code); this refers to code, not to the
  development environment, which is in scope
- The staging environment: staging hosts under `dfx.swiss` do not count

## Program-specific rules and intended behavior

The following behavior is intended or an accepted risk. Reports whose demonstrated impact is limited
to it are not eligible.

### Access to support tickets via direct URL

Access to a support ticket via its direct URL is expected behavior.

Reason: a ticket can be opened and followed without an account; the random, unguessable ticket
identifier in the URL is what grants access to it, in the same way as a shared link.

### OpenCryptoPay payments with `minCompletionStatus = TX_MEMPOOL`

For OpenCryptoPay payments configured with `minCompletionStatus = TX_MEMPOOL`, merchants explicitly
accept the risk of releasing goods or services based on a provisional payment state and are expected
to verify the correct final settlement during reconciliation. Reports are not eligible where the
demonstrated impact is limited to missing, incorrect, false, or manipulated provisional settlement
information within this accepted risk.

Reason: merchants choose this setting knowingly to trade the finality of a payment for speed at the
point of sale; the final settlement remains verifiable.

### Issues that are already documented

Issues already documented in source code comments (for example TODO, FIXME), public issues or
development roadmaps are not eligible.

Reason: DFX.swiss develops in public; an issue that is already documented there is known and not a
new finding.

### Findings that require a compromised third party

Findings requiring the compromise of trusted third-party services, repositories, RPC providers or
token metadata sources are not eligible.

Reason: such a finding presupposes a successful attack on a party outside this program.

### Transaction details in WalletConnect confirmation dialogs

Missing or incomplete transaction details in WalletConnect confirmation dialogs are not eligible,
unless the transaction differs from what is presented to the user.

Reason: the transaction that is executed is the one that is shown; the missing detail alone causes no
harm.

## Acknowledgement

DFX.swiss may give public acknowledgment to individuals who have identified significant
vulnerabilities under the program and received bounties. On DFX.swiss acknowledge, Compass might
also choose to acknowledge you on websites or printed materials, unless you specifically request
your name to be excluded.

## References

- RFC 9116 security.txt: <https://dfx.swiss/.well-known/security.txt>,
  <https://api.dfx.swiss/.well-known/security.txt>, <https://app.dfx.swiss/.well-known/security.txt>
- Compass Security program page:
  <https://bugbounty.compass-security.com/service-details.html?id=14>; the text Compass publishes
  there is maintained in [bug-bounty/compass-program.md](bug-bounty/compass-program.md)
- [Platform Standards](https://bugbounty.compass-security.com/platform-standards.html)
- [Terms & Conditions](https://bugbounty.compass-security.com/t&c.html)
