# Last Turn — UIC Campus Finder

Final submission source. Only East Campus buildings with submitted photo documentation are shown. The SCE Inner Circle route is the demonstrated three-step team-checked route. Other buildings have photo-based references and do not claim verified indoor turn-by-turn navigation. Not an emergency navigation tool.

## Deploy to Vercel

Upload the **contents** of this folder to your existing GitHub repository (do not upload this ZIP or node_modules). Vercel will automatically redeploy from main. Framework: Vite; build: `npm run build`; output: `dist`.

## Run locally

`npm install` then `npm run dev`.

## Functional evaluation update
See `study/REVISION_LOG.md` and `study/SESSION_GUIDE.md`. Researcher tools are at the bottom of the app. After consent, enter an anonymous participant ID, select a task, start recording, stop and export JSON before refreshing. No data is sent to a server. Do not publish exported research data. The second task is landmark planning, not a verified room route.

## Step photo fix
The SCE Inner Circle main entrance route now shows distinct entrance, stairs/escalator and Inner Circle area photographs from the team SCE photo guide (pages 3, 6, 8). Recovery uses the previous step's photo. Other steps without a matching photo show an explicit unavailable message. The photos are landmark references, not proof of exact turns. Run `node tests/photo-check.cjs` from the project root for the photo-selection regression check. Run `npm install` and `npm run build` before deploying; browser-test Continue, Previous, recovery, both floor-change modes and building switching. Full browser testing was blocked in the editing environment by unavailable npm registry access.
