PARKOUR WORLD ONLINE - PRIVATE ROOMS + FRIEND REQUESTS (PROTOTYPE)

FILES
- index.html: browser game with private room creation, flags, online player list, friend requests, accept/reject, friends list and room chat.
- server.js: Node.js WebSocket server.
- package.json: server dependency.

MAKE SERVER / CREATE ROOM
1. Deploy server.js and package.json as a Node Web Service on Render.
2. Build command: npm install
3. Start command: npm start
4. Copy the secure WebSocket URL (wss://YOUR-SERVICE.onrender.com).
5. Deploy index.html to Netlify.
6. In game, open Online Multiplayer, enter server URL, nickname and flag.
7. Tap 'Make Server / Create Room'. It generates a private room code and connects.
8. Send that room code to friends. They enter the same code and connect.

FRIENDS
- Connect to the same multiplayer server.
- See players currently online.
- Tap Add friend to send a request.
- Recipient can Accept or Reject.
- Accepted players appear in My friends.
- Current implementation stores friend data only in server memory; it resets if the server restarts.
- Player identity is a browser-generated key, not a protected account.

IMPORTANT LIMITATIONS BEFORE PUBLIC RELEASE
This is a prototype, not production-ready. It has no secure accounts, database, parental controls, anti-cheat, robust moderation, blocking/reporting, or abuse prevention. Browser-generated IDs can be spoofed. For a public game, add proper account authentication, a database, rate limits, friend blocking/reporting, and moderated chat. Because children may play, do not collect real names, addresses, phone numbers, or other personal information. Have a parent/guardian oversee public chat and deployment.
