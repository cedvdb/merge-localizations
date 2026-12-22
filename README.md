

# merge_localizations

Merges multiple nested `.arb` files into one.

# Usage

Given the following file structure
```
/screens
  /screen1
    screen1.dart
    screen1.arb
  /screen2
    screen2.dart
    screen2.arb
/language
merge_localizations.yaml
```

and the following `merge_localizations.yaml` (all properties are optional)
```yaml
inputs-directories:
  - /screens
output-directory: /language
output-filename: language_en.arb
should-add-context: true
```



running `dart run merge_localizations` will combine `screen1.arb` and `screen2.arb` into a single  `/language/language_en.arb` file.

## One file per language

By default every `.arb` file is merged into the output file. To keep the
translations of a feature beside it, turn on `merge-per-language`:

```yaml
output-directory: ./language
output-filename: language_en.arb
merge-per-language: true
```

```
/screens/home
  home_en.arb
  home_fr.arb
/language
  language_en.arb  # merged from the _en files
  language_fr.arb  # merged from the _fr files
```

- The language is the code ending the file name: `_fr`, `_pt_BR`, `_zh_Hans`.
- Files without a code belong to the language of the output file, whose name
  must end with one.
- A file name ending in two or three lowercase letters after `_` is read as a
  language: `log_in.arb` would be language `in`. Name it `log_in_en.arb`.
- Once a language has a feature file, its merged file is generated: move all
  translations of that language into feature files first. Merged files of
  languages without feature files are left untouched.
- `should-add-context` applies to the output file only.
