# Liste TV

Sursa unică pentru toate aplicațiile TV: aplicația de pe televizorul Samsung (Tizen), site-ul (Vercel) și orice altă platformă de mai târziu. O modificare salvată aici ajunge peste tot la următoarea pornire a aplicației, fără reinstalare.

| Fișier | Ce conține |
| --- | --- |
| [`channels.json`](channels.json) | Lista de posturi: ordinea, categoriile, siglele și sursele. |
| [`blocklist.json`](blocklist.json) | Domeniile, IP-urile și linkurile care nu se folosesc niciodată. |

Aplicațiile citesc doar aceste două fișiere:

- `https://raw.githubusercontent.com/codrvt/tv/main/channels.json`
- `https://raw.githubusercontent.com/codrvt/tv/main/blocklist.json`

Dacă GitHub nu răspunde, aplicațiile folosesc copia salvată la ultima citire. Dacă nu au nici copia, folosesc fotografia acelorași fișiere inclusă la instalare. GitHub poate livra versiunea veche încă aproximativ 5 minute după o salvare.

## channels.json

Ordinea din fișier dă numerele posturilor din telecomandă (1, 2, 3…).

```json
{ "id": "digi24", "name": "Digi 24", "cat": "Știri", "urls": ["https://…/index.m3u8", "https://…rezerva.m3u8"], "logo": "logos/digi-24.png" }
```

- `id`: unic, fără spații. Aplicația ține minte poziția și eșecurile după el.
- `name`: numele afișat.
- `cat`: una dintre categoriile Generaliste, Știri, Sport, Filme, Documentare, Copii, Cultură și muzică, Divertisment, Religioase, Regionale, International. Se acceptă și Stiri, Muzica și Lifestyle.
- `urls`: sursa principală, apoi rezervele, fiecare începând cu `http`. Aplicația le încearcă pe rând, cu 8 secunde pentru fiecare. `"****"` înseamnă că sursa nu a fost încă furnizată: postul rămâne în listă ca „Sursă lipsă”.
- `logo` (opțional): calea unei sigle din aplicație (`logos/…`) sau un link `https://…`.
- `logoBg` (opțional): `"light"` pentru siglele închise la culoare.
- `tvgId` (opțional): ID-ul postului în lista publică iptv-org. După el se caută automat o sursă nouă dacă toate cad. Se acceptă doar fluxuri românești, de pe domenii deja folosite aici și neblocate.

O intrare greșită (fără `id`, cu o categorie necunoscută sau cu un link care nu începe cu `http`) este ignorată. Restul listei se încarcă normal.

## blocklist.json

Locul unic de unde se blochează surse pe toate platformele. Ce se adaugă aici e blocat peste tot; ce se șterge de aici nu mai e blocat nicăieri.

```json
{ "v": "exemplu.site", "note": "de ce e blocat", "added": "2026-11-29" }
```

- `hosts`: domenii. Se blochează și subdomeniile, deci `rundle.tv` blochează și `x.rundle.tv`. O intrare care începe cu punct (`.cfd`) blochează tot TLD-ul; folosiți-o cu grijă.
- `ips`: adrese IP.
- `urls`: linkuri; se potrivesc pe început (prefix).

Un link blocat nu se folosește în niciun fel: nici din lista de posturi, nici dintr-o listă importată manual, nici din căutarea automată pe iptv-org. Postul rămâne în listă, iar dacă nu-i mai rămâne nicio sursă, apare ca „Sursă lipsă”.

## Verificare în aplicație

Ecranul **Setări** (OK pentru lista de posturi, ◀ în categorii, apoi jos de tot) arată de unde s-au citit listele, câte posturi sunt active sau indisponibile, câte reguli de blocare sunt active și câte linkuri au fost blocate.
