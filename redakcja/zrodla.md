# Źródła: wiedza techniczna

Uzupełniane automatycznie przy pracy. Każdy wpis z datą.

## Uwagi Kuby

_(miejsce na Twoje uwagi — AI tej sekcji nie zmienia)_

## Strony, które trzeba otwierać w przeglądarce

Zwykłe pobranie (WebFetch) nie zwraca treści — od razu Chrome:
- x.com, twitter.com, linkedin.com — zawsze
- youtube.com — opis i długość przez skill `youtube-watcher` (napisy), tytuł/czas w razie potrzeby przez Chrome
- wsj.com, bloomberg.com — blokada bota (DataDome/403) na poziomie WebFetch i curl, nie tylko paywall;
  w Chrome darmowy fragment (WSJ) albo cała treść (Bloomberg) zwykle się czyta (2026-09-24)
- openai.com, cnbc.com, axios.com, fastcompany.com, netflixtechblog.com — HTTP 403 dla WebFetch/curl, w Chrome treść czyta się w całości (2026-10-29)
- apnews.com — blokada Cloudflare dla WebFetch, w Chrome treść czyta się w całości (2026-11-12)
- uxdesign.cc (Medium), federalnewsnetwork.com — HTTP 403 dla WebFetch, w Chrome treść czyta się w całości (2026-11-26)
- axios.com — w Chrome często tylko wstęp (reszta za ścianą), opis ostrożnie i z dopiskiem „[Za paywallem]” (2026-11-26)
- epochal.com, z.ai — strony renderowane w JS, WebFetch zwraca pusty tekst lub sam tytuł; w Chrome czytają się w całości (2026-11-26)
- nytimes.com (linki z `unlocked_article_code`) — w Chrome widać początek tekstu; reszta po weryfikacji dostępu (2026-11-12)
- theguardian.com, reuters.com — WebFetch nie pobiera, w Chrome treść czyta się w całości (2026-11-05)
- news.sky.com — blokada Akamai (HTTP 403) dla WebFetch/curl, w Chrome treść czyta się w całości (2026-09-24)
- livelabs.oracle.com — skrypt i WebFetch dostają timeout albo stronę błędu, w Chrome treść czyta się w całości (2026-12-16)
- pi.website — HTTP 429 / „Vercel Security Checkpoint” dla WebFetch i curl, w Chrome treść czyta się w całości (2026-12-23)

## Paywalle

Zwykle za paywallem (tag `Za paywallem`, gdy kluczowa część jest płatna):
- newsletter.pragmaticengineer.com — deep dives płatne, „The Pulse” częściowo
- newsletter.eng-leadership.com — część wydań płatna
- wsj.com, forbes.com, bloomberg.com, theinformation.com, ft.com
- reuters.com — czasem
- washingtonpost.com — HTTP 403 dla WebFetch; w Chrome tylko tytuł i pierwszy akapit (2026-12-23)

## Trackery w linkach z newsletterów

Rozwijane przez `narzedzia/lib/urlclean.py` (`resolve_redirect`). Substack w mailach
używa bramek z `meta refresh`, beehiiv i TLDR — zwykłych przekierowań HTTP.

## Newslettery (skrzynka przegladai.news)

Porządki w subskrypcjach: skill `porzadki-newsletterow` (narzędzie http://localhost:8010).
Decyzje „wypisz” / „zostaw” dla list mailingowych: `redakcja/newslettery.json`.
