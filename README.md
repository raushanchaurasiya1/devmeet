# DevMeet — Live WebRTC Video Meeting, Whiteboard & Code Collaboration

Ready to deploy on **Vercel**, **Netlify Drop**, or **GitHub Pages**.

## Deploy to Vercel (Fastest — 1 minute)
1. Upload `index.html` and `vercel.json` to a new GitHub repository under your account (`chaurasiyaraushan7-2255`), e.g. `devmeet`.
2. Go to [vercel.com/new](https://vercel.com/new) and sign in with GitHub.
3. Select the `devmeet` repository and click **Deploy** (no build command or framework preset needed).
4. Share the live `https://your-app.vercel.app/?room=your-room-code` link with friends!

## Deploy via Vercel CLI
```bash
npm i -g vercel
vercel --prod
```

## Notes
- First person to join a room code automatically becomes the PeerJS host.
- Anyone opening the same room code or `?room=...` link connects over WebRTC for live audio/video, screen sharing, synced whiteboard strokes/sticky notes, synced code editor/line comments, chat, reactions, and issue tracker.
- Use **Solo Demo** mode in the lobby to preview all features alone with simulated teammates.
