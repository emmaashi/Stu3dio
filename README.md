First Place @ Hack the North, North America's largest hackathon. Visit [our devpost](https://devpost.com/software/vibe-director) for more information. 

<img width="1466" height="715" alt="image" src="https://github.com/user-attachments/assets/8fa41523-1ccc-4844-8742-219d4fa8a8d8" />
<img width="1082" height="647" alt="image" src="https://github.com/user-attachments/assets/6616b476-f0be-4a6f-bc22-2ecda5d61fae" />

## Run locally

Install [Node.js 22](https://nodejs.org/) and run this in a terminal.

```sh
git clone https://github.com/emmaashi/Stu3dio.git
cd Stu3dio/frontend
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000) and select **Echo Hunter** to explore the studio without API keys.

<details>
<summary>Optional setup for generating new films</summary>

1. Install [Bun](https://bun.sh/) and FFmpeg. Start Redis on port 6379.
2. In a fresh Supabase test project, run the [SQL migrations](backend/supabase/migrations) in filename order. Create a public `htn2025` storage bucket and allow uploads from the backend.
3. Create `backend/.env` with `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `GEMINI_API_KEY` and `FAL_KEY`.
4. In a second terminal, run `bun install` and `bun run dev` from `Stu3dio/backend`. Refresh the studio once the server starts on port 5000.

</details>
