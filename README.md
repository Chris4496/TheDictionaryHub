# The Dictionary Hub

An ad-free English dictionary web application that aggregates definitions, pronunciations, examples, synonyms, and antonyms from multiple major dictionaries (Cambridge, Oxford, Merriam-Webster) into a single clean interface.

- **Live App:** [dictionary.chriskwok.dev](https://dictionary.chriskwok.dev)
- **Project Write-up:** [chriskwok.dev/projects/the-dictionary-hub](https://chriskwok.dev/projects/the-dictionary-hub)
- **Backend API:** [Chris4496/TheDictionaryHubAPI](https://github.com/Chris4496/TheDictionaryHubAPI)

## Features

- **Multi-Source Lookup:** Compare definitions, phonetic pronunciations, and usage examples across multiple dictionaries in one search.
- **Synonyms & Antonyms:** Built-in thesaurus data to support vocabulary study.
- **Installable PWA:** Fast client-side navigation with React Query caching and offline-ready shell.

## Tech Stack

- React 18, TypeScript, Vite
- Chakra UI, Framer Motion, React Router, React Query
- `vite-plugin-pwa`

## Local Development

```bash
git clone https://github.com/Chris4496/TheDictionaryHub.git
cd TheDictionaryHub
npm install
npm run dev
```

Build for production:

```bash
npm run build
```
