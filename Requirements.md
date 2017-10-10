### User Flows

#### Starting a session
Jill (the 'Host') creates a session on nextup.live using her smartphone. She selects (or creates) a collaborative playlist in Spotify to use for the session. She receives a code that can be given to friends to connect to her session. She is also automatically connected to her session to be able to participate as well.

#### Joining a session
Jill gives Bob the code to her session (think like Jackbox party pack), he is able to join the session and then participate by adding or voting on songs. Bob has a Spotify account, so the collaborative playlist is automatically followed. After the session he will have the playlist saved for later listening.

#### Playing on a separate device
Jill has started a session that a few friends have joined. Now she tells her smart TV to play the playlist associated with the session. Nextup.live detects that the playlist is being played, and ensures the current session is properly reflected on the playlist.

### High level user requirements for nextup.live

* Allow playback on any device Spotify supports
    * Smart TVs, home devices (Google Home, Alexa), etc type devices should be able to play the music
    * Why: Users are less and less playing directly from their device anymore. Their phone is mostly acting as a remote control for music playback, hence requiring either the ability to detect or at least allow the user to pick the playback device.
* Don't require users to have a Spotify account to participate
    * The person playing needs a Spotify account by their ToS
    * No account means you don't get the playlist tied to your account
    * May need to rate limit depending on what the Spotify API allows
* No active client required
    * This means if someone is playing from a separate device and stops using the app that started the session the session doesn't end.
    * Leveraging a playlist for this means that playback can continue no matter what happens to any nextup.live session or the 'host'