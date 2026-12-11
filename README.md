# Zayka

A cherry-red, AFTERHOURS-inspired video-meeting frontend.

## Current state

This repository currently contains the responsive Zayka landing page and frontend interactions:

- Editorial dark/obsidian visual identity with cherry accents
- Responsive desktop and mobile layout
- Create-room modal with a four-digit demo code
- Copy room code and invitation actions
- Four-digit join-code input and basic validation

**Important:** the current room-code flow is a frontend prototype. It does not create shared rooms across devices and does not provide live audio/video yet.

## Deploy with Cloudflare Pages

This is a static site with no build step.

1. In Cloudflare, open Workers & Pages and create a Pages project.
2. Connect this GitHub repository.
3. Select the `main` branch.
4. Set the build command to empty (or no build command).
5. Set the output directory to `/`.
6. Deploy.

The site entry point is `index.html`.

## Next implementation stage

To support real meetings, add server-side room allocation, WebSocket signaling, WebRTC peer connections, and TURN support. Four-digit codes have a small search space, so production rooms should also use rate limits, expiration, and other abuse protections.
