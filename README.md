# Ísklifuraðstæður

Gróft mat á ísmyndun á íslenskum ísklifursvæðum, reiknað úr veðurathugunum
Veðurstofu Íslands og veðurspá Open-Meteo.

- `index.html` – síðan sjálf. Les `data.json` og reiknar ísstuðulinn í vafranum.
- `scripts/crags.json` – svæðin (nafn, hnit, hæð). Hnit og hæð eru áætluð; lagaðu þau hér.
- `scripts/fetch.py` – sækir mælingar og spá og skrifar `data.json`.
- `.github/workflows/update.yml` – keyrir `fetch.py` tvisvar á dag.

## Uppsetning

1. Settings → Pages → *Deploy from a branch* → `main` / `(root)`.
2. Actions → *Uppfæra veðurgögn* → *Run workflow* til að prófa fyrstu keyrslu.

## Líkanið

Hiti hvers svæðis er veginn úr allt að fjórum næstu sjálfvirku stöðvum (innan 60 km)
og leiðréttur fyrir hæð (0,65° á 100 m). Frostdagur bætir 0,6 × meðalfrosti dagsins við
stuðulinn (frost umfram 8° telst ekki með), hlákudagur dregur frá 1,2 × meðalhita auk
0,18 × úrkomu (mest 20 mm) í spánni. Stuðullinn er á bilinu 0–100: 10 = í mótun,
25 = líklega klifranlegt, 60 = feitur ís. Líkanið er nánast ókvarðað og tekur ekki tillit til
vatnsframboðs, áttarhorns, sólar eða vinds.

## Gögn

- [Veðurstofa Íslands – veðurathuganir](https://api.vedur.is/weather/)
- [Open-Meteo – veðurspá](https://open-meteo.com/) (ókeypis aðgangur er ekki ætlaður til nota í atvinnuskyni)
- [Ísalp – klifursvæði](https://www.isalp.is/en/category/crag)

## Aðstæðulýsingar

Raunverulegar lýsingar leiðrétta stuðulinn: á degi lýsingar er hann færður inn á bil
matsins (0 = enginn ís, 1 = þunnt, 2 = klifranlegt, 3 = góður ís) og reiknað áfram þaðan.

- `scripts/reports.json` – lýsingar skráðar beint í repo-ið.
- Google Form – hnapparnir á síðunni opna forútfyllt form sem hver sem er getur sent.
  Svörin lenda í Google Sheet sem síðan les beint (birt sem CSV), svo þau gilda innan
  nokkurra mínútna. Eyddu röð úr töflunni til að ógilda lýsingu.
- GitHub issues með merkinu `adstaedur` – lesin inn í `data.json` af daglegu keyrslunni.
  Aðeins þeir sem hafa réttindi á repo-inu geta sett merkið, svo lýsingar frá öðrum
  teljast ekki fyrr en eigandi bætir merkinu við. Taktu merkið af til að ógilda lýsingu.
