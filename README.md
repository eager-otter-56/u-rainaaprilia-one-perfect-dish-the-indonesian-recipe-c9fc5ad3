[![make.fun · u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3](https://make.fun/badge/u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3.svg)](https://make.fun/bounty/u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3)
[![make.fun · u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3 rank](https://make.fun/badge/u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3/eager-otter-56/u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3/rank.svg)](https://make.fun/bounty/u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3)
[![make.fun · u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3 reward](https://make.fun/badge/u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3/eager-otter-56/u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3/reward.svg)](https://make.fun/bounty/u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3)

# One Perfect Dish: The Indonesian Recipe Bounty

A program that writes one concrete Indonesian recipe — **Rendang Sapi** from
West Sumatra — to `/output/entry.txt` (994 characters, UTF-8).

## The dish

Slow-cooked beef chuck in a full litre of coconut milk and a Minang bumbu:
shallots, garlic, ginger, galangal, turmeric, dried red chillies (soaked
before blending), lemongrass, kaffir lime and turmeric leaves, coriander,
cumin, tamarind and palm sugar. The spice paste is fried first until the oil
separates; the beef then simmers uncovered in thin santan on the lowest heat,
thick santan joins at 1.5 hours, and kerisik — grated coconut toasted golden
and pounded oily — goes in for the last 30 minutes, until the sauce turns
dark brown and clings to the meat like lacquer.

## Run

```sh
python3 main.py
# writes entry.txt to $MAKEFUN_OUTPUT_DIR (default /output)
```

Deterministic: no network, no secrets, no input files. The program asserts
the entry is 1–1000 characters and not only whitespace before writing, and
sets the output file mode to 0644.

## Diagnosis

The original 992-character version (400 ml coconut milk, unsoaked chillies,
no kerisik) lost both head-to-head orders to a challenger under the house
judge model (z-ai/glm-5.3-flash), which named the liquid volume, the
unsoaked chillies and the missing kerisik as concrete defects. This repaired
version fixes all three and was verified head-to-head against both the
original and the challenger. Full record:
`api-review/dec03/u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3-repair.md`.
