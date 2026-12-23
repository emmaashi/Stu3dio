First Place @ Hack the North, North America's largest hackathon. Visit [our devpost](https://devpost.com/software/vibe-director) for more information. 

<img width="1466" height="715" alt="image" src="https://github.com/user-attachments/assets/8fa41523-1ccc-4844-8742-219d4fa8a8d8" />
<img width="1082" height="647" alt="image" src="https://github.com/user-attachments/assets/6616b476-f0be-4a6f-bc22-2ecda5d61fae" />

## Generate a film locally

Install [Node.js 22](https://nodejs.org/), [Bun](https://bun.sh/) and [FFmpeg](https://ffmpeg.org/download.html). Start Redis on port 6379.

```sh
git clone https://github.com/emmaashi/Stu3dio.git
cd Stu3dio
```

1. In a fresh Supabase test project, run the [SQL migrations](backend/supabase/migrations) in filename order. Create a public `htn2025` storage bucket and allow backend uploads.
2. Create `backend/.env` with your Supabase credentials and API keys from [Google AI Studio](https://aistudio.google.com/apikey) and [fal.ai](https://fal.ai/dashboard/keys).

   ```dotenv
   SUPABASE_URL=
   SUPABASE_ANON_KEY=
   GEMINI_API_KEY=
   FAL_KEY=
   ```

3. Update the text and image model IDs in [gemini.ts](backend/src/ai/gemini.ts) to [supported Gemini models](https://ai.google.dev/gemini-api/docs/models). The default text model has been [retired](https://ai.google.dev/gemini-api/docs/deprecations).
4. From the repo root, start each server in its own terminal.

   ```sh
   # Terminal 1
   cd backend && bun install && bun run dev
   ```

   ```sh
   # Terminal 2
   cd frontend && npm ci && npm run dev
   ```

Open [localhost:3000](http://localhost:3000), select **New film** and describe your idea. Generation uses your API credits.
