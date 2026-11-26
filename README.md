CineStream — Movie & TV Streaming Web Application

A cinema-grade Movie & TV streaming discovery web application built in a single self-contained file (cinestream.html) powered by the TMDB API (v3 & v4). It combines a dark editorial cinema aesthetic with an interactive hero spotlight carousel, multi-section horizontal media carousels, debounced multi-search, an embedded YouTube trailer & detail modal, genre and time-window filtering, and a persistent localStorage My List watchlist.

✨ Core Features

Interactive Hero Spotlight Carousel: Showcases featured movies and TV series with full-bleed backdrops, directional vignette gradients, match scores, release years, media type badges, star ratings, autoplay with manual Previous / Next and slide indicator controls, and quick actions (Watch Trailer, My List, and More Info).

Dual-Mode TMDB API v3/v4 Engine + Zero-Config Fallback:

Connect a live TMDB API Key (v3) or API Read Access Token (v4 Bearer) through the API Settings modal in the header; credentials are validated against /configuration and saved in localStorage.

Runs immediately out of the box in Demo Mode with a built-in curated catalog of movies, TV series, cast members, streaming providers, and YouTube trailer keys, and falls back gracefully if a live request fails.

Multi-Section Carousels & Filtering: Browse Trending Now (with a Today vs. This Week toggle), Popular Movies, Top Rated TV Series, and Upcoming Theatrical Releases, complete with skeleton loading states, horizontal scroll buttons, genre filter pills (All Genres, Action, Sci-Fi, Drama, Thriller, Comedy, Animation, Documentary), and dedicated Home, Movies, TV Shows, and My List views.

Debounced Real-Time Multi-Search (/search/multi): Searches across movies, TV series, and people with a 300ms debounce, clear (×) button, instant dropdown preview, and a full grid results view.

Rich Detail & YouTube Trailer Modal: Plays official YouTube trailers inside an embedded iframe player (?autoplay=1&rel=0&modestbranding=1) alongside a dynamic SVG circular User Score ring, runtime or season count, synopsis, genres, Where to Stream badges, Top Billed Cast, and More Like This recommendations.

Persistent My List Watchlist: Add or remove titles from cards, the hero banner, or the detail modal with instant counter badges and toast notifications.

📁 Project Structure

cinestream/
├── cinestream.html   # Complete single-file application (HTML, Tailwind CSS, custom CSS, JavaScript)
└── README.md         # Project documentation and setup guide


🚀 Quick Start

Place cinestream.html in a folder on your machine.

Open cinestream.html directly in your browser, or run a lightweight local server:

# Using Python 3
python3 -m http.server 8080

# Or using Node.js
npx serve .


(Optional) Get a free API key or read access token from The Movie Database (TMDB) and enter it via the API Settings button in the top-right header to switch from Demo Mode to TMDB Live.

🛠️ Tech Stack & Attribution

Frontend: HTML5, Tailwind CSS (CDN), custom CSS variables & animations, Vanilla JavaScript (fetch, localStorage, DOM rendering)

Fonts: Inter and Plus Jakarta Sans via Google Fonts

API Attribution: Powered by the TMDB API. This product uses the TMDB API but is not endorsed or certified by TMDB.
