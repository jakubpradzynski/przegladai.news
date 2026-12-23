# Priorytety: ocena i wybór newsów

## Uwagi Kuby

_(miejsce na Twoje uwagi — AI tej sekcji nie zmienia)_

## Sekcje i proporcje

Wydanie ma 30 newsów w trzech sekcjach (sekcja wynika z tagu):

| Sekcja | Tag | Cel | Zakres w #29–#38 |
|---|---|---|---|
| Nowości | `Nowości i ogłoszenia` | 10 | 7–11 |
| Technologia | `Bliżej technologii` | 10 | 10–14 |
| Pozostałe | bez żadnego z dwóch powyższych (może mieć `Polska` / `Za paywallem`) | 10 | 4–10 |

Dodatkowo w całym wydaniu:
- `Polska`: 1–4 newsy. Dobry polski news ma pierwszeństwo przed podobnie ocenionym zagranicznym. W #43 Kuba wziął ich
  7 (z rezerwy m.in. Sauna, Cyberly) i zbudował wokół nich tytuł i wstęp — gdy w tygodniu jest 5+ mocnych polskich newsów
  o AI, limit 4 nie obowiązuje.
- Wideo/podcasty (pole `Czas`): 1–4.
- `Za paywallem`: najwyżej 2.
- Najwyżej 3 newsy z jednej domeny (youtube.com się nie liczy).

## Ocena 1–10

Oceniamy wartość dla czytelnika: osoby z branży IT, managera albo entuzjasty technologii,
który chce w 15 minut wiedzieć, co ważnego wydarzyło się w AI w tym tygodniu.

| Ocena | Co to jest |
|---|---|
| 9–10 | Temat tygodnia: duża premiera (nowy model czołowego laboratorium, nowy produkt Apple/Google/OpenAI), duże przejęcie lub runda, wydarzenie, o którym mówi cała branża. Kandydat do tytułu wydania. |
| 7–8 | Wyraźnie wartościowe: konkretny, dobrze napisany tekst techniczny znanego autora (Addy Osmani, Martin Fowler, Pragmatic Engineer, Dan Luu), istotne ogłoszenie, mocny polski temat, ciekawe dane lub badanie. |
| 5–6 | Poprawne, ale do zastąpienia: mniejsze ogłoszenie, kolejny poradnik o agentach bez nowego wątku, ciekawostka. |
| 3–4 | Słabe: marketing przebrany za artykuł, powtórka tematu, który już był, treść ogólnikowa. |
| 1–2 | Nie brać: reklama, oferta pracy, strona bez treści, news sprzed tygodni. |

Podwyższają ocenę: konkretne liczby, oryginalne dane, case study z firmy, autor-praktyk,
temat, który czytelnik może od razu zastosować, związek z Polską, świeżość (ostatnie 7 dni).
Obniżają: clickbait, brak konkretów, temat opisany już w poprzednich wydaniach,
tekst sponsorowany, paywall bez widocznej treści, wąsko techniczne poradniki o ewaluacji, RAG i inferencji
bez nowego wątku, zwłaszcza od mało znanych autorów (odrzucone w #43 i #45 mimo oceny 7 — dawać 5–6).

## Rekomendacja

W każdej sekcji 10 najwyżej ocenionych dostaje `TOP`, reszta `rezerwa`.
Gdy sekcja ma mniej niż 10 dobrych kandydatów (ocena ≥ 5), brakujące miejsca
przechodzą do sekcji, która ma najwięcej mocnych newsów w rezerwie.

**Duplikaty tematu:** gdy dwa linki opisują to samo wydarzenie, TOP dostaje tylko jeden —
preferowane źródło pierwotne (blog firmy) albo tekst z lepszą analizą. Drugi dostaje
`rezerwa` i adnotację w `Uzasadnienie`: „duplikat: <tytuł>”.

## Kolejność w wydaniu

1. Nowości i ogłoszenia (najpierw z tagiem `Polska`), dalej **malejąco po ocenie (priorytecie)**, przy remisie alfabetycznie po tytule.
2. Bliżej technologii (najpierw z tagiem `Polska`), dalej malejąco po ocenie.
3. Tylko `Polska`.
4. Bez tagu, malejąco po ocenie.

**Od #47** domyślna kolejność w grupie to ocena malejąco, a nie alfabet: w #47 Kuba kliknął „Posortuj po priorytecie”
(nowy przycisk w admince) i ułożył tak wszystkie trzy grupy (GPT-6.2 Astra i Sol, Gemini 4 Hydrogen i Neon, Portfel ChatGPT
na górze „Nowości”; Anthropic IPO, Huang, pozew Kalifornii na górze „Bez tagu”), zamiast ręcznych ↑/↓; ocenę można w admince poprawić.
Alfabet polski (ł po l itd.) zostaje tylko przy remisie ocen. W obrębie każdej grupy Kuba może zmienić kolejność ręcznie w admince (↑/↓);
takie zmiany trafiają do dziennika (`pole: kolejnosc`) — gdy się powtarzają, ta sekcja powinna opisać
zasadę. Powtarza się (#40, #42, #44, #45): **największa premiera pierwsza** w grupie „Nowości” (w #45: Images 2.6 przed Siri AI i Netflixem; w #44: Gemini 4 Carbon, Genie 4,
GPT-6.1 Terra, potem Canva Craft i 1Password zamiast alfabetu; Google obok Google), a także **newsy powiązane tematem lub firmą stoją obok siebie** zamiast alfabetu
(ElevenLabs ×2, Meta ×3, w #42 Character.AI i Getty — upadłości obok siebie, bank z Mythosem tuż przed nimi),
a w grupie „Nowości / Polska” polski news z ogłoszeniem (Politechnika Lubelska) idzie przed polskim wdrożeniem.

## Czego się nauczyliśmy z selekcji

_(uzupełnia `ucz-sie`: jakie typy newsów Kuba wyrzuca mimo wysokiej oceny, a jakie zostawia
mimo niskiej)_

- #39: z rezerwy wzięte praktyczne teksty inżynierskie o pracy z agentami (code review w Mecie — ocena 6,
  „Czy trzeba czytać kod, czy RAG umarł…” — 7) i osobista refleksja Martina Fowlera (7) → teksty
  praktyków o codziennej pracy z AI oceniać wyżej (7–8), nawet bez „świeżego newsa”.
- #39: odrzucone z TOP: porównanie cen modeli (Simon Willison, ocena 8) — dubluje główny news premierowy
  w tym samym wydaniu; preprint „ScientistTwo” bez niezależnej weryfikacji (7); esej Marka Seemanna (7).
  Porównania/omówienia premiery, która już jest w wydaniu, traktować jak duplikat tematu.
- #39: 27 z 30 rekomendacji TOP zostało w wydaniu.
- #40: z rezerwy wzięte ElevenLabs Eleven v4 (ocena 7) i wycena ElevenLabs (6) oraz lekkie ciekawostki: Claude na Nokii (5), Google Suncatcher (5), felieton o autonomicznych bolidach F1 (5) → ciekawostki o niskiej ocenie wchodzą jako „oddech” (1–3 na wydanie), zwłaszcza jeśli mają trafić do tytułu.
- #40: odrzucone z TOP: podsumowanie DevDay (7) — dubluje osobne wpisy o dots i GPT-6.1 Sol; CNN o agentach OpenAI w USA (7) — dubluje wątek z BBC; Marktechpost o kosztach agentów kodujących (7), Glyph (6), Gemini Gems (6). Zbiorcze podsumowania wydarzeń oceniać niżej, gdy premiery z nich mają osobne wpisy.
- #40: kolejność w grupie „Nowości”: Kuba zamiast alfabetu ułożył najpierw największą premierę (OpenAI dots, GPT-6.1 Sol), potem pary tej samej firmy obok siebie (ElevenLabs ×2, Meta ×3), potem reszta (Marketplace, AMD, Nvidia). Pojedyncza zmiana — przy powtórce zmienić regułę kolejności (najważniejszy news pierwszy, newsy jednej firmy razem).
- #40: 25 z 30 rekomendacji TOP zostało w wydaniu, 5 dobrano z rezerwy.
- #41: z rezerwy wzięte ciekawostki i produkty konsumenckie mimo ocen 3–5: Google Playground (5), wpis o darmowym Adobe open source (3), walka człowieka z robotem (5), Nolla Derm (5), TikTok agenci (5) oraz dwa płatne przewodniki AI Engineering Insider (3, sekcja Technologia miała tylko 6 kandydatów). Drugi raz z rzędu (po #40) lekkie newsy wchodzą jako „oddech” i do tytułu wydania → ocenę 5 dawać ciekawostkom i produktom konsumenckim z wyraźnym „efektem wow”, a ocenę 3 tylko pustym wpisom bez treści.
- #41: odrzucone z TOP: reklamy graficzne i pomiar w ChatGPT Ads (7), znakowanie wodne tekstu w UE (7), SynthID Detector (7), Astribot T1 (6), program szkoleniowy Anthropic (6), pamięć Devina (6) — komunikaty korporacyjne i regulacyjne bez „efektu wow”; ChatGPT Ads dubluje analizę Bloomberry, która została. Ogłoszenia o monetyzacji, regulacjach i programach firm oceniać o 1 punkt niżej, gdy temat już jest w wydaniu w innym ujęciu.
- #41: 24 z 30 rekomendacji TOP zostało w wydaniu, 6 dobrano z rezerwy (z 40 kandydatów).
- #42: z rezerwy wzięte: Getty (6), EY i Mam Startup (6), mashupy gier z AI (5), sztuczni influencerzy (5), Politechnika Lubelska (5), dwa teksty znanych autorów — Orosz w Pragmatic Engineer (6) i Ojstersek w Engineering Leadership (6), Turing Post o Gaussian Splatting (5) i AI Engineering Insider o Apple (3). Trzeci raz z rzędu (#40, #41) wchodzą lekkie newsy i ciekawostki z oceną 5–6, a poza TOP zostały: Gemini 4 Argon ×2 (7 — temat z #41 i dublet), YouTube Ask (6), Żabka Jush (6), trzy teksty o agentach od mało znanych autorów lub vendora (stack72, claude.com, decodingai: 6–7), Manager's Path (8, długi esej na Medium) i zwolnieni badacze OpenAI (7). Argon w #41 był już tematem → przy premierze, która była w poprzednim wydaniu, dawać maks. 5 także dla jej wariantu (cloud, robotyka).
- #42: 21 z 30 rekomendacji TOP zostało w wydaniu, 9 dobrano z rezerwy (z 46 kandydatów) — najsłabsza zgodność z AI od #39. Rekomendacje były za bardzo „technologiczne” i za mało „biznes + ciekawostka”: wydanie wzięło upadłość Character.AI, kulisy Muse, Getty, EY, FBI w OpenAI, mashupy gier.
- #43: z rezerwy wzięte: Sauna z Mam Startup (6; zamiast wpisu XYZ o Wordware, który AI uznało za lepszy — Kuba wolał wersję z konkretami promocji dla Polaków), Cyberly (6), dwa teksty Engineering Leadership o AI w pracy managerów (6) i spec-driven development (6), Bjorn Roche o pracy EM-a z AI (5) oraz Seth Godin (5). Polskie newsy i teksty dla managerów inżynierii (EM) wchodzą z rezerwy mimo ocen 5–6 → polskim newsom o AI oraz praktycznym tekstom dla EM-ów dawać o 1 punkt więcej.
- #43: odrzucone z TOP: ChatGPT w Chrome (7), batching vs speculative decoding (7), metryki RAG (6), prospekt IPO Anthropic z WSJ (7, paywall; temat IPO był już w Q3 Decoder), Growth Memo o ruchu bezpośrednim (6), Wordware z XYZ (6, duplikat Sauny z Mam Startup). Wąsko techniczne analizy inferencji/RAG i trzeci wpis o IPO Anthropic zostają poza wydaniem; pary duplikatów (Sauna) wybierać tak, by zostawał wpis z większą liczbą konkretów dla czytelnika, a nie ze „źródła pierwotnego”.
- #43: 24 z 30 rekomendacji TOP zostało w wydaniu, 6 dobrano z rezerwy (z 42 kandydatów).
- #44: z rezerwy wzięty wpis Decodera o emisji akcji Mety (7) zamiast CNBC (7, TOP) — Kuba uzupełnił go o zdania z CNBC (Nvidia, AMD i Broadcom po 5 mld $, Muse i centra danych). Przy duplikacie zostaje wersja z bogatszą strukturą faktów (drugi raz po Saunie w #43), a brakujące konkrety dopisujemy z drugiego źródła zamiast wybierać jedno.
- #44: odrzucone z TOP: Recursive Flint (7, otwarty model do kodowania lokalnego), Harness AI Budgets (5, ogłoszenie vendora), arXiv o pamięci agentów (6, mała próba), CNBC o emisji Mety (7, duplikat) i Nvidia–Meta 3 mld $ (7, blisko tematu emisji). Drobne modele otwarte i ogłoszenia vendorów zostają poza wydaniem, gdy jest 5+ większych premier (Carbon, Genie 4, Terra, Canva Craft).
- #44: 25 z 30 rekomendacji TOP zostało w wydaniu, 1 dobrano z rezerwy (z 36 kandydatów) — najlepsza zgodność od #39; w wydaniu 26 newsów (mniej niż 30, bo kandydatów było tylko 36). Wydanie ma tylko 1 polski news, więc bez „polskiego” tytułu.
- #45: z rezerwy wzięte: Hutchison „Zestaw testów jest nowym code review” (5, tekst sprzed 7 tygodni), wyrok za oszustwo streamingowe z muzyką AI (5) i profil badacza dźwięku z MIT (4) — czwarty raz z rzędu (#40–#45) wchodzą lekkie ciekawostki i „oddech”, nawet z oceną 4; tekst o testach jako nowym code review pasuje do wątku e2e z tytułu wydania.
- #45: odrzucone z TOP: ewaluacja agenta kodującego (7), agent wyszukujący wiele razy vs jedno wyszukiwanie (7), rady dla młodych inżynierów ze Stripe (6) i zapowiedź mObywatela (5, zapowiedź bez konkretów). Trzeci raz (po #43) poza wydaniem zostają wąsko techniczne poradniki z liczbami od mało znanych autorów — oceniać o 1–2 punkty niżej, chyba że wnoszą nowy wątek.
- #45: 26 z 30 rekomendacji TOP zostało w wydaniu, 3 dobrano z rezerwy (z 35 kandydatów); w wydaniu 29 newsów.
- #46: z rezerwy wzięte: Anthropic roadshow z anthropic.com (8, zamiast fxstreet o IPO z oceną 9 — AI wybrało drugie ze względu na wycenę i datę), SQL od LLM-a (6), LangChain o eval-driven development (5), RTV Euro AGD z Gemini (6), Polska–Korea z gov.pl (6; mamstartup duplikat), Dior (5) oraz jeden wpis więcej z Nowości. Przy duplikatach o IPO i komunikatach urzędowych Kuba wziął **źródło pierwotne** (anthropic.com, gov.pl), mimo że w #43–#44 wolał wersję z większą liczbą konkretów (Sauna, Meta) — przy oficjalnym komunikacie (IPO, ministerstwo) źródło pierwotne, przy relacjach prasowych wersja z konkretami.
- #46: odrzucone z TOP: Claude i finanse osobiste (7), Google Agentic Data Cloud (6), harness Product Compass (6, poradnik), UX for AI (6), fxstreet o IPO (9, duplikat), badanie trakkr o statystykach AI (7), agentowa Siri Apple (6, przeciek, temat z #45). Kolejny raz poza wydaniem poradniki o harnessie i ogłoszenia korporacyjne vendorów.
- #46: z 30 rekomendacji TOP 23 zostało w wydaniu, 6–7 dobrano z rezerwy (z 61 kandydatów); w wydaniu 29 newsów. Link dodany przez Kubę po zapisaniu partii (Guardian o rezygnacji Huanga, ocena 9) jako główny wpis o największym newsie tygodnia — duże newsy z ostatniej chwili, których nie było w partii, trzeba umieć dorzucić (opis z pełnego tekstu, duplikaty innych źródeł przestawić).
- #47: z 30 rekomendacji TOP wszystkie 30 zostało w wydaniu (31 kandydatów, nic z rezerwy ani odrzuconego) — pierwsza pełna zgodność od #39; praca Kuby poszła w kolejność (sortowanie po ocenie), a nie w selekcję. Wydanie ma tylko 1 polski news z tagiem (Lato) i 1 z XTB; dwa duże newsy (Anthropic IPO, Huang) są w grupie „Bez tagu”.
- #48: z rezerwy wzięte: raport o zużyciu wody przez AI z Mam Startup (6) i wideo „Przetestowałem 100+ narzędzi AI” (5) — kolejny raz lekkie „oddechowe” wpisy mimo ocen 5–6; odrzucone z TOP: OpenAI o perplexity i wspólnych limitach (8) oraz pozew dwóch stanów wobec firm Muska o Groka (7) — dwa wysoko oceniane wpisy o regulacji/ryzyku zostały poza wydaniem, więc wpisy o debacie o tempie i pozwach oceniać o 1 punkt niżej, gdy w wydaniu jest już większy wątek (Anthropic IPO, Riemann).
- #48: link dorzucony po /zbierz-dane (5 linków od Kuby) dał 4 nowe newsy i selekcja została zrobiona od zera — dopisywanie linków po opisaniu partii działa, byle przeliczyć rekomendacje.
- #48: kolejność: w „Nowości” Claude Ship na pierwszym miejscu (premiera Anthropic), potem Sierra i Z.ai; w „Bliżej technologii” bezpieczeństwo (Java4Shell, malware w agent-framework) i duże praktyki (Uber) przed narzędziami; w „Bez tagu” Riemann, Huang, IPO Anthropic na górze — największe newsy tygodnia pierwsze, nie po ocenie (potwierdza regułę z #40–#45).
- #48: z 30 rekomendacji TOP 28 zostało w wydaniu, 2 dobrano z rezerwy (z 57 kandydatów); w wydaniu 30 newsów.
- #49: odrzucone z TOP tylko 1 z 25: polski agentic checkout IdoSell (6, możliwy materiał promocyjny, bez danych o skuteczności) — przy tym samym temacie zostały Visa/Autopay i pizza od agenta; z rezerwy nic nie dobrano (24 z 25 rekomendacji zostało, 24 newsy w wydaniu). Wzorzec: wdrożenia polskich firm z wizerunkowym tonem bez liczb odpadają, nawet gdy temat (agenci w płatnościach) zostaje w innych źródłach.
- #49: kolejność: w „Nowości” Nvidia przed CellGemma (premiera dla agentów/kodowania przed biologią; Ergo bez zmian na górze) — jedna zmiana, bez nowej reguły.
- #50: duplikat Viktora (xyz.pl, ocena 8, polskie omówienie, TOP vs viktor.com, 7, rezerwa) — Kuba wziął viktor.com z rezerwy, odrzucił xyz.pl i dodał mu tag `Polska`; przy rundzie/premierze AI woli tekst ze źródła pierwotnego (blog firmy), także gdy omówienie ma wyższą ocenę (1×, zgodne z regułą „źródło pierwotne” z sekcji Rekomendacja; wyjątek tylko przy agregatorze bez własnego tekstu). Z rezerwy wziął też Nowy Marketing o świątecznych zakupach z AI w CEE (5, dane o zaufaniu do agentów przy płatnościach) — liczby o zachowaniach konsumentów wygrywają z ostrożną oceną.
- #50: odrzucone z TOP: dwa teksty-poradniki o harnessie/specyfikacji (kurs „From Spec to Production”, LogRocket — oba 5): spis treści kursu i poradnik z jednym przykładem odpadają, gdy w wydaniu jest już kilka tekstów o agentach kodujących. Z 30 rekomendacji TOP 27 zostało, 2 dobrano z rezerwy (z 38 kandydatów); w wydaniu 29 newsów.
- #50: kolejność: w „Nowości” Gemini 4 Live i Nano Banana 3 przed Muse i ElevenAI; w „Nowości/Polska” Viktor przed IDEAS; w „Tylko Polska” szyfrowanie (NSA, plan migracji) przed budżetem komisji AI — wątki o największym wpływie na branżę pierwsze, nie po ocenie (potwierdza regułę „największy news pierwszy”).
- #51: odrzucone z TOP: VentureBeat o Gemini Agent w Workspace (8) i Apple Siri 27.3 (7) — wątek agenta Google jest w wydaniu jako wpis z blog.google (źródło pierwotne), a Siri była tematem w poprzednich wydaniach; Engineering Leadership o „inżynierze-mnożniku” (6, paywall, podobny temat był w #50) oraz osobisty esej o spokoju w erze AI (5, mało znany autor). Z rezerwy wzięte: ElevenLabs Architect (6) i LangChain o ewaluacjach Deep Agents (5) — kolejny raz funkcje agentowe i praktyczne teksty o budowie agentów wchodzą mimo ocen 5–6. Przy duplikatach (Gemini Agent, Amodei/„Time”) wygrywa źródło pierwotne albo pełniejszy opis.
- #51: kolejność: w „Nowości” GPT-6.3 Astra (tytuł), potem Black Forest Labs i Gemini Agent, Skydive tuż po nim (premiery czołowych firm i duże ruchy przed Muse, Perplexity, widgetami Claude i ElevenLabs na końcu); w „Bliżej technologii” Uber i rozmowa z Pattonem na górze, lista darmowych API na końcu; w „Bez tagu” Amodei z „Time” i raport Vercela, Instinct i Economic Index przed G20 — największe tematy tygodnia pierwsze, nie po ocenie (potwierdza regułę „największy news pierwszy”). Z 30 rekomendacji TOP 25 zostało w wydaniu, 2 dobrano z rezerwy (z 36 kandydatów); w wydaniu 27 newsów.
- #52: z rezerwy wzięte: asystent Allegro (7), ElevenLabs i Kotoba (7), Perplexity for Engineering (7, trafiło do tytułu) i Eleven Lipsync (6); odrzucone z TOP: runda Goodfire (7), Pentagon za paywallem (6), prognozy CIO o agentach (5), robot malujący (5) — polskie newsy i narzędzia dla programistów przed rundami bez produktu, paywallem i prognozami. Z 30 rekomendacji TOP 26 zostało, 4 dobrano z rezerwy (z 44 kandydatów); w wydaniu 30 newsów.
- #52: kolejność: Claude Opus 5.6, GPT-Ada, Helium na górze „Nowości” (największe premiery pierwsze); w „Tylko Polska” atak na cyber_Folks na początku; w „Bez tagu” „Czy koszty bezpieczeństwa uratują SaaS?” (temat z tytułu) pierwsze.
