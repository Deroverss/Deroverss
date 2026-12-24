<div align="center">

# Building systems that keep communities moving.

Discord infrastructure · Web development · Automation

**Reliable by design. Simple to use.**

[Featured work](#featured-work) · [Engineering milestones](#engineering-milestones) · [Focus](#focus)

</div>

---

## Featured work

### ATHER CONTROL
**One Controller. Multiple Music Workers. Independent server experiences.**

A Discord music system designed to manage multiple voice channels and servers through a single control experience.

| Area | What I built |
| :--- | :--- |
| Architecture | A central Controller with a scalable network of Music Workers. |
| Server isolation | Independent queues, playback sessions, permissions, and settings for each server. |
| Playback reliability | Transition protection, stale-event handling, reconnection, and session cleanup. |
| Everyday controls | Compact slash commands, a control panel, and automatic Now Playing cards. |
| Voice channel boundaries | Controls and queues scoped to the user's voice channel and the relevant Worker. |
| Always-on sessions | Admin-configured 24/7 voice presence with automatic rejoining. |

The implementation is maintained in a private repository. This profile shares the project's capabilities and engineering milestones.

## Engineering milestones

- **Built for multiple communities:** separated server state so activity in one server does not interfere with another.
- **Made playback more resilient:** addressed Skip transitions, delayed playback events, and player lifecycle cleanup.
- **Improved the user experience:** shortened commands, clarified responses, and automated music cards.
- **Strengthened control boundaries:** linked card actions to their own Worker and required users to share its voice channel.
- **Added persistent voice presence:** reserved one Worker for a server's 24/7 channel while leaving others available.
- **Documented releases:** kept a readable history of additions, fixes, and removed features.

## Focus

**Discord systems**  
Bots, interactions, permissions, multi-server configuration, and background workers.

**Web development**  
Clear interfaces and practical experiences for users and communities.

**Automation**  
Tools that reduce repetitive work and make day-to-day operations easier.

## Working stack

`JavaScript` · `Node.js` · `Discord API` · `Lavalink` · `HTML` · `CSS` · `Python` · `Git` · `Linux`

---

<div align="center">
<sub>Build with purpose. Improve with every release.</sub>
</div>
