# Private browser chat (single visitor)

This is a small deployable one-to-one text chat. The visitor does not need an account.
The owner must keep the owner dashboard open in a browser and allow notifications.
When the visitor opens the invite link, the owner dashboard can show a browser notification.

## Your private links (after deployment)
Replace `YOUR-APP-HOST` with the HTTPS address given by your hosting provider.

- Send this invite link to the one person:
  `https://YOUR-APP-HOST/chat/KdrJ1RGe3DpnYQ?key=MROuvqydW0L34C_EbluoltJn`
- Keep this owner link private:
  `https://YOUR-APP-HOST/owner?key=_a-5bHH3QKhnb9IyyWz4SvHtX019L94A`

## Deploy (Render or another Node.js host)
1. Create a new **Web Service** from this project ZIP / Git repository.
2. Build command: `npm install`
3. Start command: `npm start`
4. Add these environment variables:
   - `ROOM_ID` = `KdrJ1RGe3DpnYQ`
   - `OWNER_KEY` = `_a-5bHH3QKhnb9IyyWz4SvHtX019L94A`
   - `VISITOR_KEY` = `MROuvqydW0L34C_EbluoltJn`
5. Deploy. Open the owner link on your phone and allow browser notifications.
6. Send only the invite link to the intended person.

## Important limitations
- Both people need an internet connection.
- The owner dashboard must remain open for instant browser notifications. Browser/OS battery settings may delay notifications in the background.
- Messages are held in server memory and are lost if the service restarts. This starter project does not provide durable message history or end-to-end encryption.
- Use HTTPS. Do not use this for passwords, financial information, or highly sensitive conversations.
- A private link is a bearer secret: anyone who receives or forwards it may be able to join. Keep the owner link secret.
