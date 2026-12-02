# Ummah

Ummah is a responsive Islamic information platform built with Next.js and React. It brings Quran reading, Hadith collections, categorized Duas, prayer times, Islamic names, the 99 Names of Allah, Islamic months, and Islamic events into one modern web application.

The app uses the Ummah API for its content and provides configurable translations, reciters, Tafsir, Arabic and translation font sizes, transliteration, and light/dark appearance.

## Table of Contents

- [Features](#features)
- [Screens and Routes](#screens-and-routes)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [User Preferences](#user-preferences)
- [External API](#external-api)
- [Responsive and Accessible UX](#responsive-and-accessible-ux)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

## Features

### Al Quran

- Browse all Surahs with sorting options.
- Open individual Surah pages with Arabic text and a selected translation.
- Read verses alongside transliteration when enabled.
- Play verse audio or the complete Surah using a selected reciter.
- Search verses and limit results to a selected translation.
- Open a focused Tafsir modal for a verse.
- Adjust Arabic and translation font sizes.

### Hadith

- Browse available Hadith collections.
- Open collections with paginated Hadith entries.
- Search Hadith by keyword across a selected collection.
- Display Arabic text, English text, and Hadith numbers.
- Configure the number of Hadith entries displayed per page.

### Duas

- Browse categorized Dua collections.
- View each Dua's Arabic text, translation, source, title, and repetition count.
- Navigate directly to a selected Dua category.

### Prayer Times

- Use browser geolocation to calculate prayer times for the user's location.
- View daily prayer times for a selected date.
- Browse monthly prayer calendars.
- View a Ramadan schedule for a selected Gregorian and Hijri year.
- Select a calculation method and Madhab.
- Use the recommended high-latitude rule for the API calculation.

### 99 Names of Allah

- Browse Asmaul Husna with Arabic text, transliteration, English name, and meaning.
- Read all 99 Names in a responsive card grid.

### Islamic Names

- Browse Islamic names in a paginated collection.
- Change the number of names displayed per page.
- View Arabic spelling, meaning, gender, origin, root, and additional notes.

### Islamic Calendar

- Browse all Hijri months and their significance.
- View the current Hijri date and upcoming Islamic events.
- Display event names, Hijri dates, descriptions, and the current timezone.

### Appearance and Settings

- Light, dark, and system theme modes.
- Responsive desktop, tablet, and mobile navigation.
- Global settings drawer for Quran preferences.
- Persistent preferences stored in browser cookies.
- Loading and error states for API-backed content.

## Screens and Routes

| Route | Description |
| --- | --- |
| `/` | Application dashboard and feature links |
| `/quran` | Surah list, single-verse lookup, and verse search |
| `/quran/surah/[id]` | Full Surah text, translations, audio, transliteration, and Tafsir |
| `/hadith` | Hadith collection browser and search |
| `/hadith/collection/[key]` | Paginated Hadith collection |
| `/duas` | Dua category overview |
| `/duas/category/[id]` | Duas within a selected category |
| `/prayer-time` | Daily, monthly, and Ramadan prayer schedules |
| `/asmaul-husna` | The 99 Names of Allah |
| `/islamic-names` | Paginated Islamic baby names |
| `/islamic-months` | Islamic month names and significance |
| `/islamic-events` | Current Hijri date and upcoming Islamic events |

## Tech Stack

- **Framework:** Next.js 16 App Router
- **UI library:** React 19
- **Language:** TypeScript
- **Styling:** Tailwind CSS 4
- **UI components:** shadcn-style components with Base UI primitives
- **Data fetching:** TanStack React Query
- **HTTP client:** Axios
- **State and content:** React hooks and route parameters
- **Theming:** `next-themes`
- **Animations:** Framer Motion
- **Icons:** Lucide React and React Icons
- **Cookies:** `cookies-next`
- **Typography:** Geist, Geist Mono, and Noto Naskh Arabic

## Project Structure

```text
app/
  layout.tsx                 # Root layout, navbar, providers, global fonts
  page.tsx                   # Home dashboard
  quran/                     # Quran browser and Surah routes
  hadith/                    # Hadith collections and collection detail routes
  duas/                      # Dua categories and category detail routes
  prayer-time/               # Daily, monthly, and Ramadan schedules
  asmaul-husna/              # 99 Names of Allah
  islamic-names/             # Paginated Islamic names
  islamic-months/            # Hijri month reference
  islamic-events/            # Hijri date and Islamic events

components/
  Navbar.tsx                 # Responsive desktop, tablet, and mobile navigation
  Provider.tsx               # React Query and theme providers
  Settings.tsx               # Quran preference drawer
  AudioPlayer.tsx            # Audio playback UI
  Pagination.tsx             # Shared pagination controls
  prayerTime/                # Prayer schedule tabs
  quran/                     # Quran Surah, verse, and search tabs
  hadith/                   # Hadith collection and search components
  ui/                        # Reusable buttons, cards, dialogs, tabs, and inputs

hooks/
  useAxios.tsx               # Shared Ummah API Axios instance

types/
  # TypeScript models for API responses

utils/
  arabicFont.ts              # Noto Naskh Arabic font configuration
  format12h.ts               # Prayer time formatting
  hijriYear.ts               # Hijri year utility
  localStorage.ts            # Cookie-backed preference helpers
  sortSurahs.ts              # Surah sorting utility

public/
  assets/                    # Local images and application logo
```

## Getting Started

### Prerequisites

- Node.js 20 or later is recommended.
- npm, pnpm, yarn, or Bun.
- An Ummah API key.
- Browser geolocation permission for location-based prayer times.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/ashiqurrahman696/ummah-app.git
   cd ummah-app
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create `.env.local` manually and add the variable described in [Environment Variables](#environment-variables).

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000).

The development server uses Turbopack and reloads the page when source files change.

## Environment Variables

Create `.env.local` in the project root:

```dotenv
UMMAH_API_KEY=your_ummah_api_key
```

The API key is read by `hooks/useAxios.tsx` and sent as the `X-API-Key` header to `https://ummahapi.com`.

Environment files, including `.env.local`, are excluded from Git by `.gitignore`. Never commit API keys or credentials. If a key has already been exposed, revoke it and generate a replacement.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create an optimized production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

For a production smoke test:

```bash
npm run build
npm run start
```

Then open [http://localhost:3000](http://localhost:3000).

## User Preferences

The settings drawer persists preferences using cookies:

| Preference | Cookie | Default |
| --- | --- | --- |
| Reciter | `reciterId` | `1` |
| Tafsir | `tafsirKey` | `ibn_kathir` |
| Quran translation | `translation` | `sahih_international` |
| Arabic font size | `arFontSize` | `24` |
| Translation font size | `trFontSize` | `20` |
| Transliteration | `showTransliteration` | `no` |

Clearing browser cookies resets these values to their defaults.

## External API

The application communicates with `https://ummahapi.com`. Major endpoint groups include:

- `/api/quran`, `/api/quran/surahs`, `/api/quran/surah/*`
- `/api/quran/search`
- `/api/quran/reciters`
- `/api/tafsir`
- `/api/hadith/*`
- `/api/duas/*`
- `/api/prayer-times/*`
- `/api/ramadan/*`
- `/api/asma-ul-husna`
- `/api/names`
- `/api/islamic-months`
- `/api/islamic-events`

Requests are managed with a shared Axios instance in [hooks/useAxios.tsx](hooks/useAxios.tsx). TanStack React Query caches responses and supplies loading and error states throughout the interface.

The Qur'an and Hadith views consume server-backed Arabic and English content. Availability and completeness of translations, Tafsir books, collections, reciters, and prayer calculation methods depend on the Ummah API.

## Responsive and Accessible UX

- Desktop navigation displays all primary links.
- Tablet navigation keeps common links visible and moves secondary links into an overflow menu.
- Mobile navigation uses an animated drawer with a backdrop.
- The settings panel opens in a right-side drawer.
- Cards, lists, audio controls, and settings adapt to small and large screens.
- Interactive controls use labeled fields and semantic form elements.
- The application supports system, light, and dark appearance modes.

Because prayer times and Islamic event dates can be timezone-sensitive, geolocation and browser timezone support affect the rendered results.

## Deployment

### Vercel

The project can be deployed to Vercel:

1. Import the GitHub repository.
2. Set `UMMAH_API_KEY` in the project environment settings.
3. Select the production branch.
4. Deploy with the default Next.js build settings.

The project uses standard Next.js build and start commands, so it can also be deployed to other Node.js-compatible hosting platforms.

Before deploying, confirm that API requests are permitted in the hosting environment and that the API key is configured securely.

## Contributing

Contributions are welcome.

1. Create or identify an issue describing the change.
2. Create a feature branch from the current default branch.
3. Make focused changes with clear, descriptive commit messages.
4. Run linting and a production build:

   ```bash
   npm run lint
   npm run build
   ```

5. Open a pull request describing the motivation, implementation, and testing performed.

Please keep changes consistent with the existing TypeScript, App Router, Tailwind, React Query, and shadcn-style component patterns.

## License

No license file is currently included in this repository. Add a license before treating the project as approved for public reuse or redistribution.
