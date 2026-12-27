# Row Anchor

Keep manual scheduling notes attached to the correct records when a refreshed CSV changes row order.

**[Download Row Anchor ($29)](https://ailoopguard.gumroad.com/l/row-anchor)**

## Before and after

| Master record ID | Order | Manual notes |
|---|---|---|
| 101 | Panel | Tuesday |
| 102 | Bracket | Friday |

| New export order | Order | Output notes matched by ID |
|---|---|---|
| 102 | Bracket | Friday |
| 101 | Panel | Tuesday |
| 103 | Spacer | *(blank)* |

Try the [master CSV](examples/master_sample.csv) and [reordered export](examples/reordered_sample.csv) with the purchased tool:

```sh
python row_anchor.py master_sample.csv reordered_sample.csv synced.csv --key ID --keep Notes
```

Row Anchor runs locally on Python 3.10+. It refuses blank, duplicate, or missing IDs and malformed rows. It writes a new CSV and refuses to overwrite an existing file. Formula-like values are prefixed with an apostrophe to reduce spreadsheet formula injection risk. Workbook formatting, formulas, and macros are outside the CSV workflow.

## More Utilities by AI Loop Guard

| Utility | Use |
|---|---|
| [VeriProof Formula Check](https://ailoopguard.gumroad.com/l/veriproof-formula-check) | Check whether two integer formulas are exactly equivalent |
| [AI Loop Guard storefront](https://ailoopguard.gumroad.com/) | Browse local software utilities |
