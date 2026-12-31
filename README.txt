AFTERIMAGE — ART SCANNER

This is a static, browser-based camera experience. It does not upload camera footage.

HOW TO PUBLISH A SHAREABLE LINK
1. Open https://app.netlify.com/drop
2. Drag the entire `negative-art-scanner` folder (or its ZIP) onto the page.
3. Netlify will publish it and give you a public HTTPS URL.
4. Open that URL on a phone, allow camera access, and test it.
5. Share the URL or create a QR code pointing to it.

IMPORTANT
- Camera access requires HTTPS (Netlify provides HTTPS) or localhost.
- Visitors tap the four corners of the painting clockwise. The negative effect is applied only inside that outlined area.
- This first version uses manual four-corner outlining, rather than automatic AI artwork recognition. This keeps the rest of the camera view unchanged and avoids sending camera footage to a server.
- Best results: hold the phone steady, keep all four painting corners visible, and avoid strong reflections.
