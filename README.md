# Glowstone

A silent co-op browser game for three players, made for an EDUC 603 class activity on coordinative communication (Moradzadeh et al., 2025, pp. 605–607).

Each player sees only their own glowing stones, and a stone opens only when two critters stand on it. There is no chat, so players have to invent signals with their moves and spins.

## Run it in class

1. The host opens the page and chooses **Host a game**. Keep that window in front: it runs the game.
2. Each player opens the page on their own laptop, chooses **Join a game** and types the four-letter code.
3. The host starts each round and opens the debrief at the end.

| Round | New rule |
|---|---|
| 1 · Co-op | Team score. Two critters open a stone. |
| 2 · Truce | Everyone scores alone. A half-charged stone can be finished by one critter, and a spin pushes away anyone you touch, so you can invite a partner and then push them off. |

Players connect directly to the host's browser through WebRTC ([PeerJS](https://peerjs.com/)). Everyone needs internet access. Test once on the classroom Wi-Fi before class: if players can't join, try a phone hotspot.

**Practice with bots** works for one person without any connection.

## Reading

Moradzadeh, S., Zhang, Z., Gui, X., & Kou, Y. (2025). The state of video game research in computer-supported cooperative work – A systematic literature review. *Computer Supported Cooperative Work (CSCW), 34*, 587–638. https://doi.org/10.1007/s10606-025-09519-z
