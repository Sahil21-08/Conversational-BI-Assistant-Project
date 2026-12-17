Overview — chat-loop assistant: natural-language question → grounded SQL → live result → concise answer with follow-up memory
Architecture — bronze → silver → gold medallion diagram plus the star-schema table (grain, row counts, net_line_amount formula)
How it works — the three notebook parts, self-correcting SQL retries, and the number formatting
Grounding conventions table — the verified rules (line-grain counts, surrogate-key joins, 'n/a' exclusion, Q4 2025 anchor) that make the numbers trustworthy
Quick start — prerequisites, run order, and options (verbose=True, show=False, model swap)
Verification — the 3/3 benchmark table against ground truth (₹107,311,509.55 / 53,364 orders)
Sample questions + headline findings — nine starter questions and the validated insights (93.1% repeat-customer revenue, ₹1,317 vs ₹2,584 shipping AOV, etc.)
Project structure & security notes — the companion assets and the no-PAT unified-auth approach
