# The SupChains Way, as a skill for Claude

The SupChains Way is the method we apply at SupChains on every demand planning and inventory
planning project. It holds 13 practices and the 16 articles behind them, written by Nicolas
Vandeput, author of *Demand Forecasting Best Practices* and *Inventory Optimization: Models and
Simulations*.

This plugin gives Claude one skill, `supchains-way`. Ask Claude about forecast accuracy and KPIs,
Forecast Value Added (FVA), machine-learning forecasting, forecast changes by planners, S&OP,
segmentation, outliers, safety stock or service levels. Claude then answers with our position, gives
the reason, and links the source article on [supchains.com](https://supchains.com/supchains-way/).

The plugin holds text only. Your questions stay with Claude: SupChains receives nothing.

## Install

**Claude Code**

```
claude plugin marketplace add SupChains/supchains-way
claude plugin install supchains@supchains
```

**Claude (web, desktop app and Cowork):** the listing in Claude's plugin directory is waiting for
Anthropic's review.

**ChatGPT and Codex:** the same skill is in OpenAI's plugin directory, under
[SupChains](https://chatgpt.com/plugins/plugins_6ac50bbc556081919bddf72244a86770).

**Other agents that read skills:** copy the folder `skills/supchains-way/` into your agent's
skills folder.

## Try it

- Should I use MAPE to measure my forecasts?
- How should I set safety stock for 5,000 products?
- Do my planners' forecast changes add value?

## Source and licence

The skill condenses [The SupChains Way](https://supchains.com/supchains-way/) (version September
2026). The full articles as PDFs and the infographics are free on that page. Licence:
[CC BY-NC-ND 4.0](LICENSE). To apply the SupChains Way in your own company, or for a training:
[supchains.com/lets-talk](https://supchains.com/lets-talk/).
