# goads

## Today Lead Master GridView font fix

The repository snapshot did not include `tcurrent_lead.aspx`, so the GridView
font fix is provided in `tcurrent_lead-gridview-font.css`.

Apply it by either:

1. Copying the CSS rules into the existing `<style>` block in
   `tcurrent_lead.aspx`, after the current `.tcustom-table` styles.
2. Or linking the file after the existing dashboard/table styles:

```html
<link href="tcurrent_lead-gridview-font.css" rel="stylesheet" type="text/css" />
```

The rules are scoped to `.tc-table-wrap .tcustom-table` so they normalize only
the Today Lead Master GridView font rendering.
