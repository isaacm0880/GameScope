# GameScope Privacy Policy

Last updated: 17 December 2026

## Scope and controller
This policy describes the official hosted GameScope Discord application, operated by the GameScope maintainer (GitHub: isaacm0880). Independently self-hosted instances have their own operators and data practices.

## Information processed
- Discord interaction data, including user, server, channel and interaction identifiers, permissions and role membership, is processed to respond to commands and enforce access controls.
- Game search text, Steam App IDs and selected command options are processed to retrieve game information.
- Server IDs and settings (including role/channel IDs, embed preferences, visibility and content counts) are stored in SQLite. Global presence preferences are also stored.
- Operational logs may contain timestamps, Discord identifiers, errors and diagnostic information. Game information and search results are temporarily cached in memory.
- The bot uses slash commands and interactive components; it does not require the privileged message-content intent. It does not maintain a dedicated database of ordinary chat messages or individual user profiles.

## Purposes and lawful bases
Where UK GDPR or equivalent law applies, processing is necessary to provide requested functionality and administer server settings, and is based on legitimate interests in operating, securing and troubleshooting the service where appropriate. Information may also be processed to comply with legal obligations.

## Third parties
Discord provides the interaction and messaging platform. GameScope sends game queries or identifiers to Steam, ProtonDB and Proton Pulse to retrieve information; Discord user IDs are not intentionally included in those game-data requests. Hosting infrastructure processes service traffic and storage. External links, including SteamDB and PCGamingWiki, are governed by the destination's own policies. Public responses are visible to people with access to the relevant Discord conversation; private responses use Discord's ephemeral functionality.

GameScope does not sell personal data or use it for targeted advertising. Third-party providers may process information outside your country under their own arrangements.

## Retention and security
Server settings persist across restarts and may remain after the bot is removed until deleted by the operator. Cached results expire according to configured cache durations (normally 900 seconds). Operational log and backup retention depends on the hosting configuration; contact the operator for details. Access to persistent data and credentials is restricted to authorised operators. No system can guarantee absolute security.

## Your rights
Depending on applicable law, you may request access, correction, deletion, restriction, portability or object to processing. You may also complain to the relevant supervisory authority, including the [UK Information Commissioner's Office](https://ico.org.uk/). Removing the bot or user installation stops future use but does not automatically delete existing stored settings or Discord messages. Contact the operator to request deletion; server-wide settings deletion may require verification of server authority. Discord itself controls retention of messages and interactions on its platform.

## Contact and updates
Contact the maintainer via [GitHub](https://github.com/isaacm0880). If necessary, open a [public issue](https://github.com/isaacm0880/GameScope/issues) asking for a private contact route without including personal data. This policy will be updated in the repository when practices change.
