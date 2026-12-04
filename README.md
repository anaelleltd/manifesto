# Polkadot Fellowship Manifesto

Abstract: The Polkadot Fellowship is a rules-based ranked-membership organisation administered and empowered
through blockchain logic hosted on the Polkadot Network. In this paper, the goals of the organisation are discussed, as is the background of its creation. Its bylaws and membership rules are specified and relevant conventions described.

This document is provided as a LaTeX file `manifesto.tex`. It can be built using `latexmk manifesto.tex`.

## ADDENDUM: 
## [Polkadot Technical Fellowship Mandate] 04.12.2026 - Approved through [Fellowship referendum 690](https://collectives.subsquare.io/fellowship/referenda/690)

**Polkadot Technical Fellowship Mandate**

This proposal seeks to establish a mandate for the Polkadot Technical Fellowship to better align with recent and upcoming Polkadot network developments. This proposal does not replace the Technical Fellowship Manifesto, but rather complements its bylaws to specify Fellows’ undertakings in relation to other existing ecosystem organisations.


**1. Background**

The Polkadot Technical Fellowship is a collective that “aims to embody the expertise over the protocol, its formalisation and design which is utilised by any realisation of the Polkadot meta-protocol (i.e. a node implementation), as well as any specific realisation of the Polkadot runtime and any code or technology primarily utilised for the routine maintenance of the network and without which would seriously inhibit the network’s potential to sustain itself.” (Manifesto, Section 2.3)

The specifics of the technologies “required and primarily used for the Polkadot (Main) Network to continue operating and improving” (Manifesto, Section 2.3.1) inform and guide the day-to-day operations of the Polkadot Technical Fellowship, including “becoming a member, attaining a rank and maintaining it.” (Manifesto, Section 4)


**2. Goals**

Since its inception in November 2022, the Polkadot Technical Fellowship was mostly focused on “ensuring that the long-term interests of the Polkadot Network and the individuals critical to its maintenance and development are well-aligned”; and identifying “individuals possessing expert knowledge of the protocol and who are most likely to make future contributions.”  (Manifesto, Sections 2.3.2 and 2.3.3)

However, the Manifesto does not account for organisations external to the Polkadot Technical Fellowship that also actively contribute to the sustenance of the Polkadot network. In reality, beyond its mandate to provide “pedagogy, social support and, most difficult of all, cultural support” to its members (Manifesto Section 2.3.4), the Polkadot Technical Fellowship must deliver network upgrades in collaboration with various ecosystem organisations. 


**3. Responsibilities**

1. The Polkadot Technical Fellowship is the main entity maintaining the Polkadot runtimes. Its primary responsibility is to ensure that runtimes are working correctly.
2. The Polkadot Technical Fellowship is expected to contribute actively to the development of pallets used by the Polkadot runtimes.
3. The Polkadot Technical Fellowship is responsible for sourcing and/or developing any tooling and testing required to preserve the integrity of the Polkadot runtimes, including JAM-related specifications and JAM improvement proposals.
4. The Polkadot Technical Fellowship configures the code that goes into the Polkadot runtimes for technical upgrades, but the final decision on whether to approve or reject a runtime upgrade is made by OpenGov.
5. The Polkadot Technical Fellowship provides technical expertise to Polkadot network stakeholders and operators on best practices for configuring, deploying, and updating pallets used by the Polkadot runtimes.
6. The Polkadot Technical Fellowship can decide to fast track proposals through the `Whitelisted Caller` track. It does so only after assessing the technical merits and security features of these proposals. However, whitelisting a proposal does not equate to an endorsement from the Polkadot Technical Fellowship.


**4. Limitations**

The Polkadot Technical Fellowship does not operate the Polkadot network. It can give technical support and advice, but, beyond fast tracking technical proposals, the Polkadot Technical Fellowship has no special rights on the Polkadot network and cannot be held accountable for hacks or exploits.

The Polkadot Technical Fellowship does not own the Polkadot network. It cannot unilaterally decide nor implement Polkadot network’s roadmap. Therefore the Polkadot Technical Fellowship cannot be liable for actions taken by other Polkadot network organisations with whom it collaborates.


## AMENDMENTS:
## [Draft 6] 02.02.2026 - Approved through Fellowship referendum TBC

### All sections:
- Replaced: "Evidence(s)" with "Argument(s)"
- Replaced: "Grading(s)" with "Evaluation(s)"
- Fixed: various typos

### Section 2.3.1 Specifics
- Replaced: “the Polkadot libp2p-based peer networking protocol;” with “the Polkadot networking stack;”
- Replaced: “user-interface code required to practically execute upgrades to the Polkadot (Main) Network; and” with “user-interface code required to carry out the technical work (designing, programming, debugging) required to maintain Polkadot (Main) Network, including operational upgrades; and”
- Added: “core technologies needed to enable the existence of the Polkadot Network and its Native feature set;” 
**Note: The “Native feature set” can represent new functionality present in AssetHub (contracts, DEXs, etc), native stablecoin (!= stablecoin implemented by another parachain team), native storage/messaging solutions (Bulletin-chain, Statement-store), new functionality in People chain (PoP), etc. “Polkadot Network” means anything that lives in Polkadot relay and system chains.**

### Section 4.1 Entry
- Replaced: “If the promotion is approved, they attain Membership and their associated rank increments to a value of one.” With “If the promotion is approved, they attain Membership and their associated rank increments to a value of one, unless stated otherwise.”

### Section 4.2 Promotion
- Replaced: “If the promotion is approved, their associated rank is incremented by one.” With “If the promotion is approved, their associated rank is incremented by one, unless stated otherwise.”
- Added: “Note: Fellows reserve the right to increment the rank of a candidate or a member by two. This is a special case that should be thoroughly reviewed by all Members of rank at least three or approved through a general Polkadot referendum.”

### Section 4.3 Continuation
- Replaced: “There is no concept of suspension. Members are expected to be able to defend their rank every three or six months.” With “There is no concept of suspension. Members are expected to be able to defend their rank every three or six months, even when placed on a passive allowance.”

### Section 6 Rank Specifications
- Replaced: "Requirements" with "Requirements for [xyz Dan]"


## TODO:

- References
- Spell-check
- Content: Appendix B
- Content: Remove Appendix C into forum topics
