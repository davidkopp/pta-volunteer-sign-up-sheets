# Working notes

WordPress plugin (PHP). No test suite. Block source is `blocks/src/index.js`, built output `blocks/build` is committed.

## PHP syntax check

`php` is not installed on this machine; use Docker:

```bash
docker run --rm -v "$PWD":/app -w /app php:8.3-cli sh -c 'php -l classes/class-pta_sus_public.php'
```

## Translations

The German catalog is edited in Loco (`X-Generator: Loco https://localise.biz/`), exported to `languages/pta-volunteer-sign-up-sheets-de_DE.po`, and compiled here. `.po`, `.pot` and `.mo` are all committed, and **the `.mo` must be recompiled after every `.po` change** — the site reads the `.mo`, so an uncompiled `.po` changes nothing.

`msgfmt`/`msgunfmt` come from gettext, already installed here; if missing:

```bash
sudo -n apt-get install -y gettext
```

Compile (`-c` fails the run on format errors):

```bash
msgfmt -c --statistics -o languages/pta-volunteer-sign-up-sheets-de_DE.mo languages/pta-volunteer-sign-up-sheets-de_DE.po
```

`msgfmt` silently drops fuzzy entries — same as Loco — so the "translated messages" count is what actually lands in the `.mo`.

Loco regenerates the `.po` from its own catalog, so a fresh export can drop entries whose strings are still in the code (seen for `Open Spots` in `classes/widget.php`). After compiling, diff the new `.mo` against the previous one and restore any lost front-end string:

```bash
git show HEAD:languages/pta-volunteer-sign-up-sheets-de_DE.mo > /tmp/old.mo
msgunfmt /tmp/old.mo -o /tmp/old.po
msgunfmt languages/pta-volunteer-sign-up-sheets-de_DE.mo -o /tmp/new.po
diff <(rg '^msgid ' /tmp/old.po) <(rg '^msgid ' /tmp/new.po)
```

Translations of strings from `blocks/src/index.js` (block editor panel labels such as `Sheet Settings`, `Order By`) are not maintained — only strings a site visitor sees are worth translating.
