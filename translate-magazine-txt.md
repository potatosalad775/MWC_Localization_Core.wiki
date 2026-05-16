# translate_magazine.txt — Yellow Pages magazine

The Yellow Pages classified magazine (the Finnish "PIKKULAINEN"-style parts magazine) is special: the game shuffles its ads from comma-separated keyword pools and rebuilds the price/phone line every time you open the screen. Doing that work in the normal `translate.txt` file would either lose the randomization or collide with other translations.

`translate_magazine.txt` exists to keep all of that contained.

## File format

Same `KEY = value` format as [[translate.txt|translate-txt]] — comments start with `#`, key is normalized to uppercase, multi-line `\n` works the same.

The file contains two kinds of entries:

1. The `PHONE` label, used to rewrite the price/phone line.
2. Magazine ad keywords — the comma-separated pool the game picks from when populating each ad.

## The `PHONE` label

The game generates magazine price lines using a Finnish format like `h.149,- puh.123456`. The plugin rewrites these into `<price> MK, <PHONE> - (08)<digits>` at runtime, using your `PHONE` translation as the literal label.

```ini
# Phone label for price lines
# Used in lines like "h.149,- puh.123456" -> "149 MK, ${PHONE} - (08)123456"
PHONE = 전화
```

With `PHONE = 전화`, the rendered line becomes `149 MK, 전화 - (08)123456`. Use whatever word means "phone" or "tel." in your language.

The plugin derives the rest of the line layout automatically from this entry — you don't need to spell out the surrounding `MK,` / `-` / parentheses.

## Magazine keywords

Each section of the magazine is fed from a comma-separated pool of short phrases. The shipping file groups them by source path with header comments — keep that structure, it makes finding the right block much easier:

```ini
## CARPARTS/PARTSYSTEM/PostSystem/VINLIST_TirePics
Orig. Corris 13" steel rims = 13인치 순정 Corris 스틸 휠
Alkp. Corris 13" peltivanteet = 13인치 순정 Corris 스틸 휠
14" Steel spoke rims = 14인치 액세서리 림
Tarvikevanteet 14" = 14인치 액세서리 림
Studded tires on 13" rims = 겨울용 타이어가 장착된 13인치 휠
Nastarenkaat 13" vanteilla = 겨울용 타이어가 장착된 13인치 휠

## CARPARTS/PARTSYSTEM/PostSystem/Keywords - LinesRandom1
Pile of parts for Rivett = Rivett 부품 더미
Läjä varaosia Corris Rivett = Rivett 부품 더미
Random pile of crap = 고철 한 뭉탱이
Satunnainen kasa romurautaa = 고철 한 뭉탱이
```

A few things to notice:

- **English and Finnish source lines coexist.** The game ships some keyword pools in Finnish and some in English (and some pools contain both). Translate every source you see — pairing the same translation to both the English and Finnish source covers all spawn variants.
- **Path-header comments** like `## CARPARTS/PARTSYSTEM/PostSystem/Keywords - LinesRandom1` are for human navigation only. The plugin doesn't parse them.
- **Short forms are fine.** Magazine ads have limited space; the shipping pack uses abbreviations like `headlgh.l = 좌.전조등` (left headlight) where the source is itself abbreviated (`headlgh.l`).

## Loading and override

`translate_magazine.txt` entries are merged into the same global dictionary as `translate.txt`. If a key appears in both files, whichever is loaded later wins — in practice that means **the magazine file is authoritative for the lines it covers**, so don't duplicate them in `translate.txt`.

## Reload

Save the file and press **F8** in-world. See [[Testing & Debugging|testing-and-debugging]] if changes aren't appearing.
