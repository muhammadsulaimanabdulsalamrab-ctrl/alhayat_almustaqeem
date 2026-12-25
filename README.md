# Al Hayatul Mustaqeem

A separate responsive Qur’an and Islamic learning website for reading, recitation, du’as, hadith, and stories. Credits: “Made by Mansoor · With help from Shaik Abdullah.”

## Website

- English and Urdu Qur’an translations, all 114 surahs, Arabic text from Quran.com v4
- Per-ayah and full-surah recitation with four EveryAyah reciters
- Searchable du’as, hadith, and prophet stories
- Dark mode and mobile layouts
- Private `/upload` studio with MP3 upload and browser recording
- Audio stored in a private Backblaze B2 bucket

## Deploy to Vercel

Connect this repository to Vercel with the repository root as the project root, no build command, and `./` as the output directory. Add these Production environment variables before deploying:

- `B2_KEY_ID` — Backblaze application key ID
- `B2_APPLICATION_KEY` — Backblaze application key secret
- `B2_BUCKET=almustaqeem`
- `B2_REGION=eu-central-003`
- `ADMIN_USERNAME=abdullah`
- `ADMIN_PASSWORD` — set privately in Vercel; never commit it
- `APP_ORIGIN=https://alhayatulm.vercel.app`

Use a Backblaze application key restricted to the `almustaqeem` bucket with list, read, write, and bucket CORS configuration permissions. The bucket stays private; the API creates short-lived signed upload and playback URLs. On the first successful studio login, the API applies bucket CORS for the configured site origin. More detail is available at `/setup` after deployment.

Studio: `/upload`.

## APIs

Qur’an text and translations use the free Quran.com v4 API (English translation 131, Urdu translation 97). Per-ayah recitation files use EveryAyah.com. Islamic learning datasets are bundled from the An Nur project and should be reviewed by a knowledgeable person before publication.
