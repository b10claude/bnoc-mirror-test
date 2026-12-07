# Monitoring and data for a post-quantum signature soft-fork in 2027

b10c | 2026-12-07 04:42:43 UTC | #1

What tooling, monitoring, data, and data collection should we have for helping and monitoring the efforts outlined in https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166? If and when there's a soft-fork, what should be covered there?

-------------------------

b10c | 2026-12-07 04:48:18 UTC | #2

random thoughts:

- Once a PQ signature soft-fork activates, we depending on the level of panic and urgency then, we might see many people move their coins. This will, probably, create a fee-market again and might cause more people to RBF their transactions. This might be a good point in time to test fee-estimators (cc @ismaelsadeeq) and to have some RBF data-collection or monitoring set up.
- It might be interesting to cover the activation of the soft-fork in a live stream again. This probably needs some special tooling.
- ...

-------------------------

