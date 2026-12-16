# SEO, slug i okładka

## Uwagi Kuby

_(miejsce na Twoje uwagi — AI tej sekcji nie zmienia)_

## Opis SEO (Substack: „SEO description”)

- 120–160 znaków, jedno zdanie (czasem dwa krótkie).
- Wymienia tematy z tytułu wydania, każdy z konkretem: „Stripe przejmuje OpenRouter za 7 mld $”,
  „GPT-6 Astra bije rekordy”, „Nvidia przejmuje Hugging Face za 12,9 mld USD”.
- Może dorzucić jeden dodatkowy mocny temat, którego nie ma w tytule.
- Kończy się krótkim wezwaniem albo kontekstem: „Sprawdź najważniejsze newsy AI tego tygodnia.”,
  „– przegląd najważniejszych newsów AI tego tygodnia.”. Nie za każdym razem tym samym.
- Nazwy własne i liczby zostają, bez emoji.

Przykład (#38): „Nowa Siri od Apple, spór Amodei kontra Huang o tempo rozwoju AI i ekspansja Waymo
w Las Vegas – przegląd najważniejszych newsów AI tego tygodnia.”

- **Opis SEO bywa wstępem.** W #37 i #48 Kuba zastąpił opis SEO całym wstępem wydania (kilka zdań, ponad 160 znaków, z „;)”)
  — 2× w dzienniku. Dlatego propozycja SEO ma być spójna ze wstępem (te same tematy, te same konkrety, ta sama kolejność),
  tak by pierwsze zdanie dało się wziąć jako opis; Kuba i tak może wkleić wstęp w całości.

- Po zmianie tytułu przez Kubę (#40, #43, #44) opis SEO pisze się od nowa pod wybrany tytuł (w #44: te same trzy tematy co w tytule, każdy z liczbą — 16,3 mld $, 60 tysięcy osób, 95 mld $): te same trzy tematy, nazwy pełne (np. „Basal Omni”), bez tematów z odrzuconych propozycji.

## Slug

`wydanie-<nr>-<tytuł po dwukropku>`: małe litery, bez polskich znaków (ą→a, ł→l, ż/ź→z…),
spacje i znaki interpunkcyjne na `-`, bez podwójnych myślników.
Przykład: `wydanie-38-nowa-siri-od-apple-debata-o-spowolnieniu-ai-i-waymo-w-las-vegas`.

## Napis na okładce

`#<nr>: <tytuł po dwukropku>`, np. „#38: Nowa Siri, debata o spowolnieniu AI i Waymo w Las Vegas”.
Mieści się w 3 liniach. Gdy tytuł jest za długi, skracamy tematy (np. „Nowa Siri od Apple” → „Nowa Siri”),
zamiast zmniejszać font.

## Przykłady poprawek (AI → Kuba)

_(uzupełnia `ucz-sie` na podstawie dziennika)_

- #37 opis_seo: „GPT-6 Astra bije rekordy, Nvidia przejmuje Hugging Face za 12,9 mld USD…” → zastąpione
  osobistym, wielozdaniowym wstępem kończącym się „Zapraszam do lektury!” (nie 120–160 znaków, nie
  styl SEO) — pojedynczy przypadek, możliwe że Kuba wkleił tu treść wstępu przez pomyłkę w admince;
  obserwować, czy się powtórzy, zanim zmienimy regułę formatu.
- #40 opis_seo: „OpenAI dots…” → „OpenAI Dots…” — jedyna zmiana; nazwa produktu wielką literą (jak w tytule). Opis SEO nie nadążył za tytułem (zostało „agent, który włamał się do rządu Australii”, a w tytule jest Nokia) — SEO ma wymieniać tematy z wybranego tytułu.
- #43 opis_seo: „5% akcji Anthropic na fundusz, Apple HomeView z Siri i otwarty Muse Spark od Mety…” → „Sauna od Wordware, polski model Basal Omni na szczycie JevBench i PLLuM w sądzie…” — SEO przepisane pod nowy tytuł (jak w #40); „Basal” → „Basal Omni”.
- #45 opis_seo: napisany od nowa pod własny tytuł Kuby („TesterArmy to teraz e2e z 8 mln $, Karpathy buduje HackerTube w dwie godziny, a Lovable opowiada o przebudowie – przegląd newsów AI tego tygodnia.”, 146 znaków), przyjęty bez zmian — tak samo jak w #40, #43, #44; mieści się w 120–160 znakach, gdy każdy temat ma jeden konkret.
- #48 opis_seo: „Claude i hipoteza Riemanna, agent Claude Ship do review kodu oraz debiut Anthropic na Nasdaq – przegląd newsów AI tego tygodnia.” → cały wstęp wydania („Matematyk z Anthropic twierdzi, że… Jensen Huang wraca na stanowisko prezesa… ;)”) — druga taka podmiana po #37; AI wymieniło też „debiut Anthropic na Nasdaq”, którego nie ma w tytule ani we wstępie (SEO ma trzymać się tytułu).
- #51 opis_seo: „GPT-6.3 Astra z trybem trwałym, nowy agent w Gemini i Skydive…” → „GPT-6.3 Astra z trybem trwałym, Dario Amodei człowiekiem roku „Time” i Skydive…” — SEO przepisane pod własny tytuł Kuby (jak w #40, #43, #44, #45), 144 znaki, trzy tematy z tytułu; slug i okładka pochodne od tytułu, bez poprawek.
