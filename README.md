# Tanku arēna

3D tanku spēle pārlūkā, iedvesmota no tanku kaujām. Tu esi vidējais tanks ar zalves lādētāju un lielkalibra automātu. Pretī ir ienaidnieki trīs klasēs: vieglie, vidējie un smagie. Var spēlēt vienam vai kopā ar pārinieku Stefanu.

Visa spēle ir viens fails `index.html`. Grafikai tiek izmantota bibliotēka [three.js](https://threejs.org) (r128), kas ielādējas no cdnjs.

## Kā spēlēt

- Atver `index.html` pārlūkā (Chrome, Edge vai Firefox) vai ieslēdz GitHub Pages un spēlē pa saiti.
- Datorā spēlē ar peli un tastatūru, telefonā vai planšetē ar pirkstiem (turi ierīci horizontāli).

| Taustiņš | Darbība |
|---|---|
| W / S | Braukt uz priekšu / atpakaļ |
| A / D | Griezt korpusu |
| Pele | Grozīt skatu un tēmēt |
| Kreisā poga | Lielgabals (4 šāviņu zalve) |
| Labā poga / Atstarpe | Lielkalibra automāts |
| Shift | Snaipera tēmēklis (ritenītis: ×3, ×6, ×10) |
| R | Pārlādēt abus ieročus |
| Esc / P | Pauze |
| M | Skaņa ieslēgta/izslēgta |
| H | Paslēpt vai parādīt apmācības padomus |

## Telefonā

- **Kreisā svira** (pieskaries ekrāna kreisajā pusē un velc): braukt un griezt korpusu.
- **Velc pa ekrāna labo pusi**: grozīt skatu un tēmēt.
- **Automātiskā tēmēšana**: kad ienaidnieks ir tēmēkļa tuvumā, skats pats seko tam (pie tēmēkļa uzraksts AUTO), tāpēc atliek tikai šaut. To var izslēgt iestatījumos.
- Tēmēt var arī, velkot pirkstu pa šaušanas pogu. Pagriežot tanku ar sviru, līdzi griežas arī skats.
- **Sarkanā poga**: šaut (turi, lai izšautu visu zalvi).
- **Mazā poga ar lodēm**: lielkalibra automāts.
- **Apļa poga**: snaipera tēmēklis (katrs pieskāriens tuvina vairāk, pēc ×10 aizveras).
- **Bulta**: pārlādēt. **Karogs**: pavēles komandai. **Augšā labajā stūrī**: pauze.
- Telefonā grafika sākumā ir „Zema”, lai spēle neraustītos.

## Pirmā kauja

Jauns spēlētājs, nospiežot **Kaujā!**, uzreiz nonāk vieglajā 1. istabā (6 ienaidnieki). Kreisajā augšējā stūrī ir apmācība: braukt, tēmēt, šaut, tuvināt tēmēkli un iznīcināt pirmo tanku. Katrs solis atzīmējas, kad to izdara. Kaujas sākumā lielā uzrakstā parādās mērķis.

## Ko spēlē var darīt

- **Kā uzvarēt:** iznīcini visus ienaidniekus (ar papildspēkiem kopā 10 vai 20) vai 2 minūtes nostāvi ienaidnieka bāzes zonā pie karoga.
- **Kā zaudēt:** ienaidnieki ieņem tavu bāzi vai iznīcina tavu tanku.
- **Kartes:** Meža drupas, Tuksnesis ar angāriem, Polija, Krievija (rudens).
- **Šaušana:** trīsdimensiju, ar rikošetiem. Šaut var zem vagoniem un caur spraugām. Sarkanā kontūra ap ienaidnieku nozīmē, ka šāviens trāpīs.
- **Vide, ko var sagraut:** koki, žogi un siena zārdi. Sašautus tankus var pastumt.
- **Ienaidnieku uzvedība:** viņi virzās uz tavu bāzi no aizsega uz aizsegu, ziņo cits citam, kur tevi redzējuši, un tevi ielenc.
- **Skaņas:** dators tās izveido pats.
- **Rezultāti:** kaujas beigās tabula rāda, cik tankus iznīcināji tu un cik Stefan.

## GitHub Pages

Repozitorijā atver **Settings → Pages**, izvēlies zaru `main` un mapi `/ (root)`, un saglabā. Pēc brīža spēle būs pieejama pa adresi `https://<lietotājvārds>.github.io/<repozitorijs>/`.
