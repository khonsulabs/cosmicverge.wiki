# Authentication

This is describing the flow as written using [basws](https://github.com/khonsulabs/basws) and WebSockets. It will need to be updated once we have our new APIs written -- and we will need to either re-implement this flow on top of QUIC or come up with a new mechanism for validating clients.

For reference, the protocol used for basws: [basws-shared/src/protocol.rs](https://github.com/khonsulabs/basws/blob/main/basws-shared/src/protocol.rs).

## Flow: Client isn't logged in

* Upon connecting to the Cosmic Verge API server, it sends a `ServerRequest::Greetings` with `installation_id` of None.
* The server creates a new Installation and returns `ServerResponse::NewInstallation(InstallationConfig)`.
* The client stores the `InstallationConfig`.
* Upon the user clicking a Log In button, the client sends a `cosmicverge_shared::Request::AuthenticationUrl(OAuthProvider)` request
* The server responds with `cosmicverge_shared::Response::AuthenticateAtUrl { url }`. When constructing the callback URL, the `state` parameter constains the client's `InstallationConfig.id`.
* The client launches the URL in the browser.
* The user completes logging in on the OAuth provider's website, which then redirects the browser to the server at the callback path for the provider. For example, Twitch's callback is /v1/auth/callback/twitch. The OAuth server sends a `code` parameter as well as a state parameter with our original value that we speficied.
* "Random Webserver" (Rando) calls the OAuth provider's "token" endpoint to exchange the `code` parameter for an access token.
* Rando then will call the OAuth provider's user info API to get the user's unique ID and other information we might need from that service.
* Rando then sends a pubsub message notifying all the servers that the installation_id identified by the `state` parameter has logged in.
* The original server (the server) receives the notification that an installation_id has connected. It looks up to see if the installation_id that logged in is connected, and finds that it is. 
* The server calls [`basws_server::Server.associate_installation_with_account`](https://docs.rs/basws-server/0.1.4/basws_server/struct.Server.html#method.associate_installation_with_account)
* The server calls [`basws_server::Server.send_to_installation_id`](https://docs.rs/basws-server/0.1.4/basws_server/struct.Server.html#method.send_to_installation_id) to send a `cosmicverge_shared::Response::Authenticated { account, pilots }` response.
* The client proceeds with allowing the user to select a pilot.

