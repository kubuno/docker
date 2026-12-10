# Demo: features that reach an external service

Purpose: a public demo must never let a tester connect a real account or make the
server call a third party. This inventory lists, per repository, every feature that
connects to an external service or account, or fetches a URL chosen by a user, with the
server handler and the UI entry point, a risk rating, and how to switch it off.

Status of protection in the demo (see [`DEMO.md`](DEMO.md)):

| Layer | Covers |
|---|---|
| Core demo mode (`KV__SERVER__DEMO_MODE=true`) | the core's own connectors (section "core" below) |
| Module demo mode (`KUBUNO_DEMO_MODE=1`, handed to each module) | implemented for **mail, drive, calendar, chat, assistant, keestore, p2pnas, stt, office** (refusals) and **maps, photos, notes, wiki, forum, contacts, tasks, app** (flag read, sample data where useful); flow, forms, media, books, code are handled separately |
| Egress firewall for the demo user (`install-demo.sh --egress-firewall`) | all modules: only TCP 80/443 to public addresses can leave, nothing reaches the LAN, the VPN ranges, the host itself or other loopback ports |

Until a module reads `KUBUNO_DEMO_MODE`, the firewall is the only barrier for the
entries rated High or Medium below: it stops internal targets (SSRF to the LAN, the
host, the modules' ports) but not a request to a public host on 80/443, so a
user-chosen URL can still reach the internet. Rating: **High** = a user-controlled
host, URL or credential reaches an arbitrary third party; **Medium** = a fixed
third-party service, or an administrator-only setting; **Low** = no outbound
connection to a user-chosen target.

Method: static reading of the server handlers (grep of HTTP clients, git, process
spawning, OAuth, SMTP/IMAP, webhooks, then reading the handlers). Items marked
"unverified" were not traced to the end. Paths are relative to the workspace root.

## Top risks per module

| Module | Top risk | Switch-off available today |
|---|---|---|
| core | remote storage mounts, OAuth/LDAP providers, mail relay, marketplace | demo mode (done) |
| mail | IMAP/SMTP accounts, OAuth, send-as, forwarding, own SMTP/IMAP/POP3, outbound queue | demo mode (done) |
| flow | HTTP request node, 100+ SaaS nodes, AI nodes, DB/IMAP/SSE nodes, credentials test (raw TCP) | demo mode (done) |
| drive | import from URL, remote storage connections (WebDAV, SFTP, FTP, SMB, NFS, cloud drives) | demo mode (done: import-url, remotes, SMB refused; embeddings off) |
| forms | webhook on every public submission, no URL validation | demo mode (done) |
| code | git clone of any https host, extension install from a registry | demo mode (done) |
| calendar | ICS/webcal subscription by URL, weather (Open-Meteo) | demo mode (done: subscribe, refresh, geocode refused; sync worker off) |
| chat | link preview (server-side fetch), GIF search, STUN/TURN | demo mode (done: no link fetch, GIF refused, no ICE servers) |
| media | web radio and IPTV stream proxies (user URL), metadata and lyrics scrapers | demo mode (done) |
| books | cover download from a client-supplied URL, online metadata | demo mode (done) |
| assistant | AI provider key and base URL (admin) | demo mode (done: provider settings read-only, no remote provider) |
| p2pnas | outbound peer handshake and manifest restore to user-given addresses, mDNS | demo mode (done: peers, restore, repair, rebalance refused; listener, mDNS, DHT off) |
| maps | tile, geocoding, routing, POI proxies (fixed hosts) plus direct browser calls | fixed public hosts, no user URL; demo mode seeds a sample collection; CSP for browser calls |
| keestore | breach check (HaveIBeenPwned, k-anonymity) | demo mode (done: breach check refused) |
| office | Third-party font import by URL, Monaco editor loaded from a public CDN (browser side) | demo mode (done: font-by-URL refused); Monaco still from CDN: bundle locally |
| stt | model download from a fixed host (admin) | demo mode (done: download refused) |
| app, notes, paintsharp, photos, contacts, forum, tasks, wiki | none found (app editor can embed YouTube/Vimeo/maps iframes browser side) | n/a |

## core (`core/server`, `core/web`)

Covered by demo mode: the server answers 403 `DEMO_DISABLED` (layer
`core/server/src/middleware/demo.rs`) and the admin sections are replaced by a notice
(`core/web/src/admin/views/AdminPage.parts.tsx`).

- OAuth sign-in and provider configuration | `core/server/src/handlers/auth/oauth.rs`, `core/server/src/handlers/admin/oauth_providers.rs` | admin section `sso` | High (third-party redirects, provider secrets)
- LDAP / directory sync | `core/server/src/handlers/admin/ldap.rs` | admin section `ldap` | High (arbitrary host and bind credentials)
- Outgoing mail relay (SMTP) and test | `core/server/src/handlers/admin/mail.rs`, `core/server/src/mailer/` | admin section `email` | High
- TLS certificate upload, ACME requests | `core/server/src/handlers/admin/network.rs`, `core/server/src/network/acme.rs` | admin section `network` | Medium
- Core and per-module database connections, migration, schema prefix | `core/server/src/handlers/admin/db_connections.rs`, `db_switch.rs`, `module_databases.rs` | admin section `database` | High (arbitrary database host)
- Data migration from another server | `core/server/src/handlers/admin/data_migration.rs` | admin section `data-migration` | High
- Module marketplace (catalogue listing, install, uninstall; fetches GitHub releases) | `core/server/src/handlers/admin/marketplace.rs`, `core/server/src/modules/marketplace/` | admin section `marketplace` | High (downloads and runs code)
- Remote storage mounts used by modules (WebDAV, SFTP, FTP, SMB, NFS, Google Drive, Dropbox) | `core/server/src/handlers/storage_mounts.rs`, `core/server/src/storage/remote/` (internal routes `/internal/storage/mounts/*`, `/internal/storage/smb-shares/*`) | exposed by drive | High
- Support key registration | `core/server/src/handlers/admin/subscription.rs` | admin section `subscription` | Medium
- Backup and restore (remote targets) | `core/server/src/handlers/admin/backup.rs` | admin section `backup` | Medium
- Domain DNS verification and mail checks | `core/server/src/handlers/admin/domains.rs` | admin section `domains` | Medium
- Linked-account sign-in | `core/server/src/handlers/auth/accounts.rs` (`POST /api/v1/linked-account/login`) | login page | Medium
- Not blocked, to review: push notification device registration (`core/server/src/handlers/push.rs`, would reach FCM/APNs only if keys are configured), personal API tokens (`handlers/api_tokens.rs`, inbound only), MCP endpoint (`handlers/mcp.rs`, inbound).

## mail (`mail/server`, `mail/web`)

Covered by demo mode (`mail/server/src/services/demo.rs`): requests refused with 403
`DEMO_DISABLED`; SMTP/IMAP/POP3 listeners, outbound queue, sync and scheduler workers
are not started; fictional local mailbox per user; sends stay inside the demo.

- IMAP/POP3 and SMTP accounts: create, edit, test, sync | `mail/server/src/handlers/accounts.rs`, `mail/server/src/services/imap_service.rs`, `smtp_service.rs`, `workers/sync_worker.rs` | `mail/web/src/settings/AccountForm.tsx`, `AccountsTab.tsx` | High
- OAuth to Google and Microsoft | `mail/server/src/handlers/oauth.rs`, `services/oauth.rs` | `mail/web/src/settings/providers.ts` | Medium
- Send-as addresses (verification mail to an arbitrary address) | `mail/server/src/handlers/send_as.rs` | `AccountsTab.tsx` | High
- Forwarding rules and POP/IMAP policy | `mail/server/src/handlers/forwarding.rs`, `pop_imap.rs` | `mail/web/src/settings/ForwardingTab.tsx` | High
- Automatic replies | `mail/server/src/handlers/vacation.rs` | settings | Medium (sends mail)
- Mailbox migration from a third-party IMAP server | `mail/server/src/handlers/migration.rs` (`/internal/migration/*`) | none (core-to-module) | High
- Own SMTP, IMAP, POP3 services and outbound delivery queue with relay | `mail/server/src/server/` (`smtp.rs`, `imap.rs`, `pop3.rs`, `queue.rs`, `outbound.rs`, `relay.rs`) | `mail/web/src/admin/RelaySection.tsx` | High (public listeners, real delivery)
- DKIM keys, DNS diagnostics | `mail/server/src/handlers/dkim.rs`, `diagnostics.rs` | `mail/web/src/admin/DkimSection.tsx`, `DiagnosticsSection.tsx` | Medium
- Sender logo lookup (fetches a logo from the sender's domain) | `mail/server/src/handlers/avatar.rs`, `services/avatars.rs` | message reader | Medium
- Web Key Directory discovery when encrypting | `mail/server/src/services/wkd.rs`, `handlers/messages/pgp.rs` | composer (encrypt) | Medium
- Calendar invitations sent as mail | `mail/server/src/handlers/events.rs` | none (core event) | Medium

## flow (`flow/server`, `flow/web`)

Covered by demo mode (`flow/server/src/services/demo.rs`): in demo the node types below are not
registered (`NodeRegistry::retain_internal`), so they are absent from the catalogue and fail as
"unknown node" if a definition smuggles one in; saving, importing or duplicating a workflow that
uses one answers 403 `DEMO_DISABLED`; credentials cannot be created, edited or tested; the
IMAP/POP3 and SSE listeners are not started; two fictional sample workflows (internal nodes only)
are created per user. Logic, code, sub-workflow, cron, webhook-in and `kubuno.*` nodes keep working.
Outside the demo, the generic guard `flow/server/src/runtime/net_guard.rs` (resolves the host, covers
the reserved, NAT64 and 6to4 ranges) and the administrator's egress lists (`runtime/egress.rs`)
block internal addresses but any public host is reachable.

- HTTP Request node | `flow/server/src/nodes/external/mod.rs` | `flow/web/src/NodePicker.tsx`, `NodeConfigPanel.tsx` | High | blocked in demo
- AI nodes (`ai.*`: agent, OpenAI, Anthropic, Gemini, Mistral, OpenAI-compatible with a custom `base_url`, HTTP tool) and `external.ai` | `flow/server/src/nodes/ai/provider.rs`, `nodes/external/mod.rs` | same | High | blocked in demo (egress check per call not traced; moot in demo)
- About 100 SaaS integration nodes (`svc.*`: messaging, SMS, e-mail, payments, source hosting, cloud drives...) | `flow/server/src/nodes/integrations/mod.rs` | same | High (real SMS or mail can be sent with the user's credential) | blocked in demo
- Database nodes (`db.*`: SQL, document, key-value stores) with a user host | `flow/server/src/nodes/db/` | same | High | blocked in demo
- IMAP/POP3 e-mail trigger (`trigger.email`) and SSE trigger (`trigger.sse`) | `flow/server/src/triggers/email.rs`, `triggers/sse.rs`, `runtime/email_trigger.rs`, `runtime/sse_trigger.rs` (node metadata in `nodes/triggers/email.rs`, `sse.rs`) | same | High | blocked in demo (listeners not started)
- `kubuno.mail.send` node (real mail through the mail module to any address) | `flow/server/src/nodes/kubuno/mod.rs` | same | Medium (harmless once mail is in demo mode) | kept in demo
- Credentials manager and `/credentials/test` (opens a raw TCP connection to the given host) | `flow/server/src/handlers/credentials.rs`, `services/credentials.rs` | `flow/web/src/CredentialsManager.tsx` | High | blocked in demo (create, update, test)
- Inbound public webhooks | `flow/server/src/handlers/webhooks.rs` | flow editor | Medium (inbound; `allow_public_webhooks=false`) | kept in demo
- Outside the demo: set an empty egress allow-list and `allow_public_webhooks=false`.

## drive (`drive/server`, `drive/web`)

- Import a file from a URL (follows up to 5 redirects; resolved addresses are checked against private, loopback, link-local and CGNAT ranges, every redirect hop is re-validated and the connection is pinned) | `drive/server/src/handlers/import_url.rs` (`POST /import-url`) | `drive/web/src/dialogs/ImportUrlModal.ts` | High | demo mode (403 `DEMO_DISABLED`) or `import_url_enabled=false`
- Remote storage connections (webdav, nextcloud, owncloud, sftp, ftp, smb, nfs, gdrive, dropbox): test, browse, read, write | `drive/server/src/handlers/remotes.rs`, `resolve.rs` (backed by the core mounts above) | `drive/web/src/dialogs/RemoteStoragePanel.tsx` (slot registered in `drive/web/src/entry.ts`) | High | demo mode (drive refuses `/remotes` writes and `/smb`; the core blocks the mounts too)
- Semantic-search embeddings posted to an endpoint | `drive/server/src/services/embeddings.rs` | none | Medium | off in demo mode; otherwise active only when `KUBUNO_EMBEDDINGS_URL` is set
- Demo flag: public `GET /drive/demo`; a small "Demo files" folder is seeded per user.

## forms (`forms/server`, `forms/web`)

Covered by demo mode (`forms/server/src/services/demo.rs`): the callback URL cannot be saved (403
`DEMO_DISABLED`), is never fired, and one fictional sample form with fake responses is created per user.

- Webhook called on every public response: any URL, fired by anonymous respondents | `forms/server/src/handlers/public.rs` (submit handler), `services/webhook.rs` (the inline call in `public.rs` was the live one; `services/webhook.rs` was unused until the guard was added) | `forms/web/src/FormSettingsTab.tsx` ("callback URL") | High | blocked in demo; outside the demo the target is now resolved, refused when internal, pinned and redirects are not followed (`services/net_guard.rs`)
- No e-mail or SMS sending found (`sendConfirmationEmail` is a stored setting that no server code reads).

## code (`code/server`, `code/web`)

Covered by demo mode (`code/server/src/services/demo.rs`): git clone and the extension marketplace
answer 403 `DEMO_DISABLED`; local git operations work; one fictional sample project is created per user.

- Git clone of a user-supplied https URL on project creation (libgit2 `Repository::clone`, so redirects are followed by the library; an administrator allow-list can narrow it) | `code/server/src/handlers/projects.rs` (`validate_git_remote`) | `code/web/src/CodeApp.tsx` | High | blocked in demo; outside the demo the host is now also resolved and refused when any address is internal (the library resolves again by itself, so the check narrows the window but cannot pin it); `allow_git_clone=false` still works
- Extension marketplace (Open VSX by default; installs third-party `.vsix` code) | `code/server/src/services/extensions.rs`, `handlers/extensions.rs` | `code/web/src/ExtensionsPanel.tsx` | Medium | blocked in demo (search and install); listing, toggling and removing stay available
- No git push, fetch or pull (confirmed: `services/git.rs` only has init, status, diff and commit).

## calendar (`calendar/server`, `calendar/web`)

- ICS / webcal subscription by URL (resolved-address guard, redirects re-checked, connection pinned; refused in demo mode) | `calendar/server/src/services/subscription_service.rs`, route `POST /calendars/subscribe` | `calendar/web/src/CalendarSubscribeModal.tsx`, `CalendarImportModal.tsx` | High | demo mode, or `allow_calendar_subscriptions=false` (enforced in `handlers/calendars.rs` and the sync worker in `main.rs`)
- Weather and geocoding (Open-Meteo) | `calendar/server/src/services/weather_service.rs`, `handlers/weather.rs` | `CalendarSettingsPage.tsx`, `CalendarSidebarBody.tsx` | Medium | demo mode refuses geocoding (free text); the forecast (coordinates only) stays open
- CalDAV: inbound server only. Invitation e-mails: published as events to the core.

## chat (`chat/server`, `chat/web`)

- Link preview (server fetches any http(s) URL, 3 redirects, 512 KB; resolved-address check with pinning and per-hop redirect check; no fetch at all in demo mode) | `chat/server/src/handlers/unfurl.rs` (`GET /unfurl?url=`) | `chat/web/src/LinkPreview.tsx` | High | demo mode, or `allow_link_previews=false` (default true)
- GIF search and fetch (GIPHY, restricted hosts) | `chat/server/src/handlers/gifs.rs` | `chat/web/src/ExpressionPanel.tsx` | Medium | demo mode (403), or leave `chat.giphy_api_key` empty (default)
- Call ICE servers (STUN/TURN with a minted credential) | `chat/server/src/handlers/config.rs`, `config/instance.rs` | `chat/web/src/ActiveCallWindow.tsx` | Medium | demo mode (none served), or leave `ice_*` empty (default)
- Conversations are end-to-end encrypted: no sample data can be seeded server side.

## media (`media/server`, `media/web`)

Covered by demo mode (`media/server/src/services/demo.rs`): the routes below answer 403 `DEMO_DISABLED`,
the metadata worker is not started, the built-in radio and TV catalogues are not seeded, and the
lyrics, Deezer and metadata services return nothing. No sample content is seeded (media is file based).
Outside the demo, the radio and IPTV proxies now resolve the host on every hop and pin the connection
(`services/net_guard.rs`; the earlier radio path had no guard at all and the IPTV guard was name based).

- Web radio: users add stations by URL and the server proxies the stream | `media/server/src/handlers/radio.rs` (`POST /radio/stations`, `GET /radio/stations/:id/stream`) | `media/web/src/pages/RadioPage.tsx` | High | blocked in demo
- IPTV channels by URL with an HLS proxy, including the open `GET /tv/proxy?u=` (previously followed redirects without re-checking them) | `media/server/src/handlers/tv.rs` (`POST /tv/channels`, stream and proxy routes) | `media/web/src/pages/TVPage.tsx` | High | blocked in demo
- Radio and IPTV discovery (radio-browser, iptv-org) and a built-in catalogue of about 100 stream URLs | `radio.rs`, `services/tv_catalog.rs`, `services/radio_catalog.rs` | same pages | Medium | blocked in demo (not seeded, discovery refused)
- Movie, show and music metadata (TMDB, OMDb, TVmaze, Wikidata, MusicBrainz, Cover Art Archive, Deezer, TheAudioDB) incl. a scrape of a public site, run by background workers and the identify/refresh routes (`/movies|shows|artists|albums/:id/identify|refresh-meta`, `/admin/enrich`); Deezer is also called from the artist and album cover handlers | `media/server/src/services/` (`tmdb.rs`, `omdb.rs`, `tvmaze.rs`, `musicbrainz.rs`, `covers.rs`, `deezer.rs`...), `handlers/identify.rs`, `handlers/albums.rs`, `handlers/artists.rs`, `workers/metadata.rs` | `media/web/src/IdentifyDialog.tsx` | Medium | blocked in demo
- Lyrics (LRCLIB, lyrics.ovh, ChartLyrics), from `GET /tracks/:id/lyrics` when the file has none | `media/server/src/services/lyrics.rs` | `media/web/src/components/listen/player/MusicPlayer.tsx` | Medium | off in demo (embedded lyrics still served)
- Trailer search (scrapes a video site) and an embedded player iframe | `media/server/src/handlers/movies.rs` | `media/web/src/TrailerPlayer.tsx` | Medium | search blocked in demo, trailer button disabled
- `POST /movies/:id/set-poster` stores a client-supplied URL that the browser loads (no server fetch) | `media/server/src/handlers/movies.rs` | n/a | Low | left as is

## books (`books/server`, `books/web`)

Covered by demo mode (`books/server/src/services/demo.rs`): the routes below answer 403 `DEMO_DISABLED` and
the services return nothing. No sample content is seeded (a book needs a library and files).
Outside the demo, cover downloads now resolve the host, re-check every redirect, pin the connection and cap the
size (`services/net_guard.rs`).

- Cover download from a client-supplied `cover_url` (plain GET, no host check, redirects followed, unbounded body) | `books/server/src/handlers/content.rs`, `services/providers.rs` (`POST /books/:id/apply-metadata`, `POST /series/:id/apply-metadata`) | `books/web/src/components/OnlineMetadataDialog.tsx`, `SeriesOnlineDialog.tsx` | High | blocked in demo
- Online metadata search and automatic refresh (Open Library, Google Books, Wikipedia: `GET /metadata/search`, `/metadata/series-search`, `POST /series/:id/refresh-metadata`, `/libraries/:id/refresh-series-metadata`, and the series enrichment run after every scan) | `providers.rs`, `services/scan.rs`, `workers/scheduler.rs` | same dialogs | Medium | blocked in demo
- Reads remote storage mounts through the core | `services/scan.rs` | n/a | Medium (core mounts are blocked in demo mode)
- No URL import of books exists (confirmed).

## assistant (`assistant/server`, `assistant/web`)

- AI provider endpoints and API keys (OpenAI, Anthropic, Google, Ollama, any base URL; `validate_base_url` accepts loopback and private hosts); prompts and conversations are sent to that third party | `assistant/server/src/services/{openai,anthropic,google,ollama,registry,endpoint}.rs`, `handlers/settings.rs` (admin guard) | `assistant/web/src/admin/AssistantAdminPanel.tsx` | Medium (admin only) | demo mode (`assistant/server/src/demo.rs`: provider settings refused, remote providers never built, local engine URL from deployment config only); also `allow_cloud_providers=false`. No stub provider: without a local engine the assistant does not answer
- MCP client (calls the core only) | `assistant/server/src/services/mcp_client.rs` | n/a | Low

## maps (`maps/server`, `maps/web`)

- Tile proxy, Nominatim geocoding, OSRM routing, Overpass POIs; URLs are administrator settings with public defaults | `maps/server/src/handlers/{tiles,geocode,routing,overpass}.rs`, `services/*_service.rs` | `maps/web/src/controls/MapsMapView.tsx`, `maps-app/MapsSearchBar.tsx`, `useNavigation.ts` | Medium
- Direct browser calls to public tile, imagery, weather and encyclopedia hosts (cannot be blocked server side) | `maps/web/src/services/mapsLayers.ts`, `geocoding.ts`, `mapOffline.ts`, `worlds.ts` | map layers | Medium | CSP `connect-src`/`img-src`
- GeoIP uses a local database (no outbound call).
- Demo mode: the flag is read and `GET /config` reports `demo`; nothing to refuse (no user-supplied URL); a sample collection of places is seeded per user.

## p2pnas (`p2pnas/server`, `p2pnas/web`)

- Add a peer by `ip:port` (outbound TCP handshake; admin only, `require_admin` route layer) | `p2pnas/server/crates/server/src/handlers/admin.rs` (`POST /admin/peers`) | `p2pnas/web/src/admin/P2pnasAdminPanel.tsx` | High
- Manifest restore from user-given peers | `p2pnas/server/crates/server/src/manifest_backup.rs`, `handlers/admin.rs` (`restore`) | admin panel (`POST /admin/manifest-backup/restore`, admin only) | High
- Shard placement, repair, rebalance to known peers; P2P listener on `p2p.host` (default `0.0.0.0`) | `handlers/files.rs`, `placement.rs`, `repair.rs`, `rebalance.rs`, `p2p.rs` | file upload | Medium | demo mode (repair, rebalance, manifest backup refused; P2P listener not started); otherwise keep the peers table empty
- mDNS LAN discovery (default on, trust on first use) and Kademlia DHT (default off) | `discovery/mdns.rs`, `discovery/dht.rs` | none | Low to Medium | demo mode (off), or `discovery.mdns=false`
- Demo mode (`p2pnas/server/crates/server/src/demo.rs`) refuses `POST /admin/peers`, `/admin/manifest-backup`, `/admin/repair`, `/admin/rebalance`, `/admin/restore`; not compiled on the build machine (nasm missing), pure logic unit-tested only.
- Country lookup for jurisdiction limits goes through the core.

## keestore (`keestore/server`, `keestore/web`)

- Password breach check (HaveIBeenPwned range API; only a 5-character hash prefix leaves; endpoint is an administrator setting) | `keestore/server/src/handlers/hibp.rs`, `services/hibp_service.rs` | `keestore/web/src/KeeStorePage.tsx` | Medium | demo mode (`keestore/server/src/demo.rs`, 403), or `enable_hibp=false`. Vault is encrypted: nothing seeded

## office (`office/server`, `office/web`)

- Monaco editor assets loaded from a public CDN by the browser | `office/web/src/monacoSetup.ts` | script editor | Medium | bundle the editor locally (not done)
- Custom font from a third-party URL | `office/server/src/handlers/fonts.rs` (`POST /fonts`) | `office/web/src/OfficeFontsSettings.tsx` | Medium | refused in demo mode (`office/server/src/services/demo.rs`); the browser still loads Google Fonts stylesheets
- Script engine: `Http.get/post` are declared but stubbed (return `null`); `fetch` and `XMLHttpRequest` are blocked in the sandbox | `office/server/src/script/` | n/a | Low
- Webhook triggers are inbound only (`script/handlers/triggers.rs`).

## stt (`stt/server`)

- Whisper model download from a fixed host (administrator route `POST /admin/models/download`; the caller only picks a catalogue entry) | `stt/server/src/main.rs`, `stt/server/src/catalog.rs` | `core/web/src/admin/views/SpeechToTextPanel.ts` (admin) | Medium | demo mode (403); otherwise pre-install models, restrict admin. Admin panel lives in `core/web` and does not yet read `demo` from `GET /status` (not compiled here: libclang missing)

## No external connection found

- app: HTTP calls only to the core (`app/server/src/main.rs`, `config/instance.rs`). The editor can embed YouTube, Vimeo and maps iframes and the runtime fetches user URLs in the browser (`web/src/elements/widgets.tsx`, `runtime/pdf.ts`); not filtered in demo.
- notes: core only (`notes/server/src/{config/instance,events/mod,services/usage}.rs`, reminder worker). Demo: a sample notebook is seeded.
- paintsharp: core and the files client only; uploads only, no URL import; no demo seed.
- photos: core only (`photos/server/src/{config/instance,events/mod,services/usage}.rs`); no reverse geocoding, map tiles or URL import. Demo: a generated sample album is seeded.
- contacts: CardDAV is inbound only; import and export are file uploads and downloads. Demo: fictional contacts on example.com/example.org are seeded.
- forum: core only; RSS/Atom feeds are served, never fetched; no link preview. Demo: sample topics seeded.
- tasks: CalDAV and ICS are inbound only (`tasks/server/src/handlers/caldav/mod.rs`, `import_export.rs`); no webhooks or OAuth. Demo: sample tasks seeded.
- wiki: core and the files module only; no URL import or embeds fetched server side. Demo: a sample wiki is seeded.

## Cross-cutting notes

- Several URL guards (`code`, `media/tv`; calendar, chat and drive now check the resolved address, re-check redirects and pin the connection) check the host
  **name** or a literal IP, not the resolved address, so DNS rebinding or a public name
  pointing at a private address bypasses them. The egress firewall closes that hole for
  the demo; `flow/server/src/runtime/net_guard.rs` and
  `core/server/src/network/outbound.rs` (resolve then pin) are the reference
  implementation to port.
- Outbound requests to the public internet on 80/443 stay possible from any module
  that is not in demo mode. Treat the firewall as a floor, not as a substitute for
  per-module demo handling of the High entries above (forms webhook, media radio and
  IPTV proxies, books cover download, drive import and remote storage, flow nodes, code
  git clone, calendar subscriptions, chat link previews).
