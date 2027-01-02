# Changelog

---

❤️ **Support this project:** If you find this add-on useful, please consider supporting its development:
- [GitHub Sponsors](https://github.com/sponsors/Riza-Aslan)
- [PayPal](https://www.paypal.com/paypalme/rizaaslan)

---

## 6.4.0 (2027-01-01)
### Features

* **api:** read and save the dashboard widget order ([b23a7b8](https://github.com/ellite/Wallos/commit/b23a7b82a4f0cb92d48a1981bfde14e124d58233))


### Bug Fixes

* **api:** let a Bearer header count only when the request has no key of its own ([a3d7739](https://github.com/ellite/Wallos/commit/a3d773982c722a11df6549cdd8fcb1a2344e7b44))
* **dashboard:** compact the widget editor's button and toggles and let it fill the page ([423d9e5](https://github.com/ellite/Wallos/commit/423d9e52513de3379b35f15d07ad09e7d0b9cdd3))
* **dashboard:** translate the widget editor and number its migration after the security fix ([965da52](https://github.com/ellite/Wallos/commit/965da52b801d2374b48e7970afd1ec93e15bf914))
* nothing is still due before a subscription's start date ([b285855](https://github.com/ellite/Wallos/commit/b2858553934ccf1e3a51b6ced9528e5aaee6f2de))


### Also in this release

* **Dashboard:** reorder and hide widgets ([#1389](https://github.com/ellite/Wallos/pull/1389)) by @uniskela
* **Notifications:** settings that rely on the instance's Telegram, ntfy, Gotify or Pushover configuration can be saved ([#1388](https://github.com/ellite/Wallos/pull/1388), fixes [#1374](https://github.com/ellite/Wallos/issues/1374)) by @Saksham576
* **API:** the API key can be sent in the `X-API-Key` or `Authorization: Bearer` header ([#1387](https://github.com/ellite/Wallos/pull/1387), closes [#1379](https://github.com/ellite/Wallos/issues/1379)) by @Saksham576
* **Costs:** payments before a subscription's start date are no longer counted ([#1390](https://github.com/ellite/Wallos/pull/1390)) by @rawsun007
* **Subscriptions:** new subscriptions use your local date ([#1392](https://github.com/ellite/Wallos/pull/1392)) by @HaseebUllahButt
* **Calendar:** the export link keeps working after changing the month ([#1395](https://github.com/ellite/Wallos/pull/1395)) by @HaseebUllahButt

### ⚠️ If you use Pushover on an instance with more than one account

Saving Pushover settings used to overwrite the Pushover settings of **every** account. This is fixed, but values already overwritten cannot be restored: each user should check their Pushover settings and enter their keys again.

## 6.3.4 (2027-01-01)
### Bug Fixes

* **security:** link single sign-on to an existing account only after its password (reported by MAYASEVEN Netwalker) ([f1ea463](https://github.com/ellite/Wallos/commit/f1ea463f53fffe6fc337e3dcf48d61400d194f44))
* **security:** never run scripts from the cron pages and escape what they print (GHSA-q6f3-m4gp-5q4q, reported by tuananh1704) ([0e2bd5e](https://github.com/ellite/Wallos/commit/0e2bd5ea502ec82e47e6e08a353fa9d5e3a6ad01))

### After updating

* **Using single sign-on?** An account that already exists in Wallos is now linked only after its own password (and two-factor code, if enabled) has been entered, so its owner is asked for it once, on their first SSO sign-in. Accounts created by SSO are not affected.
* If password sign-in is switched off and someone has forgotten their Wallos password, turn it back on so they can reset it.
* The update does not undo links made before it. Anyone who sees an unfamiliar username after signing in over SSO should tell their administrator.

## 6.3.3 (2027-01-01)
### Bug Fixes

* **security:** keep login failures apart for usernames that differ only in case ([e8a04f3](https://github.com/ellite/Wallos/commit/e8a04f329d718fa5d5c7a9245eebb38f42545cf7))

## 6.3.2 (2027-01-01)
### Bug Fixes

* **security:** give every uploaded picture a unique name so one account cannot overwrite another's (reported by Chester Lin) ([2a89473](https://github.com/ellite/Wallos/commit/2a894734bd080a943f3e830c43f3cee61638c37d))

## 6.3.1 (2027-01-01)
### Bug Fixes

* **security:** stop serving the database directory, including SQLite's journal (GHSA-xm63-h555-wm8r, reported by skybleak333) ([98ab068](https://github.com/ellite/Wallos/commit/98ab06893695f2b08816ce48ce506aef62315ec2))
* **security:** store only a digest of stay-logged-in tokens and end the ones stored readable ([16064d5](https://github.com/ellite/Wallos/commit/16064d548b6af9a9bfa4266de3afbea059202cb4))

### Update now

Wallos 6.3.0 and older could serve the database journal, which allowed taking over accounts.

* **Running your own NGINX?** Updating does not change your configuration. Add the `location` rules for `/db/` and database files from [`nginx.default.conf`](https://github.com/ellite/Wallos/blob/v6.3.1/nginx.default.conf).
* Everyone using "Stay logged in" has to sign in again.
* If people you do not trust could reach your instance, regenerate API keys and change passwords, including the mail and notification credentials stored in Wallos.

## 6.3.0 (2026-12-31)
### Features

* **dashboard:** add an option to convert the prices to the main currency ([550aed2](https://github.com/ellite/Wallos/commit/550aed2ea246df85c88290a00ccc4030e11a531f)), closes [#1142](https://github.com/ellite/Wallos/issues/1142)
* include the server URL in single subscription calendar exports too ([88c2a12](https://github.com/ellite/Wallos/commit/88c2a1263ad1e9af5b61868bd41faa3c479bd8dc))
* show the amount still due this calendar month on the dashboard ([#1362](https://github.com/ellite/Wallos/issues/1362), by davidcelekli) ([39c6d20](https://github.com/ellite/Wallos/commit/39c6d20a28685e6218cd538bfd36e9036bf928e9))


### Bug Fixes

* **ai:** treat one-time purchases as lifetime in on-demand recommendations ([164073c](https://github.com/ellite/Wallos/commit/164073cd6b496d6b50aa5cee0679e7021aad2342))
* apply the category total rule to folder cards ([29d75e0](https://github.com/ellite/Wallos/commit/29d75e00c9d91bae30f5dd8b79bb0288a14dfaba))
* **ci:** refresh the image's system packages daily instead of reusing a cached layer ([842f824](https://github.com/ellite/Wallos/commit/842f82419ffaf988186594bf7d5e4f76505bdd22))
* **i18n:** add the current password and login limit strings to the other languages ([16c298c](https://github.com/ellite/Wallos/commit/16c298ce47be51a05bacc9a37f87d92ddf3b8c4b))
* keep a price in its own currency when there is no exchange rate to convert it ([de634ff](https://github.com/ellite/Wallos/commit/de634ffdce15d93245317c7326912efe802f510e))
* leave a category total off when its currencies cannot be converted ([2b2fbd8](https://github.com/ellite/Wallos/commit/2b2fbd8121a40815be5cf05aeee5d68bde65fdad))
* **notifications:** report a refused notification as failed, not sent ([98538bb](https://github.com/ellite/Wallos/commit/98538bbc9a2ea1322dcaf13ebb4408ee0b52738c))
* rewrite account names that were stored escaped twice ([2cc34d2](https://github.com/ellite/Wallos/commit/2cc34d23d9fb12d709ff458a9e6eec0c6522ed1b))
* **settings:** keep the convert prices setting usable with keyless providers ([a1c8691](https://github.com/ellite/Wallos/commit/a1c8691001e6c87b51c5071f52ccd93ce9737b15))
* stop escaping stored names twice on the settings, profile, admin and dashboard pages ([a00ab63](https://github.com/ellite/Wallos/commit/a00ab63cefe1b30fda5ac47b3f45c9d895b3ebef))
* translate the dashboard price conversion setting ([069e357](https://github.com/ellite/Wallos/commit/069e3571212285b30b43cf962b95a3d1f8d4d0d4))
* use one amount due rule everywhere, counting one-time purchases and leaving out paid payments ([8c8f8bf](https://github.com/ellite/Wallos/commit/8c8f8bfd99261936d713f46e0dff4b362a4cdfb7))

## 6.2.1 (2026-12-25)
### Bug Fixes

* keep the account id in the cancellation cron so later channels are checked against the right user ([f49ac09](https://github.com/ellite/Wallos/commit/f49ac092a017982be5c0b3ba248acbd92b29f8c3))
* **security:** apply the standard-user internal address setting to SMTP servers ([3ed06dd](https://github.com/ellite/Wallos/commit/3ed06ddc32133edf0b81457afaf7e166d0ac8e0a))
* **security:** connect to the validated address for user SMTP servers to stop DNS rebinding ([c768165](https://github.com/ellite/Wallos/commit/c768165791e04a7fdf8415cf821d6fc48cfcf0c0))
* **security:** enforce session identity check in cronjobs validate.php ([2ac5f26](https://github.com/ellite/Wallos/commit/2ac5f263ce22242ea3227f2d7b64b6ccb5020cc6))
* **security:** expire remember-me tokens and require current password for sensitive account actions ([16311aa](https://github.com/ellite/Wallos/commit/16311aab78e8e049b739baf9267974f8ae440cc4))
* **security:** prevent SSRF bypass when outbound HTTP proxy is configured ([f684fd1](https://github.com/ellite/Wallos/commit/f684fd15cb6b8cf4421969e85bbfbb284f3d0a72))
* **security:** refuse webhook hosts that curl would decode into a different name ([754c822](https://github.com/ellite/Wallos/commit/754c8223a09e7c90d85fe28f9b74f0a6e37bd66c))

## 6.2.0 (2026-12-16)
### Features

* api/users/register.php, no_users in login options, and registration shared by the page and the endpoint ([0f40dbc](https://github.com/ellite/Wallos/commit/0f40dbc3d04bb63aea56cdd5d7044c7e526324fc))


### Bug Fixes

* **ui:** keep list view columns aligned when a subscription has no payment method ([0db9201](https://github.com/ellite/Wallos/commit/0db9201918d103550aa3e81b13389a25d2741578))

## 6.1.1 (2026-12-13)
### Bug Fixes

* **api:** refuse in Demo Mode what the web pages refuse and what would lock out or wipe a public demo ([5f1a7b9](https://github.com/ellite/Wallos/commit/5f1a7b94a807767748fb627e9a49fd96df617b46))

## 6.1.0 (2026-12-09)
### Features

* new accounts start with logo backgrounds removed and a logo version for each theme ([3a6fe9e](https://github.com/ellite/Wallos/commit/3a6fe9e262f2abd9aeda0ebc06e74e260de7bb38))


### Bug Fixes

* **api:** offer registration on a server without users so the app can set it up ([3a6fe9e](https://github.com/ellite/Wallos/commit/3a6fe9e262f2abd9aeda0ebc06e74e260de7bb38))
* report a payment method icon that could not be written instead of saving a missing file ([#930](https://github.com/ellite/Wallos/issues/930)) ([3a6fe9e](https://github.com/ellite/Wallos/commit/3a6fe9e262f2abd9aeda0ebc06e74e260de7bb38))
* send every outbound request through the configured proxy, not only rates and logos ([#1338](https://github.com/ellite/Wallos/issues/1338)) ([3a6fe9e](https://github.com/ellite/Wallos/commit/3a6fe9e262f2abd9aeda0ebc06e74e260de7bb38))

## 6.0.1 (2026-12-09)
### Bug Fixes

* run each scheduled job once in the Docker image ([#1341](https://github.com/ellite/Wallos/issues/1341), [#1346](https://github.com/ellite/Wallos/issues/1346)) ([#1351](https://github.com/ellite/Wallos/issues/1351)) ([48e5c32](https://github.com/ellite/Wallos/commit/48e5c320ba1c028da0ff91b1b2808b966abf8745))

## 6.0.0 (2026-12-09)
### ⚠ BREAKING CHANGES

* importing data replaces what the account has, with a warning first

### Features

* add data export and import to the profile page ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** account deletion, new API key, calendar token, usage figures, database backup and restore, and which login links to show ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** add AI provider and recommendation endpoints ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** add endpoints to save and test notification settings ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** add folder, clone, renew, unmark paid and bulk edit endpoints ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** add payment method sorting and logo search endpoints ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** add per-user data export and import ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** add profile, avatar and password endpoints ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** add two-factor authentication endpoint ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** add user management endpoints ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** allow removing a logo and exporting without images ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** carry the recorded cost history in the data export, and convert old points in the trend graph ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** cover the rest of the admin page, keep masked secrets and leave environment settings alone ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** include budgets in data export and import ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** let the settings endpoint drop custom colors ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** reorder categories ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** sign in with username, password and two-factor code to get the API key ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** sign the mobile app in through the browser, single sign-on included ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** switch a notification channel or change AI settings without sending stored secrets again ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* importing data replaces what the account has, with a warning first ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))


### Bug Fixes

* **api:** accept an empty payment method when adding a subscription ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** keep the budget period when only some fields are sent, and cover all period settings ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** make the web logo search work and let each source and the Google key state be asked for ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** never authenticate with a third-party key field ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **api:** word the password refusal for the person who reads it ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* count payments due on the 1st of next month in the cost forecast ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* **i18n:** missing accents in the Portuguese texts ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* keep an environment-managed OIDC client secret out of the admin page ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* keep the billing day of month-end subscriptions through short months ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* keep the themed logo variant when cloning a subscription ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* leave a logo with colour on its own backing alone instead of inverting the backing ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* measure billing progress and paid status by calendar periods instead of 30-day months ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* picking a category deselects "No category" ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* refresh only the account's own currencies when the main currency changes ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* refuse a duplicate username when the administrator adds a user ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* restate exchange rates when the main currency changes, and add an API endpoint to refresh them ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))
* stop a subscription being chosen as its own replacement ([2f13013](https://github.com/ellite/Wallos/commit/2f1301326c58dfe63635ced6077ad4205279aec4))

## 5.13.1 (2026-12-04)
### Bug Fixes

* **security:** centralize logo URL fetching and normalize scheme when pinning port to prevent SSRF bypass ([77e9813](https://github.com/ellite/Wallos/commit/77e981386a53a28ba359a9bce1f9df92f145e554))
* **security:** check ownership of the edited subscription before rewriting its payer and category links ([77e9813](https://github.com/ellite/Wallos/commit/77e981386a53a28ba359a9bce1f9df92f145e554))
* **security:** end other signed-in sessions when the password is changed or reset ([77e9813](https://github.com/ellite/Wallos/commit/77e981386a53a28ba359a9bce1f9df92f145e554))
* **security:** escape currency symbol in iCal exports to prevent CRLF injection ([77e9813](https://github.com/ellite/Wallos/commit/77e981386a53a28ba359a9bce1f9df92f145e554))
* **security:** escape OIDC-provided usernames at storage and on cron and header output ([77e9813](https://github.com/ellite/Wallos/commit/77e981386a53a28ba359a9bce1f9df92f145e554))
* **security:** invalidate stale sessions of deleted accounts and stop reusing user ids ([77e9813](https://github.com/ellite/Wallos/commit/77e981386a53a28ba359a9bce1f9df92f145e554))
* **security:** use a calendar-only token in the iCal export URL instead of the API key ([77e9813](https://github.com/ellite/Wallos/commit/77e981386a53a28ba359a9bce1f9df92f145e554))

## 5.13.0 (2026-11-29)
### Features

* **i18n:** add Hindi (hi) translation ([#1335](https://github.com/ellite/Wallos/issues/1335)) ([b406f22](https://github.com/ellite/Wallos/commit/b406f22598407f994ab901eee7a2aa7e11f924b3))

## 5.12.0 (2026-11-29)
### Features

* support multiple saved AI providers with an active provider selector ([cde0ce3](https://github.com/ellite/Wallos/commit/cde0ce367e72c2418d5aba081eded8ae6c964d47))


### Bug Fixes

* accept one-time purchases when creating and editing through the API ([#1326](https://github.com/ellite/Wallos/issues/1326)) ([15d9770](https://github.com/ellite/Wallos/commit/15d97705e5dd8703566b87eb00bf1dbcf78baf96))
* allow slow local AI recommendations to finish ([15d9770](https://github.com/ellite/Wallos/commit/15d97705e5dd8703566b87eb00bf1dbcf78baf96))
* exclude extension and cross-origin requests from service worker caching ([#1322](https://github.com/ellite/Wallos/issues/1322)) ([15d9770](https://github.com/ellite/Wallos/commit/15d97705e5dd8703566b87eb00bf1dbcf78baf96))
* handle local password recovery for OIDC-created accounts ([cde0ce3](https://github.com/ellite/Wallos/commit/cde0ce367e72c2418d5aba081eded8ae6c964d47))
* honor disabled SMTP encryption in every email job ([#956](https://github.com/ellite/Wallos/issues/956)) ([15d9770](https://github.com/ellite/Wallos/commit/15d97705e5dd8703566b87eb00bf1dbcf78baf96))
* make migrations atomic and finish schema setup before serving requests ([#921](https://github.com/ellite/Wallos/issues/921)) ([15d9770](https://github.com/ellite/Wallos/commit/15d97705e5dd8703566b87eb00bf1dbcf78baf96))
* prevent currency provider notes from collapsing on mobile ([cde0ce3](https://github.com/ellite/Wallos/commit/cde0ce367e72c2418d5aba081eded8ae6c964d47))
* release session locks during remote logo searches ([#1096](https://github.com/ellite/Wallos/issues/1096)) ([15d9770](https://github.com/ellite/Wallos/commit/15d97705e5dd8703566b87eb00bf1dbcf78baf96))
* require patched NGINX in container builds ([#1320](https://github.com/ellite/Wallos/issues/1320)) ([15d9770](https://github.com/ellite/Wallos/commit/15d97705e5dd8703566b87eb00bf1dbcf78baf96))
* restore scheduled notification jobs at startup ([#958](https://github.com/ellite/Wallos/issues/958)) ([15d9770](https://github.com/ellite/Wallos/commit/15d97705e5dd8703566b87eb00bf1dbcf78baf96))
* scale price distribution bins to subscription amounts ([#1242](https://github.com/ellite/Wallos/issues/1242)) ([15d9770](https://github.com/ellite/Wallos/commit/15d97705e5dd8703566b87eb00bf1dbcf78baf96))
* support outbound proxies for currency providers and logo catalogues ([#1327](https://github.com/ellite/Wallos/issues/1327)) ([15d9770](https://github.com/ellite/Wallos/commit/15d97705e5dd8703566b87eb00bf1dbcf78baf96))
* support paid actions on dashboard and calendar popups ([#1310](https://github.com/ellite/Wallos/issues/1310)) ([15d9770](https://github.com/ellite/Wallos/commit/15d97705e5dd8703566b87eb00bf1dbcf78baf96))

## 5.11.3 (2026-11-20)
### Bug Fixes

* **security:** deny access to the database and temp folders on Apache ([b421041](https://github.com/ellite/Wallos/commit/b42104177bdbecda84d31c2d4e4b5a0f54218a5f))
* **security:** fill managed SMTP fields in the test email only for the admin ([b421041](https://github.com/ellite/Wallos/commit/b42104177bdbecda84d31c2d4e4b5a0f54218a5f))
* **security:** re-validate every redirect hop in the logo and payment searches ([b421041](https://github.com/ellite/Wallos/commit/b42104177bdbecda84d31c2d4e4b5a0f54218a5f))
* **security:** require a login for the logo and payment search endpoints ([b421041](https://github.com/ellite/Wallos/commit/b42104177bdbecda84d31c2d4e4b5a0f54218a5f))
* **security:** require the current password to change the account password ([b421041](https://github.com/ellite/Wallos/commit/b42104177bdbecda84d31c2d4e4b5a0f54218a5f))
* **security:** revoke remember-me logins when the password changes or is reset ([b421041](https://github.com/ellite/Wallos/commit/b42104177bdbecda84d31c2d4e4b5a0f54218a5f))
* **security:** throttle failed password logins ([b421041](https://github.com/ellite/Wallos/commit/b42104177bdbecda84d31c2d4e4b5a0f54218a5f))

## 5.11.2 (2026-11-18)
### Bug Fixes

* validate subscription frequency and harden payment loops against infinite execution ([1c470f8](https://github.com/ellite/Wallos/commit/1c470f8c99648fd4633e94108ceae268dddc5a76))

## 5.11.1 (2026-11-07)
### Bug Fixes

* escape folder names on output and let the Telegram test use the instance bot ([259b12e](https://github.com/ellite/Wallos/commit/259b12e862f20f2253cedbfa73bbacc7ed5b6b14))

## 5.11.0 (2026-11-07)
### Features

* add mark/unmark paid buttons to subscriptions ([#1139](https://github.com/ellite/Wallos/issues/1139), thanks @NodeJSmith) ([e9c9141](https://github.com/ellite/Wallos/commit/e9c91411130b1903de9f1a224b563e4ce0d3fe08))
* colored folders to group subscriptions ([#1156](https://github.com/ellite/Wallos/issues/1156), thanks @Itaromi) ([591112b](https://github.com/ellite/Wallos/commit/591112b505630943419b39b98335f11ae5d30321))
* **currency:** add allratestoday.com as a second exchange-rate provider ([#1291](https://github.com/ellite/Wallos/issues/1291), thanks [@cahthuranag](https://github.com/cahthuranag)) ([cc58669](https://github.com/ellite/Wallos/commit/cc58669f1b15b22cd3dfe7db9d7607244208e77e))
* **notifications:** one Gotify server for the installation, tokens stay personal ([#1234](https://github.com/ellite/Wallos/issues/1234), thanks [@thorstenhornung1](https://github.com/thorstenhornung1)) ([9975646](https://github.com/ellite/Wallos/commit/99756465c8cc023c2aaaaf7920005f9ac713253d))
* **notifications:** one ntfy server for the installation, topics stay personal ([#1233](https://github.com/ellite/Wallos/issues/1233), thanks [@thorstenhornung1](https://github.com/thorstenhornung1)) ([fcfd3a0](https://github.com/ellite/Wallos/commit/fcfd3a03c811a7031ab3776f4a536defb6e6ff73))
* **notifications:** one Pushover application for the installation, user keys stay personal ([#1235](https://github.com/ellite/Wallos/issues/1235), thanks [@thorstenhornung1](https://github.com/thorstenhornung1)) ([7f9aed8](https://github.com/ellite/Wallos/commit/7f9aed818ff62d74cfd43f0d02b563fb831b6ff7))
* **notifications:** one Telegram bot for the installation, chat ids stay personal ([#1232](https://github.com/ellite/Wallos/issues/1232), thanks [@thorstenhornung1](https://github.com/thorstenhornung1)) ([f17b36e](https://github.com/ellite/Wallos/commit/f17b36ebe195d682af68ae839d2d995b6ee8be7b))
* scope statistics and calendar to the user's pay period ([#1213](https://github.com/ellite/Wallos/issues/1213), thanks [@gwpreston](https://github.com/gwpreston)) ([89a0347](https://github.com/ellite/Wallos/commit/89a034774789a5775287551c4087cacc2a7aac8c))


### Bug Fixes

* add all missing translation keys ([aafe406](https://github.com/ellite/Wallos/commit/aafe4068f580f384351c23a7ec612afc8774a901))
* add missing translation keys for the instance Gotify server ([c53c49b](https://github.com/ellite/Wallos/commit/c53c49b58a467ee2cb84e7787e4540c76644ddd3))
* add missing translation keys for the instance ntfy server ([85f37fd](https://github.com/ellite/Wallos/commit/85f37fd2281765064bf8160dbd0392ef442faa68))
* add missing translation keys for the instance Pushover application ([38f75ca](https://github.com/ellite/Wallos/commit/38f75cac201845c3c9ff62510123e220b588c774))
* add missing translation keys for the pay period and the instance Telegram bot ([cb2011b](https://github.com/ellite/Wallos/commit/cb2011befa57d2f22e0829bdb38b953e87f6cb95))
* add missing translation keys for the renewal notifications ([df57429](https://github.com/ellite/Wallos/commit/df574290de1f35aa203b3e8ced8508fa0b5a679e))
* add the missing delete and backup messages and fix the api_key_saved typo ([1fa38f0](https://github.com/ellite/Wallos/commit/1fa38f00e2e5b3f1e1e781d0497748fcdbed26b7))
* **admin:** group the instance notification settings in an accordion ([10f7993](https://github.com/ellite/Wallos/commit/10f7993d64ec0213c9d31c5e5b967e4a87f30167))
* continue notifications after SMTP exceptions ([#1281](https://github.com/ellite/Wallos/issues/1281), thanks [@rmtshnik](https://github.com/rmtshnik)) ([e7a4e1a](https://github.com/ellite/Wallos/commit/e7a4e1afedb70b44e7beaa753935afd773b9ad4d))
* count whole payments in amount due this month ([#1285](https://github.com/ellite/Wallos/issues/1285), thanks [@ganeshmshetty](https://github.com/ganeshmshetty)) ([9ceeb32](https://github.com/ellite/Wallos/commit/9ceeb329078fb89f16dc1f02c85c89b4487ac347))
* create the database when the file exists but has no tables ([#1302](https://github.com/ellite/Wallos/issues/1302)) ([3cfe578](https://github.com/ellite/Wallos/commit/3cfe578885a663c88f8d7186b6e8495d66299820))
* **folders:** delete a user's folders together with the account ([7b8f29e](https://github.com/ellite/Wallos/commit/7b8f29eebb57de9c24e525ef6bcd59081647e8b1))
* **folders:** keep folder cards in step with AJAX list refresh ([e62a047](https://github.com/ellite/Wallos/commit/e62a04720921879ba6b1d906bf4b70d6e304543c))
* **folders:** show full folder totals on page load too ([41b1a77](https://github.com/ellite/Wallos/commit/41b1a77f52e3215a130480c19cb57078cbff4bb9))
* **notifications:** translate renewal notifications into each user's language ([#1280](https://github.com/ellite/Wallos/issues/1280), thanks @Hellraiser28) ([0012e3a](https://github.com/ellite/Wallos/commit/0012e3a75800c056edc72f2d6261e32a6d250732))
* **notifications:** translate the cancellation notifications and the remaining titles ([3a56787](https://github.com/ellite/Wallos/commit/3a5678700f05b438ede15fe6c260585ef735794c))
* **paid:** drop mark-as-paid from the flipped card, fix the swipe width and restyle the swipe button ([5e9bb76](https://github.com/ellite/Wallos/commit/5e9bb7642a6281c92d26378d0c94d2ffc50568fa))
* **paid:** show the paid state and actions when the list refreshes through AJAX ([34b4106](https://github.com/ellite/Wallos/commit/34b4106b331ac82da147c5c6a82c991e77800e5b))
* **paid:** use an outline icon for the swipe paid button ([62c93c5](https://github.com/ellite/Wallos/commit/62c93c5132cd06fd46ae4554ccbe4a7698753ce6))
* **pwa:** don't pair a newer page with the old worker's cached assets ([#1279](https://github.com/ellite/Wallos/issues/1279), thanks [@iamvicliu](https://github.com/iamvicliu)) ([af86e18](https://github.com/ellite/Wallos/commit/af86e18cced5df590e04b1707d5fa76d04d3956e))
* **ui:** remove the green and red hover effects from the subscription dropdown ([a449fe3](https://github.com/ellite/Wallos/commit/a449fe3691299cecbd96ba20f7186fa9a46ee619))

## 5.10.4 (2026-11-01)
### Bug Fixes

* missing _ for save_user.php in profile.php  ([e0f2d1d](https://github.com/ellite/Wallos/commit/e0f2d1d05e9e7e919f13fba22a34d36174f26fa9))
* **ui:** stop plain-text taps from opening Chrome's Touch to Search ([#1298](https://github.com/ellite/Wallos/issues/1298)) ([e0f2d1d](https://github.com/ellite/Wallos/commit/e0f2d1d05e9e7e919f13fba22a34d36174f26fa9))
* **vuln:** stored XSS in statistics page names and chart legend ([#1298](https://github.com/ellite/Wallos/issues/1298)) ([e0f2d1d](https://github.com/ellite/Wallos/commit/e0f2d1d05e9e7e919f13fba22a34d36174f26fa9))
* **vuln:** stored XSS in subscriptions list names, headings and filter menus ([#1298](https://github.com/ellite/Wallos/issues/1298)) ([e0f2d1d](https://github.com/ellite/Wallos/commit/e0f2d1d05e9e7e919f13fba22a34d36174f26fa9))

## 5.10.3 (2026-10-31)
### Bug Fixes

* **vuln:** stored XSS in admin context via unescaped push-service response in sendnotifications.php ([#1295](https://github.com/ellite/Wallos/issues/1295)) ([693d867](https://github.com/ellite/Wallos/commit/693d8676f3e5b0c85e120fc5958ccb82f37ee89c))

## 5.10.2 (2026-10-23)
### Bug Fixes

* **docker:** fall back to IPv4-only nginx when IPv6 is unavailable ([#1287](https://github.com/ellite/Wallos/issues/1287)) ([a41bae7](https://github.com/ellite/Wallos/commit/a41bae7acdeed1a42f67df1ea9b9e7a982da00e2))

## 5.10.1 (2026-10-21)
### Bug Fixes

* **docker:** rebuild on php 8.3.36 to pick up the security release (CVE-2026-109618, CVE-2026-109619) ([a540a9e](https://github.com/ellite/Wallos/commit/a540a9e3146cdf689d88e2e5b2d2f8acbb1e064f))
* **docker:** rebuild on php 8.3.36 to pick up the security release (CVE-2026-109618, CVE-2026-109619) ([9e560ed](https://github.com/ellite/Wallos/commit/9e560ed091035b9524aca28e4e6026b2a1bac8f9))

## 5.10.0 (2026-10-17)
### Features

* **bulk:** bulk actions on the subscriptions page: select subscriptions, then enable or disable notifications, set the notification timing, category or payment method, or delete them ([#1271](https://github.com/ellite/Wallos/pull/1271)) - thanks @iamvicliu
* **bulk:** polish the bulk toolbar and keep Apply disabled until it has something to apply ([29b5b5d](https://github.com/ellite/Wallos/commit/29b5b5d2a1e62ab97fbef0c817bf60e8e7037e55))
* **calendar:** show the renewal type and the price in calendar entries ([#1270](https://github.com/ellite/Wallos/pull/1270)) - thanks @iamvicliu
* **i18n:** an account that changes its language takes its default category and payment method names with it ([#1231](https://github.com/ellite/Wallos/pull/1231)) - thanks @thorstenhornung1


### Bug Fixes

* **bulk:** keep payer and category rows in step with bulk delete and set-category ([b3a4d98](https://github.com/ellite/Wallos/commit/b3a4d9879848e7d430d9f700fc2b8ec824dbab7c))
* **i18n:** rename default names when switching between any two languages ([b3acdc0](https://github.com/ellite/Wallos/commit/b3acdc0672aea5fa73a960c2f6617ef68065812b))
* **subscriptions:** align the subscription columns using a grid layout, so long amounts no longer push the billing cycle and date out of line ([#1149](https://github.com/ellite/Wallos/issues/1149), [#1249](https://github.com/ellite/Wallos/pull/1249)) - thanks @reuvab
* **details:** use a valid locale in the subscription details popup, so prices show correctly for zh_cn, zh_tw, pt_br and sr_lat ([#1265](https://github.com/ellite/Wallos/pull/1265)) - thanks @iamvicliu
* **api:** a refused endpoint request answers with an HTTP error status instead of 200 ([#1238](https://github.com/ellite/Wallos/pull/1238)) - thanks @thorstenhornung1

## 5.9.0 (2026-10-17)
### Features

* **subscriptions:** allow several categories per subscription ([d750eac](https://github.com/ellite/Wallos/commit/d750eacc6b6bb80bc25d365cd378671589d25ffb))
* **subscriptions:** allow several payers per subscription ([faa0226](https://github.com/ellite/Wallos/commit/faa0226801ca6fc85326efa212c33c8f19525798))
* **subscriptions:** show card actions as a 2x2 grid ([a224dd2](https://github.com/ellite/Wallos/commit/a224dd2b2dc332673c3043aeb1095a364e8a4302))


### Bug Fixes

* **pwa:** rename the static cache when a script or stylesheet changes ([1d37f89](https://github.com/ellite/Wallos/commit/1d37f898d458c97dee70c09767588a58e715af5b))
* **stats:** drop point labels and dates from the cost trend graph ([3a1da1c](https://github.com/ellite/Wallos/commit/3a1da1c00677766201588cae7baa247b112a1934))

## 5.8.4 (2026-10-17)
### Bug Fixes

* **i18n:** complete Arabic translation and plural "days before" label ([#1266](https://github.com/ellite/Wallos/issues/1266)) ([ff78a22](https://github.com/ellite/Wallos/commit/ff78a22b994b826bf4e5d2dcd7c5bd9322cd1e02)) - thanks @salehnemari-max
* **notifications:** a custom webhook/ntfy header value can no longer end the notification run ([#1228](https://github.com/ellite/Wallos/issues/1228), [#1212](https://github.com/ellite/Wallos/issues/1212)) - thanks @thorstenhornung1
* **webhook:** keep newline-separated headers working and strip CR/LF from header values
* **webhook:** send JSON payloads with a JSON Content-Type ([#990](https://github.com/ellite/Wallos/issues/990))
* **push:** do not let a second first-use replace the VAPID keypair ([#1229](https://github.com/ellite/Wallos/issues/1229)) - thanks @thorstenhornung1
* **api:** answer for the settings writes that were made, not the ones attempted ([#1236](https://github.com/ellite/Wallos/issues/1236)) - thanks @thorstenhornung1
* **backup:** remove the archive even when the download is abandoned ([#1237](https://github.com/ellite/Wallos/issues/1237)) - thanks @thorstenhornung1
* **oidc:** consume the state on disk before the token exchange, not after it ([#1240](https://github.com/ellite/Wallos/issues/1240), [#1239](https://github.com/ellite/Wallos/issues/1239)) - thanks @thorstenhornung1
* **oidc:** send id_token_hint and client_id on RP-initiated logout ([#891](https://github.com/ellite/Wallos/issues/891))
* **export:** prefix CSV with UTF-8 BOM so currency symbols open correctly ([#863](https://github.com/ellite/Wallos/issues/863))
* **export:** tolerate subscriptions with no payer, payment method or category
* **subscriptions:** sort by price using the converted main-currency value ([#861](https://github.com/ellite/Wallos/issues/861))
* **i18n:** fill in missing Japanese translations ([#1252](https://github.com/ellite/Wallos/issues/1252)) - thanks @akine
* guard dashboard stats against unresolved payment method ([#1180](https://github.com/ellite/Wallos/issues/1180)) - thanks @SAY-5
* tolerate missing subscription relations in list views ([#1260](https://github.com/ellite/Wallos/issues/1260)) - thanks @pengusto
* preserve layout classes when changing the theme ([#1263](https://github.com/ellite/Wallos/issues/1263)) - thanks @pengusto


### Continuous Integration

* stop building an image ref from an empty variable on fork pull requests ([#1230](https://github.com/ellite/Wallos/issues/1230)) - thanks @thorstenhornung1 and @gwpreston

All bugfix-session changes landed in [#1267](https://github.com/ellite/Wallos/pull/1267).

## 5.8.3 (2026-10-01)
### Bug Fixes

* invalidate service worker cache on version update ([#1247](https://github.com/ellite/Wallos/issues/1247)) ([#1250](https://github.com/ellite/Wallos/issues/1250)) ([d2623b4](https://github.com/ellite/Wallos/commit/d2623b412032e9bd1ce35a3afefd8c85b3c7e127))

## 5.8.2 (2026-09-27)
### Bug Fixes

* **auth:** enforce SSO-only server-side, not just in the UI (GHSA-vhv8-cw23-59xm) ([#1246](https://github.com/ellite/Wallos/issues/1246)) ([a81772e](https://github.com/ellite/Wallos/commit/a81772eb0bb0277744e2a9cba584afab21628500))
* **subscriptions:** enforce foreign-key ownership on subscription save (GHSA-797x-473j-px9p) ([ba9973d](https://github.com/ellite/Wallos/commit/ba9973d9e2b38d16ccb44cc14ed1d1af9b4dfe3b))

## 5.8.1 (2026-09-18)
### Bug Fixes

* buttons position for push notifications ([#1226](https://github.com/ellite/Wallos/issues/1226)) ([9e2ad14](https://github.com/ellite/Wallos/commit/9e2ad14164d64e8bcdadefd1ac6fef79ad4e12e0))

## 5.8.0 (2026-09-18)
### Features

* add push notifications ([ece43eb](https://github.com/ellite/Wallos/commit/ece43ebd507b85136045e1af03dda02515901235))
* **admin:** let the deployment own the instance SMTP settings and the server URL ([1ea12e6](https://github.com/ellite/Wallos/commit/1ea12e69eb3c6986e335f704052ac63e01ffd14a))
* **currency:** add frankfurter.dev as a provider that needs no account ([dd7cf87](https://github.com/ellite/Wallos/commit/dd7cf87d5a0bbca2d65d3c2e1a436ecf161a70df))


### Bug Fixes

* **admin:** let the SMTP test button see a managed password ([cbd4ec1](https://github.com/ellite/Wallos/commit/cbd4ec17a6c5d5b4a9be759e86eb84cf31067c42))
* **categories:** recognise the no-category placeholder by language ([1f27e7a](https://github.com/ellite/Wallos/commit/1f27e7a7c47a3032dd54d4e65bb2ded3b41490f6))
* **i18n:** a new account's categories are in the language it was created with ([9dd66f4](https://github.com/ellite/Wallos/commit/9dd66f4d07e5e74509636329df7fb9260f874248))
* **i18n:** an account an identity provider creates is in the language it named ([5b3f445](https://github.com/ellite/Wallos/commit/5b3f44539a9b66c0a26cd6c01a85860f58fe6a31))
* **notifications:** ask the SSRF check about the account, not the last payer ([4d24ccc](https://github.com/ellite/Wallos/commit/4d24cccd6db32c30ec0cd170e8a513b5f6572e0a))
* **notifications:** keep a note that ends in a quotation mark from breaking the webhook payload ([864234f](https://github.com/ellite/Wallos/commit/864234f5a42653d4f5334307b37da1c218b05a41))
* **push:** stop reloading the page to subscribe or remove a device ([b308da0](https://github.com/ellite/Wallos/commit/b308da007b0538d682943e7d73864ced6425887b))

## 5.7.1 (2026-09-10)
### Bug Fixes

* bump version ([6d6d1f0](https://github.com/ellite/Wallos/commit/6d6d1f08da33cf940a573c98f5aedf2dd62c4a07))
* bump version ([d84fdd4](https://github.com/ellite/Wallos/commit/d84fdd4b3d2bf969b6e4259517b5f1d503cd750c))

## 5.7.0 (2026-09-10)
### Features

* cancellation in dashboard & general statistics ([#1207](https://github.com/ellite/Wallos/issues/1207)) ([e38403d](https://github.com/ellite/Wallos/commit/e38403d920edd0cd6dfa2fc20f91c7160c888201))
* support Markdown notes with safe rendering ([5a92009](https://github.com/ellite/Wallos/commit/5a92009ac96179a1d11944fb869483b351abefb3))


### Bug Fixes

* **pwa:** offline mode, icons and background ([5ffa841](https://github.com/ellite/Wallos/commit/5ffa8417293ded9b693633f5407f6dddc4868388))

## 5.6.0 (2026-09-08)
### Features

* add Azerbaijani (az) localization ([#1201](https://github.com/ellite/Wallos/issues/1201)) ([6a740f8](https://github.com/ellite/Wallos/commit/6a740f8b338a0d3b33f1d8aa6557011ae9e50995))
* make the dashboard upcoming payment count configurable ([#1191](https://github.com/ellite/Wallos/issues/1191)) ([4fc9310](https://github.com/ellite/Wallos/commit/4fc9310571655b636ed32dad302665ce0bb7e680)), closes [#1186](https://github.com/ellite/Wallos/issues/1186)


### Bug Fixes

* add missing language files to the service worker ([b1ba0d3](https://github.com/ellite/Wallos/commit/b1ba0d34a9311541bc0245d1efcb622a5d227a07))
* **auth:** disable 2FA atomically instead of reporting success on a partial write ([#1193](https://github.com/ellite/Wallos/issues/1193)) ([45eb0a2](https://github.com/ellite/Wallos/commit/45eb0a260c5cc4f3e88dc73118dd223ee36b27fa))
* **auth:** do not report 2FA as enabled when the enrolment did not complete ([#1194](https://github.com/ellite/Wallos/issues/1194)) ([89c97df](https://github.com/ellite/Wallos/commit/89c97df8b5bc97c9fe8f61a1719f57a56e925da4))
* **auth:** do not report a password reset that did not happen ([#1195](https://github.com/ellite/Wallos/issues/1195)) ([6600c07](https://github.com/ellite/Wallos/commit/6600c0713f4841ef16224ff2bb9ee85cef9ffcdd))
* **auth:** do not report an email as verified when the token was not consumed ([#1196](https://github.com/ellite/Wallos/issues/1196)) ([7a57ec1](https://github.com/ellite/Wallos/commit/7a57ec10741d6dd84c9d48c020b3756fdce508ed))
* check the delete in delete-before-replace save pairs ([#1197](https://github.com/ellite/Wallos/issues/1197)) ([c0a2cb7](https://github.com/ellite/Wallos/commit/c0a2cb777d180749faf12440b95ac038946b4ad4))
* cleanup unused logos when deleting or editing subscriptions ([20d23db](https://github.com/ellite/Wallos/commit/20d23db12eecfbe46aefb056a2308fd62d73b32e))
* **currency:** skip an exchange rate refresh that already happened today ([#1199](https://github.com/ellite/Wallos/issues/1199)) ([54f822b](https://github.com/ellite/Wallos/commit/54f822b0e6ec36611feec543f2d51cc3b20ab909))
* delete every table that belonged to an account on deletion ([#1192](https://github.com/ellite/Wallos/issues/1192)) ([df3e0bf](https://github.com/ellite/Wallos/commit/df3e0bf87708a75578623cbb7bc94dde7b57f107))
* **payments:** report why a logo could not be fetched instead of "Unknown error" ([#1200](https://github.com/ellite/Wallos/issues/1200)) ([a0bf7e7](https://github.com/ellite/Wallos/commit/a0bf7e70fd15bf011007474fceba32951324f284)), closes [#1185](https://github.com/ellite/Wallos/issues/1185)
* **security:** validate and encode the theme cookies on the registration page ([#1190](https://github.com/ellite/Wallos/issues/1190)) ([768a1ea](https://github.com/ellite/Wallos/commit/768a1ead75bdf6cbaaea992a44ea85ee4d19d72e))
* sort categories by the order column, not by the string 'order' ([#1198](https://github.com/ellite/Wallos/issues/1198)) ([098d1b0](https://github.com/ellite/Wallos/commit/098d1b0a9d32ab04a623ee51680b856d9f20027d))

## 5.5.1 (2026-09-08)
### Bug Fixes

* **restore:** increase upload max size ([ed7ccaf](https://github.com/ellite/Wallos/commit/ed7ccaf57e692c2201eae6f48e352552ebc50dd1))

## 5.5.0 (2026-09-01)
### Features

* let admins allow standard users to use the Webhook Allowlist (closes [#1153](https://github.com/ellite/Wallos/issues/1153), closes [#1138](https://github.com/ellite/Wallos/issues/1138)) ([41494ef](https://github.com/ellite/Wallos/commit/41494ef54d2bf6bceabb5444ec644dfdaff948e1))


### Bug Fixes

* **auth:** actually delete the login token on logout ([#1184](https://github.com/ellite/Wallos/issues/1184)) ([41494ef](https://github.com/ellite/Wallos/commit/41494ef54d2bf6bceabb5444ec644dfdaff948e1))
* **auth:** make the TOTP replay guard run ([#1181](https://github.com/ellite/Wallos/issues/1181)) ([41494ef](https://github.com/ellite/Wallos/commit/41494ef54d2bf6bceabb5444ec644dfdaff948e1))
* close remaining gaps in login-token revocation from [#1184](https://github.com/ellite/Wallos/issues/1184)'s review ([41494ef](https://github.com/ellite/Wallos/commit/41494ef54d2bf6bceabb5444ec644dfdaff948e1))
* OIDC token exchange failing behind CDN/anycast proxies (closes [#1145](https://github.com/ellite/Wallos/issues/1145)) ([41494ef](https://github.com/ellite/Wallos/commit/41494ef54d2bf6bceabb5444ec644dfdaff948e1))
* payment method in-use guard misses when 2+ subscriptions share it (closes [#1179](https://github.com/ellite/Wallos/issues/1179)) ([41494ef](https://github.com/ellite/Wallos/commit/41494ef54d2bf6bceabb5444ec644dfdaff948e1))
* reflected XSS via unescaped theme cookies in inline scripts ([41494ef](https://github.com/ellite/Wallos/commit/41494ef54d2bf6bceabb5444ec644dfdaff948e1))
* reject deleting or disabling an in-use payment method on every path ([41494ef](https://github.com/ellite/Wallos/commit/41494ef54d2bf6bceabb5444ec644dfdaff948e1))
* undefined array key warnings for subscriptions with no seeded stats bucket (closes [#1182](https://github.com/ellite/Wallos/issues/1182)) ([41494ef](https://github.com/ellite/Wallos/commit/41494ef54d2bf6bceabb5444ec644dfdaff948e1))

## 5.4.5 (2026-08-23)
### Bug Fixes

* scope currency rate updates to the user being refreshed ([#1165](https://github.com/ellite/Wallos/issues/1165)) ([267f057](https://github.com/ellite/Wallos/commit/267f057bec332f29cb19e9478f20f0212baaf65c))
* oidc not showing after v4 update ([#1175](https://github.com/ellite/Wallos/issues/1175)) ([267f057](https://github.com/ellite/Wallos/commit/267f057bec332f29cb19e9478f20f0212baaf65c)), closes [#1169](https://github.com/ellite/Wallos/issues/1169) [#1144](https://github.com/ellite/Wallos/issues/1144)
* crash when filtering all-user-subscription in get_subscriptions API ([#1175](https://github.com/ellite/Wallos/issues/1175)) ([267f057](https://github.com/ellite/Wallos/commit/267f057bec332f29cb19e9478f20f0212baaf65c)), closes [#1157](https://github.com/ellite/Wallos/issues/1157) [#1159](https://github.com/ellite/Wallos/issues/1159)
* 2FA QR code fails for usernames with non-ASCII characters ([#1175](https://github.com/ellite/Wallos/issues/1175)) ([267f057](https://github.com/ellite/Wallos/commit/267f057bec332f29cb19e9478f20f0212baaf65c)), closes [#1147](https://github.com/ellite/Wallos/issues/1147)
* convert_currency ignored by the iCal feed ([#1175](https://github.com/ellite/Wallos/issues/1175)) ([267f057](https://github.com/ellite/Wallos/commit/267f057bec332f29cb19e9478f20f0212baaf65c)), closes [#1158](https://github.com/ellite/Wallos/issues/1158)
* restored database is not migrated ([#1175](https://github.com/ellite/Wallos/issues/1175)) ([267f057](https://github.com/ellite/Wallos/commit/267f057bec332f29cb19e9478f20f0212baaf65c)), closes [#1164](https://github.com/ellite/Wallos/issues/1164)
* setup token not logged when generated outside a fresh install ([#1175](https://github.com/ellite/Wallos/issues/1175)) ([267f057](https://github.com/ellite/Wallos/commit/267f057bec332f29cb19e9478f20f0212baaf65c)), closes [#1154](https://github.com/ellite/Wallos/issues/1154)
* logo save failures reported as success ([#1175](https://github.com/ellite/Wallos/issues/1175)) ([267f057](https://github.com/ellite/Wallos/commit/267f057bec332f29cb19e9478f20f0212baaf65c)), closes [#1150](https://github.com/ellite/Wallos/issues/1150)


### Performance Improvements

* convert prices from a loaded rate map instead of one query per row ([#1166](https://github.com/ellite/Wallos/issues/1166)) ([267f057](https://github.com/ellite/Wallos/commit/267f057bec332f29cb19e9478f20f0212baaf65c))
* refresh exchange rates in one transaction with one prepared statement ([#1167](https://github.com/ellite/Wallos/issues/1167)) ([267f057](https://github.com/ellite/Wallos/commit/267f057bec332f29cb19e9478f20f0212baaf65c))
* index the subscription queries Wallos runs on every page ([#1168](https://github.com/ellite/Wallos/issues/1168)) ([267f057](https://github.com/ellite/Wallos/commit/267f057bec332f29cb19e9478f20f0212baaf65c))

## 5.4.4 (2026-08-15)
### Bug Fixes

* bump version ([#1162](https://github.com/ellite/Wallos/issues/1162)) ([1efd340](https://github.com/ellite/Wallos/commit/1efd340c92ff713e1ec71682065846bd210acb6a))

## 5.4.3 (2026-08-15)
### Bug Fixes

* **security:** block IPv6 transition addresses in SSRF guard ([44e3b62](https://github.com/ellite/Wallos/commit/44e3b62a2e4ae01fb3f3bf3ec8db35ce5b8783df))
* **security:** rate limit totp verification ([44e3b62](https://github.com/ellite/Wallos/commit/44e3b62a2e4ae01fb3f3bf3ec8db35ce5b8783df))
* **security:** stream database backups instead of writing them to the web root ([44e3b62](https://github.com/ellite/Wallos/commit/44e3b62a2e4ae01fb3f3bf3ec8db35ce5b8783df))
* **security:** unsafe zip extraction during db restore ([44e3b62](https://github.com/ellite/Wallos/commit/44e3b62a2e4ae01fb3f3bf3ec8db35ce5b8783df))

## 5.4.2 (2026-07-19)
### Bug Fixes

* use themed version of the logo on edit subscription page ([#1133](https://github.com/ellite/Wallos/issues/1133)) ([e913511](https://github.com/ellite/Wallos/commit/e9135115d0e238f78c5561ecb00c9e36acb63dd6))

## 5.4.1 (2026-07-18)
### Bug Fixes

* bump version ([#1131](https://github.com/ellite/Wallos/issues/1131)) ([18dd08b](https://github.com/ellite/Wallos/commit/18dd08bd80a85b4f21fc30b25f04172af07f2e13))

## 5.4.0 (2026-07-18)
### Features

* add Arabic localization ([aff3ed0](https://github.com/ellite/Wallos/commit/aff3ed06b154a6b9bca6d0777f5935b5f9e8dd59))
* add manual logo search box and png prioritization ([aff3ed0](https://github.com/ellite/Wallos/commit/aff3ed06b154a6b9bca6d0777f5935b5f9e8dd59))
* add OIDC_REQUIRE_EMAIL_VERIFIED environment variable and SSRF_ALLOWLIST environment variable ([aff3ed0](https://github.com/ellite/Wallos/commit/aff3ed06b154a6b9bca6d0777f5935b5f9e8dd59))


### Bug Fixes

* ai recommendations not handling varied provider responses ([aff3ed0](https://github.com/ellite/Wallos/commit/aff3ed06b154a6b9bca6d0777f5935b5f9e8dd59))
* deleting orphaned logos not taking into account themed variants ([aff3ed0](https://github.com/ellite/Wallos/commit/aff3ed06b154a6b9bca6d0777f5935b5f9e8dd59))
* email notification test rejecting non-admin users ([aff3ed0](https://github.com/ellite/Wallos/commit/aff3ed06b154a6b9bca6d0777f5935b5f9e8dd59))
* notification test/send requests hanging on unreachable hosts ([aff3ed0](https://github.com/ellite/Wallos/commit/aff3ed06b154a6b9bca6d0777f5935b5f9e8dd59))
* pin discord notification action to a commit sha ([aff3ed0](https://github.com/ellite/Wallos/commit/aff3ed06b154a6b9bca6d0777f5935b5f9e8dd59))
* progress bar showing 100% when next payment is more than one cycle away ([aff3ed0](https://github.com/ellite/Wallos/commit/aff3ed06b154a6b9bca6d0777f5935b5f9e8dd59))
* service worker caching stale logo search results and broken images as logos ([aff3ed0](https://github.com/ellite/Wallos/commit/aff3ed06b154a6b9bca6d0777f5935b5f9e8dd59))
* stats page not using themed logo variants ([aff3ed0](https://github.com/ellite/Wallos/commit/aff3ed06b154a6b9bca6d0777f5935b5f9e8dd59))

## 5.3.0 (2026-07-18)
### Features

* add payment-period budgeting ([4b8fbe5](https://github.com/ellite/Wallos/commit/4b8fbe578c8a27ba668db5feaeb005f5718519f4))

## 5.2.0 (2026-07-14)
### Features

* add new logo themed versions generation to add subscription api endpoint ([921fcfd](https://github.com/ellite/Wallos/commit/921fcfd1598d5efcaca584f2ad4df652735399f3))
* better navigation inside logo search ([921fcfd](https://github.com/ellite/Wallos/commit/921fcfd1598d5efcaca584f2ad4df652735399f3))
* bottom sheet slide up animation ([921fcfd](https://github.com/ellite/Wallos/commit/921fcfd1598d5efcaca584f2ad4df652735399f3))
* improve menu navigation on grid mode ([921fcfd](https://github.com/ellite/Wallos/commit/921fcfd1598d5efcaca584f2ad4df652735399f3))


### Bug Fixes

* syntax error on nl.js translation file ([921fcfd](https://github.com/ellite/Wallos/commit/921fcfd1598d5efcaca584f2ad4df652735399f3))

## 5.1.1 (2026-07-12)
### Bug Fixes

* bump version ([#1113](https://github.com/ellite/Wallos/issues/1113)) ([d3b72d3](https://github.com/ellite/Wallos/commit/d3b72d33cd111d9aa2fa619be0098f8423f54eeb))

## 5.1.0 (2026-07-12)
### Features

* create dark and light theme versions of the logos when removing background ([8d22f04](https://github.com/ellite/Wallos/commit/8d22f0435372c8874fcc2f42733230cdb2674167))


### Bug Fixes

* ajax calls after session expired ([8d22f04](https://github.com/ellite/Wallos/commit/8d22f0435372c8874fcc2f42733230cdb2674167))

## 5.0.0 (2026-07-11)
### Features

* complete ui overhaul ([#1108](https://github.com/ellite/Wallos/issues/1108))
* Allow setting beginning of week as Sunday in calendar ([#1010](https://github.com/ellite/Wallos/issues/1010)) ([f01685e](https://github.com/ellite/Wallos/commit/f01685e0eb36690e3ecdcf2f029cae29764e3389))
* complete ui overhaul ([#1108](https://github.com/ellite/Wallos/issues/1108)) ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* dashboard icons image search ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* declarative oidc settings ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* google image search with serpapi ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* grid view for subscriptions ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* more statistics ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* option for the week to start on sunday ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* redesign login / registration pages ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* selfh.st image search ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* subscription details popup ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* translate categories with ai ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* v2.0 api - write endpoints ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))


### Bug Fixes

* calendar occurrences to respect subscription start date ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* escape iCal property values to prevent crlf injection ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* honor configured outbound proxy for logo search without reopening httpoxy SSRF bypass ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* improve background removal feature for logos ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* include todays subscriptions on amount due this month ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* remove hardcode string from the admin page ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* require cron auth guard on storetotalyearlycost.php ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* ssrf via http proxy env var in payments logo search ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))
* validate per-user smtp host against ssrf ([11eaf40](https://github.com/ellite/Wallos/commit/11eaf402e841a628c68a805694227ce66c45f6f3))

## 4.9.6 (2026-06-22)
### Bug Fixes

* account takeover via email-based account linking ([b75f13d](https://github.com/ellite/Wallos/commit/b75f13d0ffa3ed7e77e8e79e4b9fd3fc528c98d3))
* harden oidc state validation and session rotation ([#1071](https://github.com/ellite/Wallos/issues/1071)) ([b75f13d](https://github.com/ellite/Wallos/commit/b75f13d0ffa3ed7e77e8e79e4b9fd3fc528c98d3))
* missing fields when cloning a subscription ([b75f13d](https://github.com/ellite/Wallos/commit/b75f13d0ffa3ed7e77e8e79e4b9fd3fc528c98d3))
* ssrf via oidc token/userInfo url configuration ([b75f13d](https://github.com/ellite/Wallos/commit/b75f13d0ffa3ed7e77e8e79e4b9fd3fc528c98d3))
* ssrf via test email notification ([b75f13d](https://github.com/ellite/Wallos/commit/b75f13d0ffa3ed7e77e8e79e4b9fd3fc528c98d3))
* zip slip path traversal in database restore writes files to webroot ([b75f13d](https://github.com/ellite/Wallos/commit/b75f13d0ffa3ed7e77e8e79e4b9fd3fc528c98d3))

## 4.9.5 (2026-06-06)
### Bug Fixes

* container startup ([#1077](https://github.com/ellite/Wallos/issues/1077)) ([b33d2cb](https://github.com/ellite/Wallos/commit/b33d2cb29350fd512af337e8831e87510edd680b))

## 4.9.4 (2026-06-06)
> ⚠️ **Broken release — container fails to start. Use 4.9.5 instead.**

### Bug Fixes

* restrict migrate.php to CLI and admin session ([85bba48](https://github.com/ellite/Wallos/commit/85bba489f20e00af7dd42593804092a1d33286bb))
* secure unauthenticated db restore endpoint with a setup token ([85bba48](https://github.com/ellite/Wallos/commit/85bba489f20e00af7dd42593804092a1d33286bb))
* validate oidc state parameter to prevent csrf login attack  ([85bba48](https://github.com/ellite/Wallos/commit/85bba489f20e00af7dd42593804092a1d33286bb))

## 4.9.3 (2026-05-27)
### Bug Fixes

* bump version ([#1069](https://github.com/ellite/Wallos/issues/1069)) ([fb96250](https://github.com/ellite/Wallos/commit/fb96250429f7b420b0f388503d6aecf73daca6d4))

## 4.9.2 (2026-05-27)
### Bug Fixes

* build ([#1067](https://github.com/ellite/Wallos/issues/1067)) ([ee62138](https://github.com/ellite/Wallos/commit/ee621382e3722949640b53378b0808b5b4a8f768))

## 4.9.1 (2026-05-27)
### Bug Fixes

* cross-user data isolation issues ([e276147](https://github.com/ellite/Wallos/commit/e276147cab1fd6b1e8e200d94f9200caa9a0376f))
* ensure a user always has an api key generated ([e276147](https://github.com/ellite/Wallos/commit/e276147cab1fd6b1e8e200d94f9200caa9a0376f))
* null pointer on subscription with price 0 ([e276147](https://github.com/ellite/Wallos/commit/e276147cab1fd6b1e8e200d94f9200caa9a0376f))

## 4.9.0 (2026-05-16)
### Features

* allow multiple filters on the settings page ([0fef959](https://github.com/ellite/Wallos/commit/0fef9597ef9eadce725128e454cbd60ec051391d))
* filter by notification status ([0fef959](https://github.com/ellite/Wallos/commit/0fef9597ef9eadce725128e454cbd60ec051391d))
* lifetime subscriptions ([0fef959](https://github.com/ellite/Wallos/commit/0fef9597ef9eadce725128e454cbd60ec051391d))
* rework icons ([0fef959](https://github.com/ellite/Wallos/commit/0fef9597ef9eadce725128e454cbd60ec051391d))
* sort graphs on the statistics page by usage ([0fef959](https://github.com/ellite/Wallos/commit/0fef9597ef9eadce725128e454cbd60ec051391d))


### Bug Fixes

* don't use mbstring ([0fef959](https://github.com/ellite/Wallos/commit/0fef9597ef9eadce725128e454cbd60ec051391d))
* migrations using double quotes ([0fef959](https://github.com/ellite/Wallos/commit/0fef9597ef9eadce725128e454cbd60ec051391d))
* ntfy notifications with strange chars ([0fef959](https://github.com/ellite/Wallos/commit/0fef9597ef9eadce725128e454cbd60ec051391d))
* null array on empty subscription list ([0fef959](https://github.com/ellite/Wallos/commit/0fef9597ef9eadce725128e454cbd60ec051391d))
* open 3 dot menu abone for the subscriptions at the bottom ([0fef959](https://github.com/ellite/Wallos/commit/0fef9597ef9eadce725128e454cbd60ec051391d))

## 4.8.4 (2026-04-27)
### Bug Fixes

* improve date formatting with IntlDateFormatter fallback (b2c565f) ([#1048](https://github.com/ellite/Wallos/issues/1048)) ([8d43623](https://github.com/ellite/Wallos/commit/8d43623da9c27d32c30a219fec84a4724f62c38b))
* missing year for subscription next payment display (ca5823d) ([8d43623](https://github.com/ellite/Wallos/commit/8d43623da9c27d32c30a219fec84a4724f62c38b))

## 4.8.3 (2026-04-26)
### Bug Fixes

* cases on private endpoints where self-xss was possible ([#1045](https://github.com/ellite/Wallos/issues/1045)) ([d4725f3](https://github.com/ellite/Wallos/commit/d4725f36bd967e7dbd622982cdfccbf8567673e2))

## 4.8.2 (2026-04-18)
### Bug Fixes

* logo cut on registration page ([#1040](https://github.com/ellite/Wallos/issues/1040)) ([a95aaad](https://github.com/ellite/Wallos/commit/a95aaadbcc1b32cf9e995bf0b1afecce524b4036))

## 4.8.1 (2026-04-18)
### Bug Fixes

* dns rebinding vulnerability ([e79f28b](https://github.com/ellite/Wallos/commit/e79f28be6be0435fbc93563fb3c0e62206b48e85))
* only allow to use internal urls csrf validation bypass by admin user ([e79f28b](https://github.com/ellite/Wallos/commit/e79f28be6be0435fbc93563fb3c0e62206b48e85))
* ssrf vultenaribility on add subscription ([#1038](https://github.com/ellite/Wallos/issues/1038)) ([e79f28b](https://github.com/ellite/Wallos/commit/e79f28be6be0435fbc93563fb3c0e62206b48e85))

## 4.8.0 (2026-03-23)
### Features

* add openai compatible host for ai recommendations ([99c30e7](https://github.com/ellite/Wallos/commit/99c30e70c8018697ea36babe5e063b3693956600))
* enable ai recommendations at a schedule ([99c30e7](https://github.com/ellite/Wallos/commit/99c30e70c8018697ea36babe5e063b3693956600))
* move update banner to the dashboard ([99c30e7](https://github.com/ellite/Wallos/commit/99c30e70c8018697ea36babe5e063b3693956600))


### Bug Fixes

* handle some ai responses that come in a different format ([99c30e7](https://github.com/ellite/Wallos/commit/99c30e70c8018697ea36babe5e063b3693956600))

## 4.7.3 (2026-03-21)
### Bug Fixes

* image search failing to save ([4fd87c3](https://github.com/ellite/Wallos/commit/4fd87c30144ae9cc38a68d4c3a30df181f8e1827))
* session expiration on pwa on android ([#1023](https://github.com/ellite/Wallos/issues/1023)) ([4fd87c3](https://github.com/ellite/Wallos/commit/4fd87c30144ae9cc38a68d4c3a30df181f8e1827))

## 4.7.2 (2026-03-19)
### Bug Fixes

* password reset tokens now expire after 60 minutes ([90bb618](https://github.com/ellite/Wallos/commit/90bb6186ee4091590b6efdef824c85f2494ff2bb))
* vulnerability would allow to bypass 2fa ([#1021](https://github.com/ellite/Wallos/issues/1021)) ([90bb618](https://github.com/ellite/Wallos/commit/90bb6186ee4091590b6efdef824c85f2494ff2bb))

## 4.7.1 (2026-03-19)
### Bug Fixes

* remove extra line on languages.php causing headers already sent ([#1019](https://github.com/ellite/Wallos/issues/1019)) ([f5c9a34](https://github.com/ellite/Wallos/commit/f5c9a3498ed2df8ae6b225fc63ce01a8ed5ce348))

## 4.7.0 (2026-03-19)
### Features

* add romanian translations ([#1017](https://github.com/ellite/Wallos/issues/1017)) ([e87387f](https://github.com/ellite/Wallos/commit/e87387f0ebb540cd33e6dfda7181db9db650ecef))
* mask ai api key on the settings page ([e87387f](https://github.com/ellite/Wallos/commit/e87387f0ebb540cd33e6dfda7181db9db650ecef))


### Bug Fixes

* ai recommendation numbering when deleting a recommendation ([e87387f](https://github.com/ellite/Wallos/commit/e87387f0ebb540cd33e6dfda7181db9db650ecef))
* calendar ocurrences to respect subscriptions start date ([e87387f](https://github.com/ellite/Wallos/commit/e87387f0ebb540cd33e6dfda7181db9db650ecef))
* logo search ([e87387f](https://github.com/ellite/Wallos/commit/e87387f0ebb540cd33e6dfda7181db9db650ecef))
* retain first and last name when switching language during registration ([e87387f](https://github.com/ellite/Wallos/commit/e87387f0ebb540cd33e6dfda7181db9db650ecef))
* set login cookie to httponly ([e87387f](https://github.com/ellite/Wallos/commit/e87387f0ebb540cd33e6dfda7181db9db650ecef))
* ssrf vulnerability on several endpoints ([e87387f](https://github.com/ellite/Wallos/commit/e87387f0ebb540cd33e6dfda7181db9db650ecef))
* unicode character on the css file ([e87387f](https://github.com/ellite/Wallos/commit/e87387f0ebb540cd33e6dfda7181db9db650ecef))
* xss vulnerability on payment method rename endpoint ([e87387f](https://github.com/ellite/Wallos/commit/e87387f0ebb540cd33e6dfda7181db9db650ecef))

## 4.6.2 (2026-03-05)
### Bug Fixes

* ssrf vulnerability on all test notifications endpoint ([e8a5135](https://github.com/ellite/Wallos/commit/e8a513591dbbf885966e2ef55c38622785b9060d))
* vulnerability allowed to delete avatars from other users ([e8a5135](https://github.com/ellite/Wallos/commit/e8a513591dbbf885966e2ef55c38622785b9060d))
* xss vulnerability on password reset page ([e8a5135](https://github.com/ellite/Wallos/commit/e8a513591dbbf885966e2ef55c38622785b9060d))

## 4.6.1 (2026-02-10)
### Bug Fixes

* vulnerabily on add subscription endpoint ([#991](https://github.com/ellite/Wallos/issues/991)) ([76a53df](https://github.com/ellite/Wallos/commit/76a53df9cb4658123b8f0b7cf1826f1ba7d1c960))

## 4.6.0 (2025-12-20)
### Features

* add catalan translation ([#970](https://github.com/ellite/Wallos/issues/970)) ([f5746e7](https://github.com/ellite/Wallos/commit/f5746e76a5dd6bbda7d52b1a2229c02bb9fad94b))
* add robots.txt to disallow indexing. ([f5746e7](https://github.com/ellite/Wallos/commit/f5746e76a5dd6bbda7d52b1a2229c02bb9fad94b))
* add serverchan notifications. ([f5746e7](https://github.com/ellite/Wallos/commit/f5746e76a5dd6bbda7d52b1a2229c02bb9fad94b))
* notifications for subscription can be triggered up to 180 days before payment date. ([f5746e7](https://github.com/ellite/Wallos/commit/f5746e76a5dd6bbda7d52b1a2229c02bb9fad94b))


### Bug Fixes

* use RFC 5545 compliant date format in iCal exports ([#965](https://github.com/ellite/Wallos/issues/965)) ([b6b0abe](https://github.com/ellite/Wallos/commit/b6b0abed0d916c3ae5a31257f4c0b1a34436ad91))
* use RFC 5545 compliant date format in iCal exports. ([f5746e7](https://github.com/ellite/Wallos/commit/f5746e76a5dd6bbda7d52b1a2229c02bb9fad94b))
* use stable UID for iCal events to prevent duplicates. ([f5746e7](https://github.com/ellite/Wallos/commit/f5746e76a5dd6bbda7d52b1a2229c02bb9fad94b))

## 4.5.0 (2025-10-18)
### Features

* enforce CSRF protection and POST-only policy across endpoints ([#940](https://github.com/ellite/Wallos/issues/940)) ([3247ce2](https://github.com/ellite/Wallos/commit/3247ce2c8768d8e5910f74e5b8eba657b5b05cc1))

## 4.4.1 (2025-10-12)
### Bug Fixes

* get_subscriptions api endpoint was not returning subscriptions ([#937](https://github.com/ellite/Wallos/issues/937)) ([d6329a7](https://github.com/ellite/Wallos/commit/d6329a7af5a48f74b5f1d44a51cdc8c09dc2508b))

## 4.4.0 (2025-10-12)
### Features

* add mattermost notifications ([#923](https://github.com/ellite/Wallos/issues/923)) ([#934](https://github.com/ellite/Wallos/issues/934)) ([5629a31](https://github.com/ellite/Wallos/commit/5629a319bc5eb6cb80abfca06725aed9d2d9df88))
* add openrouter ai endpoint ([#922](https://github.com/ellite/Wallos/issues/922)) ([5629a31](https://github.com/ellite/Wallos/commit/5629a319bc5eb6cb80abfca06725aed9d2d9df88))
* enhance get_subscriptions API with admin access ([#928](https://github.com/ellite/Wallos/issues/928)) ([5629a31](https://github.com/ellite/Wallos/commit/5629a319bc5eb6cb80abfca06725aed9d2d9df88))


### Bug Fixes

* add autocomplete attribute to inputes ([#926](https://github.com/ellite/Wallos/issues/926)) ([5629a31](https://github.com/ellite/Wallos/commit/5629a319bc5eb6cb80abfca06725aed9d2d9df88))

## 4.3.0 (2025-09-15)
### Features

* add health endpoint and healthcheck to container ([#919](https://github.com/ellite/Wallos/issues/919)) ([852cb48](https://github.com/ellite/Wallos/commit/852cb485a65a58c91577b369fb9ea293d370bda8))

## 4.2.0 (2025-09-14)
### Features

* add pushplus notification service  ([#911](https://github.com/ellite/Wallos/issues/911)) ([27ac805](https://github.com/ellite/Wallos/commit/27ac805141c0d170a40c2a7796a589a5ef29544f))
* make container shutdown instant & graceful ([27ac805](https://github.com/ellite/Wallos/commit/27ac805141c0d170a40c2a7796a589a5ef29544f))
* make container shutdown instant & graceful  ([#916](https://github.com/ellite/Wallos/issues/916)) ([27ac805](https://github.com/ellite/Wallos/commit/27ac805141c0d170a40c2a7796a589a5ef29544f))
* option to delete ai recommendations ([27ac805](https://github.com/ellite/Wallos/commit/27ac805141c0d170a40c2a7796a589a5ef29544f))


### Bug Fixes

* parsing ai recommendations from gemini ([#909](https://github.com/ellite/Wallos/issues/909)) ([27ac805](https://github.com/ellite/Wallos/commit/27ac805141c0d170a40c2a7796a589a5ef29544f))

## 4.1.1 (2025-08-13)
### Bug Fixes

* missing apikey validation error on get_monthly_cost api endpoint ([3ecc160](https://github.com/ellite/Wallos/commit/3ecc160ccb73f22367bea427315519876de74a65))
* redirect from dashboard to subscriptions for new users ([3ecc160](https://github.com/ellite/Wallos/commit/3ecc160ccb73f22367bea427315519876de74a65))
* wrong check for disabling password login ([3ecc160](https://github.com/ellite/Wallos/commit/3ecc160ccb73f22367bea427315519876de74a65))

## 4.1.0 (2025-08-11)
### Features

* add at a glance dashboard ([ba6dddf](https://github.com/ellite/Wallos/commit/ba6dddf52601fdbeb18897731beacc48d16043c3))
* add get_oidc_settings endpoint to the api ([ba6dddf](https://github.com/ellite/Wallos/commit/ba6dddf52601fdbeb18897731beacc48d16043c3))
* ai recommendations with chatgpt, gemini or ollama ([ba6dddf](https://github.com/ellite/Wallos/commit/ba6dddf52601fdbeb18897731beacc48d16043c3))
* allow to disable password login when oidc is enabled ([ba6dddf](https://github.com/ellite/Wallos/commit/ba6dddf52601fdbeb18897731beacc48d16043c3))
* display ai recommendations on the dashboard ([ba6dddf](https://github.com/ellite/Wallos/commit/ba6dddf52601fdbeb18897731beacc48d16043c3))
* refactor css colors ([ba6dddf](https://github.com/ellite/Wallos/commit/ba6dddf52601fdbeb18897731beacc48d16043c3))


### Bug Fixes

* accept both api_key and apiKey as parameter on the api ([ba6dddf](https://github.com/ellite/Wallos/commit/ba6dddf52601fdbeb18897731beacc48d16043c3))

## 4.0.0 (2025-07-21)
### ⚠ BREAKING CHANGES

* add oauth / oidc support ([#875](https://github.com/ellite/Wallos/issues/875))

### Features

* add oauth / oidc support ([#875](https://github.com/ellite/Wallos/issues/875)) ([805e688](https://github.com/ellite/Wallos/commit/805e688ec0fac1dbb362e847ed8a4e3e301ee113))
* add oauth/oidc support ([#873](https://github.com/ellite/Wallos/issues/873)) ([c0d53e4](https://github.com/ellite/Wallos/commit/c0d53e4423996595e5c82404af92e077c00eae47))

## 3.3.1 (2025-07-19)
### Bug Fixes

* code of new taiwan dollar ([596cbc4](https://github.com/ellite/Wallos/commit/596cbc42464100dc8c6db5d07c090dab4b767268))
* decoding of header from database on the webhook notifications ([596cbc4](https://github.com/ellite/Wallos/commit/596cbc42464100dc8c6db5d07c090dab4b767268))
* unicode issue on telegram notifications ([#871](https://github.com/ellite/Wallos/issues/871)) ([596cbc4](https://github.com/ellite/Wallos/commit/596cbc42464100dc8c6db5d07c090dab4b767268))

## 3.3.0 (2025-06-09)
### Features

* set todays date on start subscription field for new subscriptions by default ([#848](https://github.com/ellite/Wallos/issues/848)) ([d3fd938](https://github.com/ellite/Wallos/commit/d3fd9387d34f430adb84ef553193b4ad3080c009))


### Bug Fixes

* visual issue with date fields on ios ([#846](https://github.com/ellite/Wallos/issues/846)) ([e2df8f7](https://github.com/ellite/Wallos/commit/e2df8f7e24678f9d62f36f68c94de838fc741913))

## 3.2.0 (2025-06-08)
### Features

* add button to auto fill the next payment date ([48db4e3](https://github.com/ellite/Wallos/commit/48db4e300df6128b7cc0b4e0c86271bfb3159545))
* add first and last names to the user profile ([48db4e3](https://github.com/ellite/Wallos/commit/48db4e300df6128b7cc0b4e0c86271bfb3159545))
* add indonesian language ([#842](https://github.com/ellite/Wallos/issues/842)) ([48db4e3](https://github.com/ellite/Wallos/commit/48db4e300df6128b7cc0b4e0c86271bfb3159545))
* add new currency ([48db4e3](https://github.com/ellite/Wallos/commit/48db4e300df6128b7cc0b4e0c86271bfb3159545))
* Add new currency ([#829](https://github.com/ellite/Wallos/issues/829)) ([288ad45](https://github.com/ellite/Wallos/commit/288ad456564c307018541a09df447898e1d62d26))
* enable IPv6 environments by configuring a dual-stack listen in nginx ([48db4e3](https://github.com/ellite/Wallos/commit/48db4e300df6128b7cc0b4e0c86271bfb3159545))


### Bug Fixes

* vulnerability on test webhook endpoint ([48db4e3](https://github.com/ellite/Wallos/commit/48db4e300df6128b7cc0b4e0c86271bfb3159545))

## 3.1.1 (2025-05-15)
### Bug Fixes

* issue listing prices when uah  was added to the list of currencies ([#823](https://github.com/ellite/Wallos/issues/823)) ([bd20b56](https://github.com/ellite/Wallos/commit/bd20b5697659fc6117113205a3995d7e5f9026c9))

## 3.1.0 (2025-05-08)
### Features

* add danish translation ([0cfefc7](https://github.com/ellite/Wallos/commit/0cfefc7f07056d59ad911f926cc56ff3e6c8e261))


### Bug Fixes

* disable totp with backup code ([0cfefc7](https://github.com/ellite/Wallos/commit/0cfefc7f07056d59ad911f926cc56ff3e6c8e261))
* gotify settings test ([0cfefc7](https://github.com/ellite/Wallos/commit/0cfefc7f07056d59ad911f926cc56ff3e6c8e261))
* vulnerability adding logos from url ([0cfefc7](https://github.com/ellite/Wallos/commit/0cfefc7f07056d59ad911f926cc56ff3e6c8e261))

## 3.0.2 (2025-05-03)
### Bug Fixes

* delete avatar would not work if wallos is on a subfolder ([69c7d52](https://github.com/ellite/Wallos/commit/69c7d52cf8d708bcb046343faa663209c8d36779))
* some strings not using translations on the calendar page ([69c7d52](https://github.com/ellite/Wallos/commit/69c7d52cf8d708bcb046343faa663209c8d36779))
* vulnerability on delete avatar ([69c7d52](https://github.com/ellite/Wallos/commit/69c7d52cf8d708bcb046343faa663209c8d36779))

## 3.0.1 (2025-04-30)
### Bug Fixes

* allow to clear the budget field ([f6b8fb9](https://github.com/ellite/Wallos/commit/f6b8fb9162c5fb4fefa1fbd9cde65c201e96be6c))
* don't show budget alert when budget is 0 ([f6b8fb9](https://github.com/ellite/Wallos/commit/f6b8fb9162c5fb4fefa1fbd9cde65c201e96be6c))

## 3.0.0 (2025-04-27)
### ⚠ BREAKING CHANGES

* simplified webhook notifications without iterator (might break your current webhook settings)

### Features

* simplified webhook notifications without iterator (might break your current webhook settings) ([e0f2048](https://github.com/ellite/Wallos/commit/e0f204803e635400c404529d87e5057c579c8531))
* use mobile style toggles instead of checkboxes ([e0f2048](https://github.com/ellite/Wallos/commit/e0f204803e635400c404529d87e5057c579c8531))
* webhooks can now be used for cancelation notifications ([e0f2048](https://github.com/ellite/Wallos/commit/e0f204803e635400c404529d87e5057c579c8531))


### Bug Fixes

* barely readable placeholder text on textarea on dark the ([e0f2048](https://github.com/ellite/Wallos/commit/e0f204803e635400c404529d87e5057c579c8531))

## 2.52.2 (2025-04-26)
### Bug Fixes

* incorrect headers on the api ([#802](https://github.com/ellite/Wallos/issues/802)) ([af68c11](https://github.com/ellite/Wallos/commit/af68c11abf5d5a64fd7136e1d2e37323d170c77e))

## 2.52.1 (2025-04-26)
### Bug Fixes

* error on statistics page when budget = 0 ([#800](https://github.com/ellite/Wallos/issues/800)) ([b7712dc](https://github.com/ellite/Wallos/commit/b7712dc80d6642a6a33a28adc641f9a4b3263ae6))

## 2.52.0 (2025-04-19)
### Features

* new graph cost vs budget on statistics ([#793](https://github.com/ellite/Wallos/issues/793)) ([6d67319](https://github.com/ellite/Wallos/commit/6d673195ba39f1a52e9ea16bad21221768690e7a))

## 2.51.1 (2025-04-19)
### Bug Fixes

* timezone for cronjobs now comes from TZ env var first ([#791](https://github.com/ellite/Wallos/issues/791)) ([66a1a45](https://github.com/ellite/Wallos/commit/66a1a45f2dc1df99f8292cbb531d569f706eca6d))

## 2.51.0 (2025-04-18)
### Features

* add over budget warnings on the calendar ([88eae10](https://github.com/ellite/Wallos/commit/88eae1002f0cc29a847e95b7698ab713779ec4f4))


### Bug Fixes

* force correct timezone on the cronjobs ([88eae10](https://github.com/ellite/Wallos/commit/88eae1002f0cc29a847e95b7698ab713779ec4f4))

## 2.50.1 (2025-04-16)
### Bug Fixes

* localization on date on browsers not in english ([c7b3fb4](https://github.com/ellite/Wallos/commit/c7b3fb445182e19bc464ac987977bac266628757))

## 2.50.0 (2025-04-16)
### Features

* shorten date displayed on the list of subscriptions ([68f1d47](https://github.com/ellite/Wallos/commit/68f1d4757737de50622bb4b2aeb8f291dec62972))
* use user defined language for the date on the list of subscriptions ([68f1d47](https://github.com/ellite/Wallos/commit/68f1d4757737de50622bb4b2aeb8f291dec62972))


### Bug Fixes

* limit name display, when sub has no logo to two lines ([68f1d47](https://github.com/ellite/Wallos/commit/68f1d4757737de50622bb4b2aeb8f291dec62972))
* use translations on the mobile menu ([68f1d47](https://github.com/ellite/Wallos/commit/68f1d4757737de50622bb4b2aeb8f291dec62972))

## 2.49.1 (2025-04-13)
### Bug Fixes

* version number ([eade2d9](https://github.com/ellite/Wallos/commit/eade2d9919e5d30e7be279f53e278fb746095762))

## 2.49.0 (2025-04-13)
### Features

* show name on mobile view when subscription has no logo ([9eb2907](https://github.com/ellite/Wallos/commit/9eb2907145297e3b7aac54dd5b51451d961f549a))
* show timezone on sendnotification cronjob on admin page ([9eb2907](https://github.com/ellite/Wallos/commit/9eb2907145297e3b7aac54dd5b51451d961f549a))
* use currencyConverter for notifications as well ([9eb2907](https://github.com/ellite/Wallos/commit/9eb2907145297e3b7aac54dd5b51451d961f549a))
* use symbol from db when currencyFormatter does not support the currency ([9eb2907](https://github.com/ellite/Wallos/commit/9eb2907145297e3b7aac54dd5b51451d961f549a))


### Bug Fixes

* date comparison check on sendnotifications cronjob ([9eb2907](https://github.com/ellite/Wallos/commit/9eb2907145297e3b7aac54dd5b51451d961f549a))
* emails with encryption set to none not working without ssl ([9eb2907](https://github.com/ellite/Wallos/commit/9eb2907145297e3b7aac54dd5b51451d961f549a))
* error when not setting custom headers for ntfy ([9eb2907](https://github.com/ellite/Wallos/commit/9eb2907145297e3b7aac54dd5b51451d961f549a))

## 2.48.1 (2025-03-27)
### Bug Fixes

* notifications would also be sent x days after subscription was due in some cases ([ba912a3](https://github.com/ellite/Wallos/commit/ba912a37d1a0d95401a38dabe8f98f29a6aa49db))

## 2.48.0 (2025-03-20)
### Features

* add update notification and release notes to the about page ([3e0e88d](https://github.com/ellite/Wallos/commit/3e0e88d6a2adc46c17773b09dd8684618c979711))
* increase privacy by not sending referrer to external urls ([3e0e88d](https://github.com/ellite/Wallos/commit/3e0e88d6a2adc46c17773b09dd8684618c979711))
* small layout change on the about page ([3e0e88d](https://github.com/ellite/Wallos/commit/3e0e88d6a2adc46c17773b09dd8684618c979711))

## 2.47.1 (2025-03-19)
### Bug Fixes

* small layout inconsistencies on the dashboard ([19d3067](https://github.com/ellite/Wallos/commit/19d30672b2635b6e79eaa6eb5c49100d7a27a63a))

## 2.47.0 (2025-03-19)
### Features

* add filter by renew type ([1bec973](https://github.com/ellite/Wallos/commit/1bec973803e0b3c00d2765bbf80447439127574d))
* add sort by renew type ([1bec973](https://github.com/ellite/Wallos/commit/1bec973803e0b3c00d2765bbf80447439127574d))
* add ukranian translation ([#756](https://github.com/ellite/Wallos/issues/756)) ([1bec973](https://github.com/ellite/Wallos/commit/1bec973803e0b3c00d2765bbf80447439127574d))
* remove "Wallos" text from calendar export ([1bec973](https://github.com/ellite/Wallos/commit/1bec973803e0b3c00d2765bbf80447439127574d))


### Bug Fixes

* ical trigger to spec RFC5545 ([1bec973](https://github.com/ellite/Wallos/commit/1bec973803e0b3c00d2765bbf80447439127574d))
* special chars on calendar exports ([1bec973](https://github.com/ellite/Wallos/commit/1bec973803e0b3c00d2765bbf80447439127574d))
* special chars on notifications ([1bec973](https://github.com/ellite/Wallos/commit/1bec973803e0b3c00d2765bbf80447439127574d))
* state filter not cleared by clear button ([1bec973](https://github.com/ellite/Wallos/commit/1bec973803e0b3c00d2765bbf80447439127574d))

## 2.46.1 (2025-03-06)
### Bug Fixes

* calculation of monthly cost progress graph ([#747](https://github.com/ellite/Wallos/issues/747)) ([77486ec](https://github.com/ellite/Wallos/commit/77486ec92c44b71f69e85b1eafb7f3a98c4a44c1))

## 2.46.0 (2025-02-22)
### Features

* sorting by category or payment method respects order from the settings page ([51b2272](https://github.com/ellite/Wallos/commit/51b22727bf5656a4a263519b5b56adfe6a2d12be))


### Bug Fixes

* access to tmp folder by www-data ([51b2272](https://github.com/ellite/Wallos/commit/51b22727bf5656a4a263519b5b56adfe6a2d12be))

## 2.45.2 (2025-02-05)
### Bug Fixes

* bug setting main currency for the first registered user ([c43b08a](https://github.com/ellite/Wallos/commit/c43b08aa4c45c907f82eb6afe37fd46aa5103654))
* deprecation message ([c43b08a](https://github.com/ellite/Wallos/commit/c43b08aa4c45c907f82eb6afe37fd46aa5103654))
* subscription progress above 100% for disabled subscriptions ([c43b08a](https://github.com/ellite/Wallos/commit/c43b08aa4c45c907f82eb6afe37fd46aa5103654))
* typo on czech translation ([c43b08a](https://github.com/ellite/Wallos/commit/c43b08aa4c45c907f82eb6afe37fd46aa5103654))
* use first currency on the list of currencies if user has not selected a main currency ([c43b08a](https://github.com/ellite/Wallos/commit/c43b08aa4c45c907f82eb6afe37fd46aa5103654))
* use gd if imagick is not available ([c43b08a](https://github.com/ellite/Wallos/commit/c43b08aa4c45c907f82eb6afe37fd46aa5103654))

## 2.45.1 (2025-01-28)
### Bug Fixes

* improve czech translation ([e2dc269](https://github.com/ellite/Wallos/commit/e2dc2696310159900c1f8fbe0a090e66b29b778d))
* improve japanese translation ([#713](https://github.com/ellite/Wallos/issues/713)) ([e2dc269](https://github.com/ellite/Wallos/commit/e2dc2696310159900c1f8fbe0a090e66b29b778d))
* improve traditional chinese translation ([e2dc269](https://github.com/ellite/Wallos/commit/e2dc2696310159900c1f8fbe0a090e66b29b778d))
* setting pgid and puid for the container ([e2dc269](https://github.com/ellite/Wallos/commit/e2dc2696310159900c1f8fbe0a090e66b29b778d))

## 2.45.0 (2025-01-19)
### Features

* add czech translations ([#701](https://github.com/ellite/Wallos/issues/701)) ([426fdfa](https://github.com/ellite/Wallos/commit/426fdfa5c79d32c7d5a0722a0590d39547cfd1fa))

## 2.44.1 (2025-01-19)
### Bug Fixes

* error setting date of last exchange rates update ([#699](https://github.com/ellite/Wallos/issues/699)) ([d2f68c4](https://github.com/ellite/Wallos/commit/d2f68c457e9b1328caf983ddc6e2827430855aa6))
