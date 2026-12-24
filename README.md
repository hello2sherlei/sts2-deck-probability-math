# Slay the Spire 2 Deck Probability & Combat Math Reference

Exact probability and expected-value formulas for deckbuilding optimization in Slay the Spire 2 (Necrobinder, Regent, Ironclad, Silent, Defect).

Live interactive web tools & 100+ ranked entries (100% free, zero login): **[DeckTiers — Slay the Spire 2 Tier List & Calculators](https://decktiers.space/)**

## 1. Hypergeometric Turn 1–3 Draw Odds

Probability of drawing at least 1 copy of a key card from a deck of size `N` containing `K` copies when drawing `n` cards:

```text
P(X >= 1) = 1 - C(N - K, n) / C(N, n)
```

| Deck Size (`N`) | Turn 1 (5 Draw) | Turn 1 + Bag of Prep (7 Draw) | By Turn 2 (10 Cards) |
|---:|---:|---:|---:|
| 15 cards | **33.3%** | 46.7% | 66.7% |
| 20 cards | **25.0%** | 35.0% | 50.0% |
| 25 cards | **20.0%** | 28.0% | 40.0% |
| 35 cards | **14.3%** | 20.0% | 28.6% |

Interactive calculators:
- [Hypergeometric Turn 1–3 Draw Odds Calculator](https://decktiers.space/draw-odds-calculator/)
- [Deck Size Bloat & Dilution Calculator](https://decktiers.space/deck-size-calculator/)

## 2. Snecko Eye Expected Cost Math

Snecko Eye randomizes drawn card costs uniformly over `{0, 1, 2, 3}`, yielding an exact expected energy cost of **`1.50`** per card while adding **`+2` cards drawn per turn**:

```text
Expected Cost Delta = 1.50 - ((0*c0 + 1*c1 + 2*c2 + 3*c3) / TotalCards)
```

- [Interactive Snecko Eye Cost Calculator](https://decktiers.space/snecko-eye-cost-calculator/)
- [Best 2–3 Cost Cards With Snecko Eye](https://decktiers.space/best-cards-with-snecko-eye/)

## 3. Silent Poison Catalyst & Defect Frost Focus Formulas

- **Catalyst / Catalyst+**: `Stacks_after = Base × M` (`M = 2, 3, 6, 9`), decaying by `-1` each turn → [Poison Catalyst 5-Turn Damage Calculator](https://decktiers.space/poison-catalyst-calculator/)
- **Defect Frost Focus**: `Passive Block / Turn = (FrostOrbs + LoopStacks) × max(0, 2 + Focus)` → [Defect Frost Focus Block Calculator](https://decktiers.space/frost-focus-block-calculator/)

## 4. 2026 Slay the Spire 2 Tier Lists & Custom PNG Maker

- [Custom PNG Tier List Maker (Zero Login)](https://decktiers.space/tier-list-maker/)
- [Necrobinder Card Tier List](https://decktiers.space/necrobinder-card-tier-list/) & [Regent Card Tier List](https://decktiers.space/regent-card-tier-list/)
- [Necrobinder vs Regent Comparison](https://decktiers.space/necrobinder-vs-regent/)
- [2026 Boss Relic Tier List](https://decktiers.space/boss-relic-tier-list/)
