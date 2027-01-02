# AGENTS.md — CommandPalette

FacturaScripts plugin (2025+, PHP 8.1+) that opens a command palette with Ctrl+K or Cmd+K to go to
any page or create a record. `CLAUDE.md` only imports this file.

## How it fits together

| Path | Purpose |
|---|---|
| `Extension/View/MenuTemplate_JsFooter_100.html.twig` | Loads the palette on every page and gives it its data |
| `Assets/JS/CommandPalette.js` | The palette. Plain JavaScript, no build step |
| `Assets/CSS/CommandPalette.css` | Styles |
| `Init.php` | Empty on purpose: the view extension does the loading |
| `Translation/` | One JSON file per language |

- The name of a view extension is `{ParentTemplate}_{Position}_{Order}.html.twig`.
- The commands come from the links of the navigation bar, so the palette only offers pages that the
  user can already see.
- The template passes `commandPaletteCreatePages`, the `Edit…` pages that the user may update, and
  the script only offers "new" for those. Keep that permission check in the template.
- The script has no access to the translations of the server. A new text needs its key in
  `Translation/` and in the `commandPaletteTranslations` object of the template.

## Rules

- Escape anything from the page, the user or the translations before inserting it as HTML:
  `escapeHtml()` and `transHtml()`. The template passes the translations as JSON, without escaping.
- Keep the palette usable with the keyboard alone, and its ARIA attributes up to date.
- Never modify the core. Code and comments in English. PHP follows PSR-12, 120 characters per line.
- Keep changes small and existing behavior intact, and update the tests of what you touch.

## Commands

The PHP commands need Docker and start the containers themselves.

```bash
make upd         # http://localhost:8080
make lint-js     # Biome
make format-js   # Biome, rewrites files
make test-js     # node --test
make lint        # PHPCS, must be clean
make format      # PHP CS Fixer, rewrites files
make test        # PHPUnit inside the container
make package VERSION=2   # ZIP with git archive; the version is an integer
```

JavaScript tests are in `Test/js/` and CI requires 90 % line coverage of `Assets/JS/`. PHP tests are
in `Test/main/` and run on PHP 8.1–8.5. The ZIP leaves out what `.gitattributes` marks
`export-ignore`: add any new development file there.
