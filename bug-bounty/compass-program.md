| Property | Value |
|---------------|-----------|
| Last Updated | 20.11.2026 |
| Max. Bounty | CHF 50'000 |
| Min. Bounty | CHF 100 |
| Avg. Bounty | CHF 1200 |
| Last Payout | 20.11.2026 |
| Budget | CHF 50'000 |

[Have an affinity for finance and crypto currencies? Lend a hand to secure currency exchange APIs and KYC services! +teaser+]()

DFX.swiss serves as a bridge between banks and the crypto space, providing easy means to private and corporate customers to buy and sell cryptocurrencies. DFX is focusing to continuosly expand its offering to as many blockchains as possible. It provides code and APIs for simplistic integration of on- and offramping into exchanges, websites or apps. DFX's dedicated BTC Taro mobile app is a powerful self-custody Bitcoin, Lightning and Taro Protocol wallet. Straight forward to use and completely open source.

[File a Bug +btn-link+](https://bugbounty.hacking-lab.com/bugbounty)

# Terms, Rules & Standards
This program follows the [Platform Standards](https://bugbounty.compass-security.com/platform-standards.html) and the [Terms and Conditions](https://bugbounty.compass-security.com/t&c.html). Please review both documents before testing or submitting any reports. They define general rules of engagement, eligibility for bounty rewards, netiquette, confidentiality requirements, and further legal guidelines that apply to all participants.

# Asset Lists
__[High Risk] [Low CHF 500] [Medium CHF 500-5120] [High CHF 5120-20000] [Critical CHF 20000-50000]__

Applicable to vulnerabilities for in-scope assets in Medium or Low scopes that enable **significant direct financial damage** to DFX, its customers or merchants, including:

* Unauthorized access to, transfer or theft of funds.
* Manipulation of financial transactions, balances or settlements.
* Unauthorized creation or withdrawal of funds.
* Exploitation of payment processing or exchange mechanisms resulting in direct financial loss.

Eligibility for the High Risk scope requires a demonstrated, practical financial impact. Theoretical financial losses alone do not qualify. The bounty is determined based on severity, exploitability and demonstrated financial exposure. The maximum bounty of CHF 50000 is reserved for vulnerabilities with exceptional financial impact.

__[Medium Risk] [Low CHF 300] [Medium CHF 300-1280] [High CHF 1280-5120] [Critical CHF 5120-10000]__
* https://api.dfx.swiss/
* https://services.dfx.swiss/

__[Low Risk] [Low CHF 100] [Medium CHF 100] [High CHF 100-256] [Critical CHF 256-500]__
* https://dfx.swiss/
* [CODE] https://github.com/DFXswiss/landing-page
* [CODE] https://github.com/DFXswiss/btc-wallet
* [CODE] https://github.com/DFXswiss/frankencoin-wallet 

# Excluded Items
The bug bounty **exclusion list** comprises targets that are excluded from the program, and no rewards will be granted for reported vulnerabilities on these targets.
* All assets not listed in the asset list
* Any 3rd Party-Services (M365, O365, Atlassian, Azure, etc.)
* Code forked from external repositories and forked files left untouched
* Code intended for demo, testing purpose (non-production code)

# Specific Program Rules
* Access to support tickets via direct URL is expected behavior
* For OpenCryptoPay payments configured with minCompletionStatus = TX_MEMPOOL, merchants explicitly accept the risk of releasing goods or services based on a provisional payment state and are expected to verify the correct final settlement during reconciliation. Reports are not eligible where the demonstrated impact is limited to missing, incorrect, false, or manipulated provisional settlement information within this accepted risk.

# Acknowledgement
DFX.swiss may give public acknowledgment to individuals who have identified significant vulnerabilities under the program and received bounties. On DFX.swiss acknowledge, Compass might also choose to acknowledge you on websites or printed materials, unless you specifically request your name to be excluded.

# References
* [Domain related security.txt](https://dfx.swiss/.well-known/security.txt)
- [Platform Standards](https://bugbounty.compass-security.com/platform-standards.html)
- [Terms & Conditions](https://bugbounty.compass-security.com/t&c.html)
