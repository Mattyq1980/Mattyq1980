[← Matthew’s portfolio](../README.md)　 /　 Business tools

# Business accounting and automation

**Local studio tools · Node.js, JavaScript, SQLite and CSV**

Running a made-to-order shop gave me two recurring questions. Can I trace a marketplace payment back to the transactions behind it? Can I quote a custom order before I know which package it needs?

## From payout to review

The accounts view separates sales, platform charges, payouts and supplier costs. It uses import references to catch duplicate records. An equal amount within seven days can suggest a match between a payout and a bank entry. A person still has to confirm the match.

The reporting view can group transactions by calendar year or by UK tax year. A focused test rerun on 20 December 2026 checked the change from 5 to 6 April and confirmed that both filters still work.

## From dimensions to a quote

The pricing tool uses the size and quantity of a design to estimate materials and packaging. A small flat order might share an envelope. A mug or a rolled print needs a separate package. The tool keeps estimates separate from recorded costs, so trying a different supplier price leaves earlier orders intact.

The December 2026 catalogue review covered **98 archived listings**. Of those, **26** had editable templates in the shop preview. These are catalogue counts. The preview does not take orders.

[Return to the portfolio →](../README.md)
