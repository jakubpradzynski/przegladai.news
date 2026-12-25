# Tytuły

## Uwagi Kuby

_(miejsce na Twoje uwagi — AI tej sekcji nie zmienia)_

## Tytuły newsów

- Zawsze po polsku. Nazwy własne (firm, modeli, produktów, narzędzi) zostają w oryginale:
  „GPT-6 Astra”, „Claude Code”, „Gemini 3.8 Flash”, „Forward Deployed Engineer”.
- Zapis zdaniowy: wielka litera tylko na początku i w nazwach własnych. Nigdy Title Case.
- Długość: zwykle 45–90 znaków (mediana w wydaniach #29–#38: 66). Powyżej ~100 skracać.
- Bez kropki na końcu. Pytajnik dozwolony, gdy oryginał jest pytaniem.
- Tytuł mówi, co się stało albo o czym jest tekst. Bez pustego clickbaitu i bez przymiotników
  typu „rewolucyjny”, „przełomowy”, „niesamowity”.
- Liczby i kwoty konkretnie i po polsku: „400 mln dolarów”, „3 mld euro”, „12,9 miliarda dolarów”,
  „10-krotnie”, „o 90%”.
- Cudzysłowy polskie „…” (albo proste "…", gdy tak było w źródle). Dopowiedzenia po półpauzie „–”.

- Gdy autor jest ważny tylko jako przedstawiciel firmy, w tytule stoi firma, a nie nazwisko:
  „Czym jest Forward Deployed Engineering w OpenAI”, nie „Colin Jarvis z OpenAI: …”. Nazwisko (np. założyciel
  zespołu) trafia do opisu, jeśli podnosi wagę materiału.

### Wzorce według typu materiału

| Typ | Wzorzec | Przykłady z wydań |
|---|---|---|
| Premiera, ogłoszenie firmy | `<Firma> <czasownik w czasie teraźniejszym> <co> [– dopowiedzenie]` | „Anthropic prezentuje Claude Fable 5.1 i Claude Mythos 5.1”, „Slack wprowadza Surfaces – żywe interfejsy budowane w rozmowie”, „Waymo uruchamia autonomiczne przejazdy w Las Vegas” |
| Finansowanie, przejęcie | `<Firma> pozyskuje/przejmuje <kogo/ile> [przy wycenie …]` | „Mistral pozyskuje 3 mld euro na budowę suwerennej AI w Europie”, „Stripe przejmuje OpenRouter, bramkę do modeli AI, za ponad 7 miliardów dolarów” |
| Tekst techniczny, poradnik | `Jak …` albo pytanie z oryginału | „Jak Spotify zredukował zużycie tokenów Claude Code o 90%”, „Czy prawo Conwaya umarło w erze agentów AI?”, „Dlaczego prawdopodobnie nie chcesz fine-tune'ować własnego modelu LLM” |
| Tekst z wyraźnym autorem, opinia | `<Autor>: <teza>` albo `<Autor> <czasownik> …` — **tylko gdy autor jest szefem czołowej firmy AI/Big Tech albo naprawdę powszechnie znanym nazwiskiem branży**. Inni (ekonomiści, założyciele startupów, komentatorzy, nawet noblista) → sama teza, a nazwisko w opisie; w #41 Kuba zdjął „Acemoglu:” i „Hunter Rice:” z tytułów. | „Dario Amodei: musimy kontrolować tempo rozwoju AI”, „Dan Luu sprawdza, czy agenci AI potrafią dobrze testować kod”; ale „Jak naprawdę zmierzyć wpływ AI na szybkość dostarczania kodu” (nie „James Shore: …”) |
| Wywiad, podcast, wideo | `<temat> – rozmowa z <kim>` albo `<Kto> w <podcast>: <wątki>` | „Jak powstawał Codex – rozmowa z Tibo Sottiaux z OpenAI”, „Jensen Huang w All-In Podcast: superinteligencja, doomerski hoax i telefon od Trumpa” |
| Badanie, raport, dane | **Sam wniosek, bez prefiksu „Badanie:” / „Raport X:”** (Kuba zdjął go 2× w #41: Bloomberry, Bain). Prefiks tylko gdy bez niego tytuł byłby niezrozumiały. | „Kto kupuje reklamy w ChatGPT – analiza 15 tysięcy reklamodawców”, „Branża AI musi zarabiać 6 bilionów dolarów rocznie do 2031 roku”; (stare wydania z prefiksem: „Badanie: Google AI Mode poleca droższe produkty…”) |
| Ciekawostka, wydarzenie | Zwykłe zdanie z faktem | „Chiński robot humanoidalny kopie swojego twórcę podczas testów” |

Gdy oryginał jest po polsku, tytuł zostaje oryginalny (najwyżej lekko skrócony).

## Tytuł wydania

Format: `Wydanie #<nr>: <temat A>, <temat B> i <temat C>`

- Trzy (czasem dwa) najmocniejsze tematy tygodnia, oddzielone przecinkiem, ostatni po „i”.
- Każdy temat to krótka fraza nominalna, 2–5 słów, z konkretem: firma, produkt, liczba, osoba.
  „Nowa Siri od Apple”, „GPT-6 Astra”, „Stripe kupuje OpenRouter”, „roboty na targach IFA”,
  „koniec ery Tima Cooka”.
- Mieszanka: jeden duży news produktowy + jeden temat biznesowo-społeczny + ciekawostka
  albo temat polski, jeśli jest mocny (Forum Cyfryzacji, ScamWatch, dymisja w rządzie).
- Lekko marketingowo, ale bez clickbaitu. Gra słów dozwolona, jeśli jest naturalna
  („(nie)bezpieczeństwo Grok CLI”).
- Całość do ~100 znaków. Pierwsze słowo po dwukropku wielką literą.
- Te trzy tematy muszą być w wydaniu i powinny się pojawić we wstępie.

Przykłady: „Wydanie #38: Nowa Siri od Apple, debata o spowolnieniu AI i Waymo w Las Vegas”,
„Wydanie #36: ScamWatch, OpenAI zrywa z Cursorem i koniec ery Tima Cooka”,
„Wydanie #34: Stripe kupuje OpenRouter, AI-szef zwalnia pracownika i DeepSeek bije rekord na GitHubie”.

Przy generowaniu zawsze 2–3 propozycje różniące się doborem tematów, nie tylko szykiem.

**Kuba w #40–#45 sam złożył tytuł** (najnowszy: #45 — patrz przykłady), wcześniej w #40, #41 i #42 (w #40 z 1. propozycji i rezerwy, w #41 bez żadnej z trzech) z tematów, wśród których
jest lekka ciekawostka albo produkt „z efektem wow” (Claude na Nokii; komputer pod AI, Google Playground, darmowy Adobe),
niekoniecznie najwyżej oceniany; w #41 największa premiera tygodnia (GPT-6 z Intelligent UI, Haiku 5.5) została poza tytułem.
Dlatego jedna z trzech propozycji ma być „ciekawostkowa” (dziwny albo konsumencki news z wybranych), a przy
niepotwierdzonej obietnicy w tytule pytajnik jest dozwolony („…i darmowy Adobe?”). W #42 Kuba złożył tytuł
z tematów z różnych propozycji, ale bez ciekawostki: upadłość Character.AI (biznes, 1. propozycja), Muse Wonder
(premiera Mety, 2. propozycja) i nowy system kontroli wersji Anthropic (techniczny wątek tygodnia, 2. propozycja).
Propozycje mają więc dzielić się na rozłączne tematy, z których łatwo złożyć własny tytuł — nie powielać tych samych trzech
w różnym szyku — a tematy: biznes/upadłość, premiera dużej firmy i wątek techniczny dostają pierwszeństwo przed ciekawostką.

## Przykłady poprawek (AI → Kuba)

_(uzupełnia `ucz-sie` na podstawie dziennika)_

- #41 Tytuł (Hunter Rice, Acemoglu): „Hunter Rice: kto wygra wyścig…” → „Kto wygra wyścig…”; „Acemoglu: AI zastąpi…” → „AI zastąpi…” — nazwisko tylko dla szefów czołowych firm.
- #41 Tytuł (Tom's Hardware, EmbeddingGemma 2): „po klatkowej walce” → „po walce”; „multimodalne osadzenia na urządzeniu” → „multimodalny model na urządzeniu” — prostszy wyraz zamiast żargonu/ozdobnika.
- #41 tytuł wydania: żadna z 3 propozycji → własny „Komputer osobisty pod AI, Google Playground i darmowy Adobe?” (Ghost 7, Playground 5, wpis o Adobe 3) zamiast „GPT-6 z Intelligent UI, Claude Haiku 5.5 i Pentagon bez Anthropic” — ciekawostki i produkty przed największą premierą; pytajnik przy niezweryfikowanej obietnicy.
- #42 Tytuł (Getty Images): „…idzie w restrukturyzację z rozdziału 11 i znika z giełdy” → „…idzie w restrukturyzację i znika z giełdy” — amerykańska procedura prawna nie idzie do tytułu (1×).
- #42 tytuł wydania: żadna z 3 propozycji → własny „Upadłość Character.AI, Muse Wonder i nowy system kontroli wersji Anthropic” — biznes + premiera Mety + wątek techniczny, bez ciekawostki; tematy z propozycji 1 i 2. Propozycja „ciekawostkowa” (Claude i policja, dyktafon w OpenAI, mashupy gier) nie została użyta.
- #43 tytuł wydania: żadna z 3 propozycji → własny „Sauna od Wordware, sukces polskiego modelu Basal Omni i PLLuM w sądzie” (po rozmowie z Claude) — czwarty raz z rzędu (#40–#43) Kuba sam składa tytuł. Tym razem cały numer pod hasłem „Polska”: trzy polskie newsy zamiast największych premier (Apple HomeView, Muse Spark Open, fundusz Anthropic poza tytułem). Gdy wybrane są 4+ mocne polskie newsy, jedna z propozycji ma być „polskim” wydaniem; nazwa modelu pełna („Basal Omni”, nie „Basal”).
- #44 Tytuł (Netflix, Pocock): „…awarie zadań danych w skali 100 tysięcy dziennie” → „…awarie zadań w skali…”; „Uczciwa recenzja Skills Matta Pococka – dyscyplina inżynierska, ale nie zamiennik osądu” → „Uczciwa recenzja Skills Matta Pococka” — krótszy tytuł bez doprecyzowania i dopowiedzenia po półpauzie.
- #44 tytuł wydania: żadna z 3 propozycji → własny „Prospekt IPO Anthropic, odejścia w Microsoft i 95 mld dolarów Mety na AI” — piąty raz z rzędu (#40–#44) Kuba sam składa tytuł; tym razem trzy tematy biznesowe: IPO Anthropic (1. propozycja), Meta (1.) i odejścia w Microsoft (2. propozycja, zamiast GPT-6.1 Terra, który został tylko we wstępie). Tytuł pod „pieniądze i rynek pracy”, premiery (Terra, Carbon, Genie 4) poza tytułem.
- #45 tytuł wydania: żadna z 3 propozycji → własny „TesterArmy to teraz e2e, HackerTube i jak powstał Lovable” (po rozmowie z Claude; pytajnik na końcu zdjął w admince) — szósty raz z rzędu (#40–#45) Kuba sam składa tytuł; tym razem trzy wątki „dla budujących z agentami”: startup z rundą seed (e2e, tag Polska), osobisty projekt Karpathy’ego i lekcja inżynierska (Lovable), zamiast największych newsów biznesowych (runda OpenAI, wyszukiwarka ChatGPT, Reddit) i premier (Images 2.6, Siri AI). Jedna z trzech propozycji ma być „inżynierska” (narzędzie, projekt, lekcja z budowy), z nazwą startupu po zmianie nazwy (e2e, nie tylko TesterArmy).
- #51 Tytuł (Skydive, OpenAI): „OpenAI prezentuje Skydive – sterowanie Makiem głosem i tekstem” → „…sterowanie macOS głosem i tekstem” — nazwa systemu operacyjnego zostaje w oryginale (macOS), bez polskiego „Mak” (1×).
- #51 tytuł wydania: żadna z 3 propozycji → własny „GPT-6.3 Astra, Dario Amodei człowiekiem roku i Skydive na macOS” (po rozmowie z Claude) — siódmy raz z rzędu (#40–#51 z przerwami) Kuba sam składa tytuł; tematy z różnych propozycji: dwie premiery OpenAI (1. propozycja) i Amodei z „Time” (2.), bez ciekawostki. Największa premiera tygodnia (Astra) jest tym razem w tytule, a z propozycji nie wziął żadnego wątku biznesowego (Perplexity, Instinct).
- #52 tytuł wydania: żadna z 3 propozycji → własny „GPT-Ada, Perplexity for Engineering i czy koszty bezpieczeństwa uratują SaaS?” — premiera, narzędzie dla programistów i pytanie biznesowe z tekstu z grupy „Bez tagu”; jedna propozycja powinna łączyć premierę, narzędzie i tezę/pytanie.
