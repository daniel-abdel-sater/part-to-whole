# DanBI Part-to-Whole for Power BI

**A free Power BI custom visual that shows how a total splits into parts, as a donut, a stacked bar or a waffle, with a legend table, a headline total and the change vs a comparison measure.**

**Latest version: 1.1.1.0** · Free, every feature included

---

## Download

[**DanBIPartToWhole.1.1.1.0.pbiviz**](DanBIPartToWhole.1.1.1.0.pbiviz). Open the file, then click **Download raw file**.

## Install

**Power BI Desktop**
1. Open your report.
2. In the **Visualizations** pane, click **•••** (Get more visuals) → **Import a visual from a file**.
3. Pick the `.pbiviz` file you downloaded. The Part-to-Whole icon appears in the Visualizations pane.

**Power BI Service**: open a report in edit mode, then follow the same steps in its Visualizations pane.

> If the import is blocked, your Power BI admin has turned off visuals imported from files. The setting is *Admin portal → Tenant settings → Allow visuals created using the Power BI SDK*.

## Quick start

1. Drag your **category column** (e.g. Region, Product, Channel) into **Legend**.
2. Drag your **value measure** (e.g. Revenue) into **Values**.
3. A donut appears with a legend table under it. To switch to a stacked bar or a waffle, go to Format pane → Chart → Chart type.

Want "▲ 9.3% vs PY"? Add a measure to **Comparison**. Want progress toward a goal instead of a split? Leave **Legend** empty and add a **Target**.

## Features

- **Three chart types**: donut, stacked bar (horizontal or vertical) and waffle. Switch in the format pane without rebinding fields.
- **Legend table** with share bars, %, values and a total row. It doubles as a selector: click a row to cross-filter.
- **Indicator**: the total, or the sum of the selected items, with an optional change vs a comparison measure.
- **Target mode**: with no Legend, shows a single value as progress toward a target.
- **Waffle options**: grid size, fill direction, start corner, cell gap and radius (a radius of 50 draws dots).
- **Themes**: Dark, Light or Transparent.
- **Works like a native visual**: cross-filter, cross-highlight, tooltips, report-page tooltips and the right-click menu.
- **Accessible**: keyboard navigation and high-contrast support.

## Documentation

- [**User Guide**](USER_GUIDE.md): every field, setting and interaction, with a sample data model and common gotchas.
- [**Privacy Policy**](PRIVACY_POLICY.md): the visual sends no data anywhere, uses no telemetry and makes no external requests.

## Support

- **Email**: [support@danbistudio.com](mailto:support@danbistudio.com)
- **Website**: [danbistudio.com](https://danbistudio.com)

Made by **Daniel Abdel Sater** · [DanBI Studio](https://danbistudio.com)
