# Blood Syntax

Highlights [Blood](https://github.com/anomalyco/blood) source files (`.blood`) in Orca. The plugin includes comment toggling, bracket matching, automatic closing pairs, and indentation rules.

## Install

Find **Blood Syntax** in the [Orca community plugin directory](https://orca.dev/plugins/gpeppers-aainsco/blood-syntax-orca), or run `orca plugin install gpeppers-aainsco/blood-syntax-orca`.

The [Material Icons `.blood` file icon](https://github.com/stablyai/orca-plugins/pull/139) is proposed separately. Once it is merged, select the Material Icons theme to use the icon.

The TextMate grammar is copied unchanged from [Anomaly's Blood editor support](https://github.com/anomalyco/blood/tree/2739e6d88230019c051e5884c6b1597b175daa01/editors/textmate) at commit `2739e6d88230019c051e5884c6b1597b175daa01`. The language configuration comes from the same commit; its `surroundingPairs` entries use the object format Orca requires. The grammar covers Blood keywords, effects, attributes, comments, numeric literals, raw and block strings, and string interpolation. The upstream MIT license is included.

This syntax-only plugin does not add diagnostics, completion, formatting, or a language server.
