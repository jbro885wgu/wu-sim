# WU: a business simulation you can rescue a failed company in

**Play it: https://jbro885wgu.github.io/wu-sim/**

One HTML file, no install, no server, nothing leaves your browser.

- **Continue a finished game:** loads O-Qarbon after quarter 6 (a bike company that lost 1.3M) and lets you try to rescue it.
- **New game:** starts like the real thing: quarter 1 is set-up only (cash, no inventory, no product), then the test market, then the internet campaign and reports, then R&D and investors. A checklist shows each quarter's tasks and the menu only shows what the quarter needs.
- **Save / load:** plain `.txt` file with a checksum (a hand-edited file is noticed).
- **Competitors' profiles:** the four rival firms, from the report numbers.
- **Rescue lab:** runs six plans side by side from the current state and charts them.
- **Model page:** nine self-checks run in your browser, including a control that must fail.

## Design record
Everything a later contributor needs is in [`design/`](design/README.md): sources, the exact formulas from the reports, decisions, every assumption and how to replace it, results, gaps and the test recipe.

## What is real and what is assumed
The scoring (Total Performance = the product of ten indicators), costs and capacity (printers, labor, overhead, excess-capacity charge, depreciation, stores, CD, emergency loan) are fitted to one company's quarter reports and replay its quarter 6 income statement to within 0.1%. How customers respond to advertising, price, reputation and features is an **assumption**, calibrated to quarter 6 sales, with every knob editable on the Model page. Rival growth after quarter 6 is an assumption too.

This is an unofficial reconstruction written for study. It is not the school's simulation and is not affiliated with or endorsed by any school or simulation vendor.

Page: https://jbro885wgu.github.io/wu-sim/ · Repo: https://github.com/jbro885wgu/wu-sim
