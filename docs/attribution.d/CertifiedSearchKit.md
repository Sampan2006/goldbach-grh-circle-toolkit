# CertifiedSearchKit

Adapted from the goldbach-lab team's FiniteSearch.Core
(`lib-finite/FiniteSearch/Core.lean`, revision 1e9d8f527cace42efe87e037a9a7b202c9ac404d).
The graph and tile examples come from the same project. The independent
Kimi review contributed the eight-queens model, the hint sequence, and
the minimal-core prototype that motivated separate universes and an explicit
root theorem. No third-party proof text is included. License: Apache-2.0.

`run_sound` excludes compatible witnesses after successful kernel reduction
with a total reader. `split_sound` combines independent subtree proofs.
`refute_of_root` requires a proof that any solution yields a witness at the
chosen root. The checker provides no parser or runtime guarantee.
No external axioms or trusted external solver.

生成模型: OpenAI GPT-6 (V2 adaptation), Kimi (internal review and prototype)
Harness: Codex desktop (V2)
No human proof review is claimed.
