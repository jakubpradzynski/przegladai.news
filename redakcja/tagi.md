# Tagi i czas

## Uwagi Kuby

_(miejsce na Twoje uwagi — AI tej sekcji nie zmienia)_

## Dozwolone tagi

Tylko te cztery. Kilka tagów rozdzielamy `, ` i sortujemy alfabetycznie
(`Bliżej technologii, Polska`, `Nowości i ogłoszenia, Polska`, `Bliżej technologii, Za paywallem`).

**`Nowości i ogłoszenia` i `Bliżej technologii` nigdy razem.** Każdy news ma najwyżej jeden z nich.

### Nowości i ogłoszenia
Oficjalne premiery i ogłoszenia: nowy model, produkt, funkcja, aktualizacja narzędzia,
runda finansowania, przejęcie ogłoszone przez strony, uruchomienie usługi w nowym miejscu.
Najczęściej źródłem jest blog lub newsroom firmy (openai.com, blog.google, anthropic.com,
apple.com/newsroom) albo relacja z samego ogłoszenia (TechCrunch, The Verge). **Premiera modelu, API lub produktu
to „Nowości” także wtedy, gdy omawia ją agregator lub polski serwis i tekst jest techniczny** (Kuba w #42:
Decisions API z aioai.pl „Bliżej technologii” → „Nowości”; w #41 EmbeddingGemma 2 — 2×). Otwarcie centrum
badawczego dla przemysłu (Politechnika Lubelska) też dostaje „Nowości i ogłoszenia”.

Przykłady: „Anthropic prezentuje Claude Fable 5.1…”, „Waymo uruchamia autonomiczne przejazdy w Las Vegas”,
„Mistral pozyskuje 3 mld euro…”, „Cursor uruchamia Origin – własny hosting kodu”.

### Bliżej technologii
Materiał dla ludzi z branży IT (developerzy, inżynierowie ML, EM-owie, PM-owie): jak coś
zbudować, jak coś działa, praktyki inżynierskie, organizacja zespołów w erze AI,
case study wdrożeń, analizy techniczne, rozmowy z inżynierami, papery.
Także ogłoszenia narzędzi czysto developerskich, gdy materiał jest techniczny
(„Google udostępnia ADK dla Kotlina 1.0”, „Google Antigravity wprowadza Custom Agents”).

Typowe źródła: addyo.substack.com, martinfowler.com, newsletter.pragmaticengineer.com,
newsletter.eng-leadership.com, decodingai.com, blog.bytebytego.com, engineering blogi firm,
developers.googleblog.com, danluu.com, arxiv.org.

### Polska
Dotyczy Polski: polska instytucja, firma, projekt, rynek, prawo, wydarzenie w Polsce,
albo Polak w roli głównej (np. tekst Jakuba Pachockiego z OpenAI w #37). Łączy się z każdym innym tagiem.
**Sam język polski materiału nie wystarcza:** w #42 Kuba zdjął „Polska” z polskiego omówienia API OpenAI (aioai.pl)
i z polskiego streszczenia globalnego badania EY (Mam Startup) — tag zostaje, gdy temat dotyczy polskiej firmy,
instytucji, rynku lub prawa (Trasti, Żabka Jush, Politechnika Lubelska).

### Za paywallem
**Oznaczenie idzie do pola `Tagi` jako `Za paywallem` (po innych tagach: `Bliżej technologii, Za paywallem`), nie jako dopisek w opisie.**
W #49 Kuba 2× usunął „ [Za paywallem]” z końca opisu (Pragmatic Engineer o Rampie, Engineering Leadership o Stripe/OpenAI/Spotify)
i dodał tag `Za paywallem` — to odwraca regułę z #39 i #45 (dopisek zamiast tagu); wygrywa nowsza. Opis nie zawiera już znacznika paywalla.
**Wyjątek:** gdy link jest odblokowany (np. NYT z `unlocked_article_code`) albo pełny tekst da się przeczytać w Chrome (Reuters), tagu nie dajemy
(w #46 i #47 Kuba usuwał oznaczenie z takich opisów). **Tag tylko wtedy, gdy kluczowa część tekstu jest naprawdę zamknięta** (WSJ z urwanym tekstem, Bloomberg, Pragmatic Engineer, płatne wydania Engineering Leadership).
Treść w całości lub w kluczowej części tylko dla płacących. Typowo: płatne wydania
The Pragmatic Engineer i Engineering Leadership, WSJ, Forbes, Reuters (część),
Bloomberg, The Information. Uwaga na pisownię: `Za paywallem` (w #35 była literówka „Za paywałem”).

### Bez tagu
Wszystko, co nie jest ani oficjalnym ogłoszeniem, ani materiałem technicznym: biznes i rynek
(wyceny, przychody, analizy rynku), społeczeństwo i polityka, prawo i sądy, badania opinii,
eseje i opinie liderów, popkultura, ciekawostki, wywiady o ogólnym charakterze.
Przykłady: „Nvidia przejmuje Hugging Face za 12,9 miliarda dolarów – to coś więcej niż zakup chipów”
(analiza, nie ogłoszenie), „Dario Amodei: musimy kontrolować tempo rozwoju AI”,
„Trump odrzuca apele szefów Big Tech…”.

## Czas

Tylko wideo i audio (YouTube, Vimeo, podcasty). Dla tekstów, GitHuba, postów na X — puste.

Format: zaokrąglone w dół do minuty, bez sekund:
`1 min`, `8 min`, `59 min`, `1h`, `1h 1 min`, `1h 30 min`, `2h 15 min`.
Zawsze spacja przed `min` (w #34 było „1h 30min” — to błąd).

## Przykłady poprawek (AI → Kuba)

_(uzupełnia `ucz-sie` na podstawie dziennika)_

- #46 Tagi (Anthropic roadshow przed IPO): „Nowości i ogłoszenia” → bez tagu — wieści o IPO to biznes/rynek, nie premiera produktu (jak pozostałe wpisy o IPO w grupie „Bez tagu”; 1×).
- #46 Tagi (RTV Euro AGD, Mam Startup): „Polska” → „Nowości i ogłoszenia, Polska” — wdrożenie nowego agenta w sieci sklepów to ogłoszenie, jak otwarcie centrum w #42 (2×; polskie wdrożenie produktu = „Nowości i ogłoszenia, Polska”).

- #41 Tagi (EmbeddingGemma 2, Google): „Bliżej technologii” → „Nowości i ogłoszenia” — premiera modelu z bloga Google to ogłoszenie, nawet gdy jest developerska i techniczna (1×; przy powtórce: oficjalne premiery modeli z blogów firm zawsze „Nowości”).
- #41 Tagi (Nolla Derm): „Nowości i ogłoszenia” → bez tagu — materiał z marketingowej strony firmy (AI w medycynie) to ciekawostka, nie oficjalna premiera (1×).
- #42 Tagi (Decisions API, aioai.pl): „Bliżej technologii, Polska” → „Nowości i ogłoszenia” — premiera API OpenAI to ogłoszenie, a polskie omówienie zagranicznego tematu nie jest „Polską” (2× jak EmbeddingGemma 2 w #41).
- #42 Tagi (EY CEO Outlook, Mam Startup): „Polska” → bez tagu — globalne badanie 1200 prezesów, polski tylko komentarz i język serwisu.
- #42 Tagi (Politechnika Lubelska, XYZ): „Polska” → „Nowości i ogłoszenia, Polska” — otwarcie centrum dla przemysłu to ogłoszenie.
- #43 Tagi (Cyberly, XYZ): „Nowości i ogłoszenia, Polska” → „Polska” — przejęcie polskiego startupu przez zagraniczną firmę (bez premiery produktu) to biznes/Polska, nie ogłoszenie produktu.
- #47 Tagi (Twój AI Second Brain, wideo YouTube): „Bliżej technologii” → bez tagu — poradnik dla początkujących, nie-programistów (organizacja plików i kontekstu), nie materiał inżynierski; podobnie jak „AI Second Brain/poradnik dla początkujących” — bez tagu (1×).
- #43 Tagi (Vals AI, sześciu agentów o zwrot za bilet): „Bliżej technologii” → bez tagu — eksperyment z agentami opowiedziany jak ciekawostka, a nie materiał inżynierski (1×).
- #45 Tagi (43 darmowe skille do budowania produktu z agentami, Product Compass): „Nowości i ogłoszenia” → „Bliżej technologii” — zestaw narzędzi dla agentów od autora newslettera to materiał dla ludzi z branży, a nie oficjalna premiera firmy (1×).
- #48 Tagi (Chrome DevTools dla agentów, Google): „Nowości i ogłoszenia” → „Bliżej technologii” — narzędzie czysto developerskie (CLI, audyt Lighthouse, wtyczka do Claude Code) to materiał dla ludzi z branży, nawet gdy ogłasza je Google; reguła „ogłoszenia narzędzi developerskich z technicznym materiałem = Bliżej technologii” (jak ADK dla Kotlina, Antigravity Custom Agents), 1×.
- #50 Tagi (Agent Muse od Mety w Polsce, xyz.pl): „Nowości i ogłoszenia, Polska” → „Nowości i ogłoszenia” — globalny produkt Meta uruchomiony także w Polsce to nie temat polski; „Polska” tylko gdy polska firma, instytucja, prawo albo polski wątek w roli głównej (2×: #42 polskie omówienie API OpenAI i #50). Przy tym samym newsie Kuba **dodał** „Polska” Viktorowi („Nowości i ogłoszenia, Polska” z viktor.com) — startup założony w Polsce.
- #50 Tagi (Instagram ogranicza zasięg nieoznaczonych treści AI, TechCrunch): „Nowości i ogłoszenia” → bez tagu — zmiana regulaminu platformy to polityka/zasady, nie premiera produktu (1×).
