I build AI tools for regulated industries and measure how often they are wrong. In each one the model reads, code decides, and a person checks what code cannot.

At Apple I taught software to groups from under five people to more than thirty, so I am used to explaining a tool to the people who will use it.

## Work

- **[State Captive Index](https://captiveindex.realtech.one/)**: a public index of US states' captive insurance law. Claims cite official sources and carry a grade; open questions are marked open. A weekly job re-checks the sources that code can read; the rest are opened by hand.
- **[ask-the-index](https://github.com/MattBurkhart/ask-the-index)**: a RAG tool that shows only the sentences code has checked. Every data update is re-tested on a frozen test set before it goes live. [Try it](https://ask.captiveindex.realtech.one/).
- **[index-retrieval-baseline](https://github.com/MattBurkhart/index-retrieval-baseline)**: does a RAG tool need vector search? Measured on a frozen test set: at 686 claims, the simpler design held. Then built on Databricks.
- **[captive-index-mcp](https://github.com/MattBurkhart/captive-index-mcp)**: an MCP server in TypeScript, and a Claude skill whose script holds each sentence of an answer to the claims it cites.
- **[loss-run-extraction](https://github.com/MattBurkhart/loss-run-extraction)**: Claude reads insurance loss runs from PDF, code checks the reading, and a person confirms the rest. On invented documents, one person: about a tenth of the time of keying by hand; 1 field wrong in 1,949 across three loss runs. Also on Microsoft 365 and Azure.
- **[captive-fit](https://github.com/MattBurkhart/captive-fit)**: a readiness check for a business weighing a captive insurance company, live in production. A few figures go in; an answer, the reasons for it and a two-page PDF report come out. [Try it](https://captivefit.realtech.one/).
- **[cstore-osha-enforcement](https://github.com/MattBurkhart/cstore-osha-enforcement)**: OSHA inspections at convenience stores since FY2004, modeled in SQL (DuckDB) and Python. The two agree on 11 published tables, cell by cell, and federal counts are within 1% of OSHA's published totals.

Each repository but the last has a video. Dashboards: [Tableau](https://public.tableau.com/app/profile/matt.burkhart).

## How I work

- AI coding agents write the code. I set each task, rule on every change to a number, and make every push and deploy.
- Plans are fixed before the test data exists, and tests include controls that must fail.
- [How one of these was built](https://github.com/MattBurkhart/index-retrieval-baseline/blob/main/docs/how-it-was-built.md), stop by stop: who did what, the rules, and how each stop was checked.
