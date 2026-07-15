# MB Minhaus — statinis pavyzdys (index.html)

Šitas aplankas turi tik vieną failą — `index.html`. Tai **pilnas svetainės pavyzdys**: 3D auksinis namo karkasas hero sekcijoje (statosi priklausomai nuo slinkimo, veikia ir kompiuteryje, ir telefone) + visos kitos sekcijos žemiau (statistika, paslaugos, kodėl mes, darbų eiga, mūsų darbai, atsiliepimai, kontaktai). Viską galima diegti į Vercel TIESIOGIAI, be jokio `npm install` ar build proceso.

## Kaip įkelti į Vercel (be kodo, per naršyklę)

1. Eikite į [vercel.com/new](https://vercel.com/new)
2. Pasirinkite **"Deploy without Git"** arba nuvilkite (drag & drop) šitą aplanką / zip failą tiesiai į Vercel puslapį
3. Vercel automatiškai atpažins, kad tai statinis puslapis (nes yra `index.html`), ir jokių papildomų nustatymų nereikės
4. Paspauskite **Deploy** — po kelių sekundžių gausite gyvą nuorodą

## Kaip įkelti per Vercel CLI

```bash
npm i -g vercel
cd minhaus-static
vercel --prod
```

## Kas viduje

- **3D namo statymosi efektas** (Three.js, CDN) hero sekcijoje — namas "statosi" priklausomai nuo slinkimo pozicijos (grindys → sienos → priestatas → baseinas → stogas → kaminas)
- **Veikia visuose įrenginiuose**, įskaitant telefonus ir planšetes — kompiuteryje papildomai veikia pelės 3D pasvirimo efektas, telefone — švelnus automatinis siūbavimas
- „Praleisti animaciją" mygtukas ir statybos eigos progreso juostelė
- Judanti paslaugų juosta, statistikos skaičiai, paslaugų kortelės, "Kodėl mes", darbų eigos žingsniai, projektų galerija, atsiliepimai, kontaktų forma su žemėlapiu

## Svarbu žinoti

Šis failas yra **greitos peržiūros demonstracija**, o ne pilnas gamybinis (production) projektas:
- Tailwind CSS ir Three.js kraunami iš CDN (reikalingas interneto ryšys)
- Kontaktų forma tik parodo sėkmės pranešimą, realiai nieko nesiunčia
- Nėra React Router — tai vienas puslapis su vidinėmis nuorodomis (anchor links)

Pilnai funkcionaliai, optimizuotai ir SEO paruoštai versijai naudokite `minhaus-website.zip` (React + Vite projektą) — ten yra visi 8 puslapiai, tikra kontaktų forma paruošta prijungti, ir viskas sukompiliuota tinkamai gamybai.
