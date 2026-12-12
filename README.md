# Dětské herní centrum 🎈

Responzivní HTML herní centrum pro děti přibližně od 2,5 do 6 let. Rozvíjí paměť, pozornost, sebekontrolu, slovní zásobu a všeobecný rozhled. Celá aplikace je jeden HTML soubor — funguje v prohlížeči na tabletu, mobilu i počítači, po stažení i offline.

**▶ Hrát online:** https://sulcl.github.io/Hern-centrum/

## Jak se hraje

1. Vyber profil: **Mini hráč** (cca 2–4 roky), **Mega hráč** (cca 5–7 let) nebo **Sourozenci spolu**.
2. Vyber hru a obrázkové téma.
3. Obtížnost se nastaví sama podle profilu, úroveň 1–3 jde změnit přímo ve hře.

Za každé dokončené kolo dítě získá hvězdičku. Hry nemají prohru ani časový tlak — po opakovaných chybách se správná odpověď jemně rozsvítí jako nápověda. Nápověda, jak se která hra hraje, se ukáže při prvním spuštění a kdykoli přes tlačítko **?** nahoře.

## Hry

| Hra | Co rozvíjí |
|---|---|
| Pexeso | paměť, hledání dvojic |
| Najdi stejný | pozornost, rychlé porovnávání (ve stylu Dobble) |
| Kimova hra | paměť, všímavost — co zmizelo? |
| Semafor | sebekontrola, čekání na signál |
| Pořadí | pracovní paměť, opakování řady |
| Co sem nepatří? | kategorizace, pozornost |
| Najdi obrázek | vizuální hledání |
| Třídění | držení pravidla a jeho přepnutí |
| Nedotýkej se! | inhibice — ťukej jen na správné obrázky |

## Obrázková témata

Každé téma má 20 obrázků: 8 základních pro mladší dítě a 12 dalších pro starší.

- 🐶 Zvířata (včetně skutečných zvuků zvířat)
- 🌻 Rostliny
- 🍎 Jídla
- 🚗 Doprava
- 🏠 Domov
- 👕 Oblečení
- 🎸 Hudební nástroje
- 👩‍⚕️ Povolání
- 🌦️ Příroda a počasí

V některých hrách se pod obrázkem ukazuje i jeho český název, takže starší dítě trénuje čtení a mladší slovní zásobu s pomocí rodiče.

## Vlastnosti

- **Sourozenecký režim** — děti se střídají na tahu, barevný rám ukazuje, kdo je právě na řadě; hrají spolu, ne proti sobě.
- **Zvuky jen při interakci** — ťuknutí, správná odpověď, jemný zvuk při chybě, signál tahu a skutečné zvuky zvířat. Žádná hudba na pozadí ani mluvené pokyny. Zvuk jde kdykoli vypnout.
- **Bez registrace a bez sledování** — hvězdičky a nastavení se ukládají pouze v prohlížeči zařízení (`localStorage`), nic se nikam neposílá.
- **Offline** — po stažení souboru `index.html` hra funguje i bez internetu, třeba na cestách. Na tabletu/mobilu si ji lze přidat na plochu jako aplikaci.

## Technické informace

- Jeden samostatný soubor `index.html` (HTML + CSS + JavaScript, obrázky i zvuky vložené přímo v souboru, cca 5 MB).
- Žádné závislosti, žádný build, žádný server — stačí prohlížeč.
- Doporučená struktura repozitáře:

```text
.
├── index.html   ← samotná hra
└── README.md    ← tento soubor
```

## Zveřejnění přes GitHub Pages

1. Vytvoř nový repozitář a nahraj do něj `index.html` a `README.md`.
2. V repozitáři otevři **Settings → Pages**.
3. V části **Build and deployment** zvol zdroj **Deploy from a branch**, větev `main` a složku `/ (root)`, potvrď tlačítkem **Save**.
4. Po chvíli bude hra dostupná na adrese `https://sulcl.github.io/Hern-centrum/`.

## Licence a zdroje

Rodinný nekomerční projekt vytvořený pro vlastní děti.

- Zvuky zvířat pocházejí z [Wikimedia Commons](https://commons.wikimedia.org/) pod licencemi CC BY / CC BY-SA / CC0, případně jako volné dílo.
- Obrázky byly posbírány z webu pro soukromé domácí použití; práva k nim náleží jejich autorům a držitelům.

Pokud jsi držitelem práv k některému obrázku a přeješ si jeho odstranění, ozvi se prosím přes Issues tohoto repozitáře.
