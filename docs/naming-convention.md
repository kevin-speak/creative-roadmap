# Naming convention

Source: [APAC Paid Marketing Naming Convention Builder](https://docs.google.com/spreadsheets/d/1E6WRPVDUh0fFNbWRoa9DxNiCHHQOQEU4KPzbXt9g3Bw/edit?gid=1579883954), tabs **TW Name Builder** and **HK Name Builder** (not the "Ad Name Builder" tab, which other APAC markets use with a different order). The rule took effect on 2026-11-23. Terms are defined in the Notion page "APAC Paid Creative Production – Shared Terms & Definitions". The code that implements this page is [`roadmap/naming.py`](../roadmap/naming.py); if the sheet changes, change the constants at the top of that file and this table together.

## The ten fields

| Code | Field | Values | Notion property |
|---|---|---|---|
| c1 | Country | `tw` · `hk` | `Market` |
| c2 | Production date | `YYMMDD` | `Production Date` |
| c3 | Campaign type | `promo` · `ongoing` | `Campaign Type` |
| c4 | Format | `video` · `image` · `carousel` | `Format` |
| c5 | Production type | `creator` · `licensed` · `inhouse` · `agency` · `freelancer` | `Production Type` |
| c6 | Version | `original` · `recut` · `whitelisted` · `actor` · `na` | `Version` |
| c7 | Creator name | lowercase free text, `na` when there is none; several creators joined with `+` | `Creator Name` |
| c8 | Language pair | `tw-en` · `tw-jp` (HK: `hk-en` · `hk-jp`) | `Market` + `Language Pair` |
| c9 | Description | lowercase free text: elements, concept, variation | `Description` |
| c10 | Note | size, spec, stage, OS (`1080x1920`, `app-testing`) — left off when empty | — (not stored; added at launch) |

No field may contain an underscore: `_` separates fields. Free text is lowercased, spaces become `-`, brackets and quotes are dropped.

```
Meta ad name   c1:tw_c2:261123_c3:ongoing_c4:video_c5:inhouse_c6:na_c7:audrey_c8:tw-en_c9:abroad-work-vlog-style
File name      c1!tw_c2!261123_c3!ongoing_c4!video_c5!inhouse_c6!na_c7!audrey_c8!tw-en_c9!abroad-work-vlog-style
With a note    c1:tw_c2:261123_c3:ongoing_c4:video_c5:inhouse_c6:na_c7:audrey_c8:tw-en_c9:abroad-work-vlog-style_c10:app-testing
```

The file name is the ad name with `!` instead of `:`.

What the terms mean, in short: **creator** = made for our ads; **licensed** = existing creator content we got rights to; **original** = the creator's final delivery used as is; **recut** = re-edited by us; **whitelisted** = run through the creator's account; **actor** = a creator performing our script.

Names written between 2026-11-16 and 2026-11-23 used a draft order (c8 description · c9 note · c10 language pair). They are not renamed; `roadmap.naming.parse` recognises them and reports `layout: draft-2026-11`.

## Where the name lives

Every roadmap row names itself. Two formula columns sit at the top of the row's Naming Convention section:

- **`Ad Name`** — the Meta ad name, c1–c9, recalculated whenever a naming field changes. Until Market, Production Date, Campaign Type, Format, Production Type, Version, Language Pair and Description are all filled it reads `⚠️ Missing: <fields>`. Creator Name may stay empty (`c7:na`). If `Description` already holds a full name (a legacy name, or one pasted from the sheet), that name is shown unchanged.
- **`File Name`** — the same string with `!`, for the designer hand-off; empty until the row can be named.

c10 is not a Notion field, because the testing copy and the scaling copy of one creative share a row: append `_c10:app-testing` (or a size) by hand when launching.

The formulas cannot be read through Notion SQL, so automation builds the identical string in code. `from_notion` in `roadmap/naming.py` is the twin of the formula; change both together.

```bash
python3 -m roadmap.naming row '{"Market": "TW 🇹🇼", "Production Date": "2026-11-23", "Campaign Type": "Ongoing", "Format": "Video", "Production Type": "Inhouse", "Version": "na", "Creator Name": ["Audrey"], "Language Pair": "TW-EN", "Description": "abroad work vlog style"}' --note app-testing

python3 -m roadmap.naming build --market tw --date 2026-11-23 --campaign ongoing --format video \
  --production inhouse --version na --creator Audrey --language tw-en \
  --description "abroad-work-vlog-style" --note app-testing
```

<details>
<summary>The <code>Ad Name</code> formula</summary>

```
lets(
  d, replaceAll(prop("Description"), "^\\s+|\\s+$", ""),
  mk, lower(first(split(format(prop("Market")), " "))),
  lp, format(prop("Language Pair")),
  cr, join(map(filter(prop("Creator Name"), lower(current) != "n/a" and lower(current) != "na"),
        replaceAll(replaceAll(replaceAll(replaceAll(lower(current),
          "[_\\s/\\\\:!|]+", "-"), "[()\\[\\]{}\\x27\\x22`,;]+", ""), "-{2,}", "-"), "^-+|-+$", "")), "+"),
  ds, replaceAll(replaceAll(replaceAll(replaceAll(lower(d),
        "[_\\s/\\\\:!|]+", "-"), "[()\\[\\]{}\\x27\\x22`,;]+", ""), "-{2,}", "-"), "^-+|-+$", ""),
  miss, join(filter([
        if(empty(prop("Market")), "Market", ""),
        if(empty(prop("Production Date")), "Production Date", ""),
        if(empty(prop("Campaign Type")), "Campaign Type", ""),
        if(empty(prop("Format")), "Format", ""),
        if(empty(prop("Production Type")), "Production Type", ""),
        if(empty(prop("Version")), "Version", ""),
        if(empty(prop("Language Pair")), "Language Pair", ""),
        if(ds == "", "Description", "")], current != ""), ", "),
  if(test(d, "^c1[:!]"), d,
    if(miss != "", "⚠️ Missing: " + miss,
      "c1:" + mk + "_c2:" + formatDate(prop("Production Date"), "YYMMDD")
      + "_c3:" + lower(format(prop("Campaign Type"))) + "_c4:" + lower(format(prop("Format")))
      + "_c5:" + lower(format(prop("Production Type"))) + "_c6:" + lower(format(prop("Version")))
      + "_c7:" + if(cr == "", "na", cr)
      + "_c8:" + mk + "-" + lower(last(split(lp, "-"))) + "_c9:" + ds)))
```

`File Name`: `lets(n, prop("Ad Name"), if(test(n, "^c1[:!]"), replaceAll(n, ":", "!"), ""))`

</details>

## One creative, one row

Two ads are the same creative when c1–c7 and c9 match. c8 (language pair) and c10 (stage, size, OS) do not make a new creative, so the testing copy and the scaling copy of one asset share a roadmap row and its `Ad ID(s)` list. `roadmap.naming.creative_key` is the single definition of this.

## Reading legacy names

Ads launched before the new convention use the old nine slots. They are never renamed; rows keep the full legacy name in `Description`.

```
c1!UGC_c2!video_c3!ugc_c4!testimonial_c5!ongoing_c6!Hua_c7!method.walking.PhoneSpeak_c8!GRWM-v2-ToeicGold_c9!app-testing
   type   media    source  angle          campaign   creator  elements                  descriptor         stage
```

`python3 -m roadmap.naming parse "<name>"` maps them onto the new properties:

| Legacy slot | Becomes |
|---|---|
| c2 `video` / `image` | `Format` |
| c5 `ongoing` / `promo` | `Campaign Type` |
| c3 `generic` (or an AI creator) | `Production Type` Inhouse, `Version` na |
| c3 `influencer` | `Production Type` Licensed, `Legacy Cate.` Influencer |
| c3 `whitelist` | `Production Type` Creator, `Version` whitelisted |
| c3 `ugc` | `Production Type` Creator |
| c1 `Static` / `Video` / `Motion` / `UGC` | `Legacy Cate.` (`-HK` suffix → `Market` HK) |
| c6 | `Creator Name` (matched to an existing option ignoring case) |
| c7 tokens | `Element` (ba, walking, urgency, …) and `Product Feature` (phonespeak, freetalk, …) |

The production-source rows are inferences, not facts: legacy names never said whether a UGC creator was commissioned or an actor. Automation only fills these on rows where the field is empty.

A legacy name is the same creative as another only when the whole name matches (ignoring case and spaces).
