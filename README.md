# Al Hayatul Mustaqeem

A separate static Qur’an and Islamic learning website for reading, recitation, du’as, hadith, and stories. It credits Mansoor, with help from Shaik Abdullah.

## Website

- Responsive English and Urdu Qur’an translations
- All 114 surahs and full Arabic text from Quran.com v4
- Per-ayah and continuous surah playback using EveryAyah recitations
- Four selectable reciters
- Searchable du’as, hadith, and prophet stories from the An Nur project datasets
- Private `/upload` recitation studio with direct MP3 upload and microphone recording (browser WebM audio)
- Dark mode and mobile layouts

## Separate repository

This folder is its own Git repository. Deploy its root directory to Vercel as project `alhayatulm`. The expected production URL is `https://alhayatulm.vercel.app`.

## Audio storage

The upload studio requires a Cloudflare R2 bucket and the Cloudflare Worker in `worker.js`. Follow [`setup.html`](setup.html) (or open `/setup` after deployment). The R2 bucket must remain private; the Worker handles public audio streaming and authenticated uploads. The Worker username is configured as `abdullah`. Store `ADMIN_PASSWORD` and `SESSION_SECRET` as Worker secrets. Do not commit credentials.

The studio username can be set to `abdullah`; enter its password directly at the Cloudflare Worker secret prompt. Do not save that password in this repository. The initial front-end Worker URL is a placeholder in `hayat.js` and `studio.js`; replace it with the deployed `workers.dev` URL and deploy the site again. R2 usage is bounded by Cloudflare’s free tier and can incur charges above included quotas.

## Content and APIs

- Qur’an Arabic and translation: Quran.com v4 API, English translation 131 and Urdu translation 97
- Per-ayah audio: EveryAyah.com public recitation files
- Du’as, hadith, stories, and surah metadata: included datasets from An Nur

Audio translations, hadith, and story content should be reviewed by a knowledgeable person before publication. Credit on the website: “Made by Mansoor · With help from Shaik Abdullah.”
