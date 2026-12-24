People often ask whether an **.asbx** file is “just Excel” or “like Power BI.” Short answer: **no**. `.asbx` is Anthrena Studio Business Xtensions — Anthrena Desk’s own workbook format. Excel uses `.xlsx`; Power BI uses `.pbix`. Choose based on where you author and how you need to share.

## Side-by-side comparison

| Need | .asbx (Anthrena) | .xlsx (Excel) | .pbix (Power BI) |
| --- | --- | --- | --- |
| Native app | Anthrena Desk / Studio | Microsoft Excel | Power BI Desktop |
| Browser present | Yes — [Desk Viewer](/viewer) | Excel for the web / Office | Power BI service |
| Offline-first workbook | Designed for device-local analytics | Local files common | Often cloud-connected models |
| Presentation pages + charts | First-class in one file | Sheets / separate decks | Report pages in PBIX |

## When .asbx is the right choice

- You author in Anthrena Desk and want one file for sheets and board-ready pages.
- Recipients should present quickly in a browser via Desk Viewer.
- You care about keeping analysis on-device unless you choose a connection.

When stakeholders only need a grid export, Excel may still be the handoff format. When your org standardizes on Power BI, use that stack — do not expect Power BI to open `.asbx`.

## Sharing without converting

Prefer sending the `.asbx` plus a link to [how to open .asbx files](/blog/how-to-open-asbx-files), or a hosted `/viewer?url=…` link. Converting to `.xlsx` drops Anthrena presentation semantics.
