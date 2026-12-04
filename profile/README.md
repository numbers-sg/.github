<div align="center">

<img src="https://raw.githubusercontent.com/numbers-sg/.github/main/profile/assets/numbers-sg-logo.png" width="84" height="84" alt="Numbers.sg logo" />

# Numbers.sg

### Singapore’s rates, prices and rules, each read from the agency or bank that publishes it.

SORA, T-bills, Singapore Savings Bonds, COE results, CPF, income tax, inflation and exchange rates for the Singapore dollar,
with the source and the time we last read it on every number.

[**Open data**](https://github.com/numbers-sg/data) · [Data API](https://numbers.sg/developers/) · [MCP server](https://numbers.sg/developers/#tools) · [Status](https://numbers.sg/developers/#status) · [numbers.sg](https://numbers.sg/)

</div>

---

## Get the data

```python
import pandas as pd
sora = pd.read_csv("https://raw.githubusercontent.com/numbers-sg/data/main/datasets/sora/sora.csv")
```

```bash
curl -s https://numbers.sg/api/v1/sora      # the newest rows, with when we last read MAS
```

- **[numbers-sg/data](https://github.com/numbers-sg/data)**: every openly licensed dataset as CSV and JSON, refreshed nightly, CC BY 4.0.
- **[numbers-sg/examples](https://github.com/numbers-sg/examples)**: notebooks for SORA, T-bill yields and COE premiums, with charts, that run in Colab as they are.
- **[Hugging Face](https://huggingface.co/numbers-sg)**: the same datasets as 7 Hub datasets (SORA, T-bills, Savings Bonds, COE, inflation, SGD exchange rates, income tax and CPF), ready for `load_dataset`.
- **[Data API](https://numbers.sg/developers/)**: free, no key, JSON or CSV, change feeds and dated copies for citing.
- **MCP server** for AI assistants: `https://numbers.sg/api/mcp` (no key, read-only).

## How the numbers are checked

1. **Read from the source.** A scheduled job reads each figure from the agency or bank that publishes it, as often as every 10 minutes. Figures that change rarely are kept by hand and re-read on a booked date, listed on the [update schedule](https://numbers.sg/update-schedule/).
2. **Matched every night.** A job compares each dataset with the table on its own page, cell by cell, before saving a dated copy.
3. **Labelled when late.** If a read is overdue, the page and the API say so, and still show the newest numbers we hold.
4. **Corrected in the open.** Every mistake is listed with its date and what changed on [numbers.sg/corrections](https://numbers.sg/corrections/).

How each dataset is read is set out on its own page, under “How we get these numbers”. The overall method: [numbers.sg/how-we-get-our-numbers](https://numbers.sg/how-we-get-our-numbers/).

## Who we are

Numbers.sg is edited by [Jeremiah Say](https://numbers.sg/about/jeremiah-say/) and published by [Numbers Publishing Pte. Ltd.](https://numbers.sg/company/), a Singapore company. It is independent: none of it is part of, endorsed by or paid by the Singapore Government or any of its agencies, it is not part of any bank, and no one pays for a figure, a ranking or a place on a page.

## Found a wrong number?

[Report it here](https://github.com/numbers-sg/data/issues/new?template=wrong-number.yml), or email hello@numbers.sg with the subject “Wrong number”. Reports of a wrong number are read first.
