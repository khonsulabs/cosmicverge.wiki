# Authentication

This is describing the flow as written using [basws](https://github.com/khonsulabs/basws) and WebSockets. It will need to be updated once we have our new APIs written -- and we will need to either re-implement this flow on top of QUIC or come up with a new mechanism for validating clients.

For reference, the protocol used for basws: [basws-shared/src/protocol.rs](https://github.com/khonsulabs/basws/blob/main/basws-shared/src/protocol.rs).

## Flow: Client isn't logged in

* Upon connecting to the Cosmic Verge API server, it sends a `basws_shared::ServerRequest::Greetings` with `installation_id` of None.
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

## Flow: Client relaunches after previously authenticating

* Upon connecting to the Cosmic Verge API server, it sends a `basws_shared::ServerRequest::Greetings` with `installation_id` containing the saved `InstallationConfig.id`.
* The server has its [`ServerLogic::lookup_or_create_installation`](https://docs.rs/basws-server/0.1.4/basws_server/prelude/trait.ServerLogic.html#tymethod.lookup_or_create_installation) function invoked. We try to find the existing InstallationConfig stored in the database. If we can't find an existing one, we create a new one instead.
* The server responds with `basws_shared::ServerResponse { challenge }` which contains a random 32-byte value generated to validate this session.
* The client receives the challenge and hashes it along with the `InstallationConfig.private_key`. The resulting Sha256 hash is then sent to the server using `basws_shared::ServerRequest::ChallengeResponse(value)`
* The server computes the same challenge response and verifies that they match.
* The server has its ['ServerLogic::lookup_account_from_installation_id`](https://docs.rs/basws-server/0.1.4/basws_server/prelude/trait.ServerLogic.html#tymethod.lookup_account_from_installation_id) to see if the client had previously logged into an checks to see if the installation_id has been logged into an account.
* The server has its [`ServerLogic::client_reconnected`](https://docs.rs/basws-server/0.1.4/basws_server/prelude/trait.ServerLogic.html#tymethod.client_reconnected) function invoked,
  * The ServerLogic looks to see if an account was loaded, and if it was, it sends a `cosmicverge_shared::Response::Authenticated { account, pilots }` response.
  * If it wasn't logged in, it sends a `cosmicverge_shared::Response::Unauthenticated` message.
* The client proceeds with allowing the user to select a pilot or showing the log-in screen, depending on the response.

## Requirements to keep these flows secure

* `InstallationConfig.id` is considered a "public" identifier for a given connected client. The server should never trust just an installation_id alone. By treating it as a public identifier, it allows a much simpler flow during OAuth because the state value can simply be this ID.
* `InstallationConfig.private_key` is considered a private value. The only time it is sent across the network is when the server is initializing a new InstallationConfig. After that point, the client will only use that private_key to generate challenge responses. This value must be kept secret, otherwise you can use these credentials to reconnect anywhere.
* The `nonce` used during challenge must be randomly generated using a cryptographically safe algorithm.
* `SHA-256` must still be considered secure, although it would still be very tricky to exploit any hashing algorithm given the random `nonce`
* TLS must be used for all communication and must be assumed secure.