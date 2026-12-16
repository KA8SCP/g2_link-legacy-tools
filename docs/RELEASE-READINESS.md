# Dashboard production release qualification

Current published release: **v0.5.3**. See [v0.5.3 notes](releases/v0.5.3.md) and the [K2BWK existing-site upgrade acceptance](#v053-k2bwk-step-5f--post-upgrade-acceptance-testing-december-16-2026) below.

Historical stable release: **v0.5.2**, October 31, 2026. See [v0.5.2 notes](releases/v0.5.2.md). It promotes the activity fixes below and includes the isolated-tested fresh-site web-readiness gate. One operator-reported fresh installation has since passed web readiness and final HTTP deployment verification on CentOS 7/Apache. The operator subsequently confirmed browser acceptance on PC and a mobile device. Device/browser versions were not supplied. RF/remote activity and legacy-page continuity checks remain separate; live Nginx/FPM preflight qualification is also separate. Historical v0.5.0/v0.5.1 evidence below remains separately scoped.

Release date: October 27, 2026. Package version 0.5.0; stable tag v0.5.0. Production scope is the read-only dashboard and its install/update tooling for existing configured gateways. It is not a release of g2_link, DPlus, Icom software, MonLink, or an OS image.

## Operator evidence

| Environment | Reported/observed result |
| --- | --- |
| WB1GOF: CentOS 7, Apache/PHP 5.4 | Sparse-log fix returned HTTP 200 in 10.086 seconds; fresh Local RF event correctly associated DCS049 C and RPT1/RPT2. v0.5 candidate updater preserved callsign, timezone, paths and apache:apache ownership; hashes, PHP syntax, HTTP verification and transcript completed with exit 0. |
| W4CRL: AlmaLinux 9, nginx/PHP-FPM | Candidate updater installed the expected revision. Live page inspection confirmed W4CRL settings, W4CRL local records and incoming REF030 C activity. Operator confirmed the apparent cross-gateway data issue was legitimate shared reflector traffic. Existing ownership is nginx:nginx. |
| K2BWK: AlmaLinux 9.7, nginx/PHP-FPM | Prior dashboard updates were reported complete; g2_link logging append mode was verified. Existing ownership apache:nginx is retained by the updater. The v0.5.3 upgrade passed local technical acceptance on December 16; see the dedicated STEP 5F record below. |
| VE3TTT: CentOS 7, Apache/PHP 5.4 | First dashboard installation HTTP-verified after PHP installation and a full Apache restart. Correct footer/activity was confirmed. QSO_DETAILS was enabled by the administrator, DCS405 A activity verified, append logging corrected, rotation rule debug-validated. Latest updater-specific acceptance is not separately claimed. |
| iPhone, Android tablet, PC browsers | Operator reported successful display testing of the candidate dashboard, including the clarified activity presentation; light/dark display was also positively reviewed. Individual browser/OS versions were not supplied. |

Production reports apply to the tested candidate functionality. The stable promotion changes the package identifier and release-source selection; no production gateway is changed by publication. It does not imply every failure case was exercised on every live gateway.

## Automated and preview evidence

- PHP fixture checks cover site configuration, headers, source associations, archive/clock boundaries, sparse logs, invalid metadata and rendered page structure.
- Isolated Linux updater tests cover cancellation, simulated HTTP failure/rollback, saved-config byte preservation, existing ownership, installed manifest and unsafe input rejection. Intentional failure tests use temporary fixtures, not production gateways.
- Transcript tests cover stdout/stderr, private file mode, early prerequisite failure, exit status and private FIFO cleanup.
- Theme tests cover default light display, toggling, persistence, tab synchronization and blocked-storage fallback. Browser previews checked selected filters and light/dark appearance, including a phone-sized layout.
- Stable release selection rejects draft/prerelease/malformed metadata, records the selected source commit, and permits explicit tag/branch overrides.

## Remaining operational limits

- Real HTTP behavior still depends on the site's Apache/nginx/PHP routes, SELinux and source readability. The isolated updater HTTP failure test uses a substitute boundary.
- New installation requires existing g2_link/DPlus and a nonempty status feed. QSO_DETAILS=Y is needed for detailed g2_link history. The updater does not edit g2_link.cfg, cron or logrotate.
- Historical association coverage is conservative; missing/unsupported/ambiguous evidence remains Unknown, and a historical link is not proof of RF delivery. The stable v0.5.1 baseline supports confirmed DCS associations; the candidate below additionally supports the observed XRF/DExtra formats.
- External certificate renewal may overwrite nginx routes or install an incomplete chain. That independent script is not repaired by this release.
- The roughly ten-second WB1GOF page build is functional but remains a performance opportunity on legacy hardware/logs.
- Backup retention and transcript retention are administered locally. OS/PHP maintenance is outside this package.

Use TESTING.md for repeatable acceptance steps and UPDATING.md for deployment instructions. Future changes require their own regression and operator qualification rather than inheriting an unlimited production-ready claim.

## Activity-fix candidate qualification

Candidate 0.5.2-rc.2 includes XRF/DExtra history and a correction preventing
inbound-client expiry from invalidating reflector history. These activity fixes are promoted in stable v0.5.2; the reports below identify the exact candidate tested at each site.

| Site | Deployment evidence | Operator activity acceptance |
| --- | --- | --- |
| WL7CWI, CentOS/Apache PHP 5.4 | rc.1, commit 9fd743fa69ba; hashes/syntax/HTTP verified, exit 0 | XRF405 A missing activity resolved. rc.2 at this site not reported. |
| WB1GOF, CentOS/Apache PHP 5.4 | rc.2, commit 9dc673999be4; hashes/syntax/HTTP verified, exit 0 | DCS049 C history restored despite 1NFO client expiry; no reflector relink required. |
| K2BWK, AlmaLinux/nginx PHP-FPM | rc.2, same code commit; settings and apache:nginx ownership retained; exit 0 | Correct dashboard/activity confirmed. Individual transport coverage not separately supplied. |
| VE3TTT, CentOS/Apache | rc.2, same code commit; settings and apache:apache ownership retained; exit 0 | Correct dashboard/activity confirmed. Individual transport coverage not separately supplied. |
| VE7VIC, AlmaLinux 9.8/nginx PHP-FPM | rc.2, same code commit; America/Vancouver and apache:apache retained; exit 0 | Operator reports working XRF405 A on local C after enabling QSO_DETAILS=Y and restarting g2_link. New detailed headers observed. |

VE7VIC's initial 403 came from absent Nginx index/PHP routing; a scoped
dashboard route fixed it. Its native systemd g2_link unit already used append
for both output streams: no append-mode correction was needed. QSO_DETAILS was N
and was enabled by the administrator. Preserve this distinction from the
previous CentOS append-mode issue. The first post-restart stream preceded its
link announcement and may correctly remain excluded.

Local automated candidate results: 125 dashboard assertions passed on PHP
8.4.26, including DCS/XRF fixtures, wrong-source/IP rejection, missing/ambiguous
confirmation, archives, duplicates, real-timeout resets, inbound-client expiry
and rendered output. Runtime hashes and PHP syntax passed; GitHub CI passed on
the candidate before documentation finalization. Gateway syntax/HTTP results
are distinct from a full automated PHP 5.4 suite.

No claim is made that every case was exercised at every site. None of these
changes modifies g2_link.cfg, MonLink, DPlus or the Icom applications. Future
stable release/promotion and any remaining protocol coverage need explicit
tracking.

## v0.5.2 fresh-install gate

The complete Linux CI release suite passes for the new readiness tools, including rejection of raw PHP, wrong content, 403/502, redirects, network failures and CLI/web version mismatch, plus cleanup and legacy-file preservation. These automated cases use isolated boundaries. Separately, an operator-reported CentOS 7/Apache fresh installation passed the executed-PHP preflight and final HTTP deployment check. The gate leaves existing index.php files untouched and does not substitute for final deployed HTTP/RF checks. The reported fresh-install result includes PC/mobile browser acceptance but does not qualify every platform or replace transmission and legacy-page continuity checks.

## Post-v0.5.2 installation lessons

The current-tools improvement adds preflight-only operation, specific readiness
failure messages, an explicit PHP entry-point URL default, a separate directory
URL warning and an operator acceptance checklist. The v0.5.2 tag/release is
unchanged. New isolated regression cases cover capability/directory/source/error
distinctions, fresh and existing preflight-only cleanup, no deployment backups,
preserved site/legacy files and nonfatal short-URL failure.

Keep the existing first-install result scoped: CentOS 7/Apache web readiness,
deployment and PC/mobile browser acceptance were reported. Do not infer
RF/remote activity or legacy-page continuity from browser acceptance. W4CRL subsequently
completed the existing-site preflight recorded below.

## v0.5.3 development preflight on W4CRL

Operator-reported qualification on December 2, 2026 for commit
`672817c026aab7009f6dd908b92dc111740dde82`. W4CRL ran AlmaLinux 9.5
with Nginx/PHP-FPM and PHP 8.2.35 package release
`1.module_el9.8.0+329+e5668d75`. All 35 PHP security checks and the
wrapper, web-readiness and installer-transcript tests passed. Interactive
`--preflight-only` exited 0, and the fresh-site PHP probe was skipped
because the destination already had an entry point.

The before/after comparison found all 19 dashboard files and six service
baselines unchanged. Both dashboard URLs returned HTTP 200 before and after.
No deployment backup was created, temporary installer work was removed, and
the retained transcript was mode 0600, root:root. Production remained on v0.5.2.

Darren VK5ADL provided the EL9.9 package evidence. Subsequent VK5RWN field validation is recorded below. W4CRL exercised an existing deployment using an EL9.8 PHP module build.

## v0.5.3 field qualification on VK5RWN — December 4, 2026

Darren VK5ADL reported successful fresh-site preflight at commit
`eab2bf902bc59d183ce4eafed2c9d23437de8ca9` on AlmaLinux 9.9, with
php-cli, php-common and php-fpm 8.0.30-8.el9_9.2. The initial HTTP 301
was correctly rejected; a loopback-only Nginx listener on 127.0.0.1:8080
allowed the exact entry-point probe to pass with CLI/web PHP 8.0.30,
required capabilities, directory URL verification, cleanup and exit 0.
Transcript: `/var/log/g2-dashboard-install/install-20261204T055915Z.qTWzS7AC.log`.

Both services' stdout/stderr had O_APPEND enabled and no deleted log
descriptors. DPlus activity was current. Initially g2_link activity was
absent; Darren enabled QSO_DETAILS=Y and restarted only g2_link, then
confirmed the startup setting and actual QSO START/END records. The apache
PHP-FPM worker could read both logs and all three status HTML paths.
A separate temporary PHP test through the production HTTPS route returned
HTTP 200 and PHP 8.0.30; the test file and directory were removed.

Darren subsequently reported successful v0.5.3 installation, verified web
content and Nginx backups, external access to the root and /dashboard/ URLs,
legacy pages and gateway endpoints preserved, and gateway services untouched
by deployment. The deployed commit and installation transcript have not been
independently reviewed. Detailed RF/remote activity, timezone and mobile
acceptance remain to be confirmed. The AREG hostname has a certificate name
mismatch with the standard Icom *.dstargateway.org certificate; Darren subsequently recalled browser certificate errors before the unified
dashboard installation and reported no indication that the installation caused
the mismatch. This is operator recollection, not an independent comparison
of the pre-installation Nginx configuration. Treat certificate provisioning as site
administration, not an automatic installer change. Do not bypass TLS validation.

Thanks to Darren VK5ADL for the package evidence and field qualification.

## v0.5.3 K2BWK STEP 5F — Post-upgrade acceptance testing (December 16, 2026)

**Result: PASS — dashboard deployment and local technical acceptance.** Operator-supplied production console evidence at approximately 11:10 EST, following the official updater. This is an existing-site upgrade, not a fresh installation or a remote link-control test.

| Baseline | Value |
| --- | --- |
| Gateway | K2BWK, Icom G3.20 (`dstar_gw-3.20-1.el9.x86_64`) |
| Platform | AlmaLinux 9.7; Nginx/PHP-FPM 8.0.30; dashboard ownership apache:nginx |
| Upgrade | 0.5.2-rc.2 → **0.5.3**, exact published tag |
| Reviewed/installed source revision | `eab2bf902bc59d183ce4eafed2c9d23437de8ca9` |
| Native applications | DPlus 2.3d; g2_link 4.00; g2_lh/native dashboard v2.04a |
| Preflight | Official preflight-only run exited 0; existing entry point preserved; checksums, PHP syntax and existing local HTTP routes passed |
| Deployment | Official updater completed successfully; saved site configuration retained byte for byte |

### Acceptance evidence

| STEP 5F check | Observed outcome |
| --- | --- |
| Installed identity | PASS — version 0.5.3; recorded build revision matches the reviewed release |
| Local production HTTPS | PASS — HTTP 200, TLS verification result 0; unified entry point rendered in 3.49 s |
| Required rendered content | PASS — K2BWK, 0.5.3, Unified Last Heard, RF Command Reference, Remote Users, Software & Sources |
| PHP diagnostics | PASS — no matching diagnostic output in the response |
| Legacy and unified routes | PASS — all five returned HTTP 200 with successful TLS verification (see below) |
| Reflector link continuity | PASS — B remained linked to REF030 B; C remained linked to REF010 C; no g2_link reflector connection reported |
| Status source freshness | PASS — DPlus status and native g2_link dashboard freshly updated; empty RPT_STATUS.txt was freshly updated. DPlus log was current; g2_link log had not advanced since its last restart (no live g2_link traffic tested) |
| Native dashboard | PASS — native fs.html identifies Dashboard v2.04a; native daemon version remained 4.00 |
| Activity configuration | PASS — QSO_DETAILS=Y found in configuration; live post-upgrade QSO/association testing not performed |
| Protected files | PASS — g2_link, g2_link.cfg, g2_lh, g2_lh.cpp, MonLink, nginx.conf and dashboard.local.php matched their pre-upgrade checksums |
| Rollback archive | PASS — official private archive existed and passed archive-integrity verification; a live rollback was not required |
| Service continuity | PASS — g2_link process, start timestamp and restart count (2049) unchanged through the upgrade |

Local HTTPS route times from the acceptance transcript (seconds, approximate):

| Route | HTTP | TLS verification result | Time |
| --- | ---: | ---: | ---: |
| / | 200 | 0 | 0.019 |
| /status.html | 200 | 0 | 0.021 |
| /fs.html | 200 | 0 | 0.020 |
| /dashboard/ | 200 | 0 | 3.299 |
| /dashboard/index.php | 200 | 0 | 3.251 |

The local HTTPS requests used the gateway's production hostname resolved to loopback with certificate validation enabled. The official rollback archive was retained outside the document root under `/var/backups/g2-dashboard/`.

### Remaining qualification and separate maintenance

- External browser reachability, desktop/mobile visual checks, timezone and fresh RF/remote activity comparisons are not established by this console test.
- The published v0.5.3 unified dashboard still truncates the alphabetic suffix of the native g2_lh version in its display (v2.04 rather than v2.04a). A corrected parser passed an offline regression test; it was not applied to the tagged package.
- Robert VY1RG's g2_lh v2.04a patch was separately validated in an isolated network namespace and installed on December 14. The legacy crash was reproduced in the test; the patched candidate produced HTML successfully. The native g2_lh dashboard continued to refresh, and no subsequent g2_lh core dumps were reported through the December 16 stability check.
- Two independent native **g2_link** SIGSEGV events were observed before the dashboard upgrade, on December 15 and 16. They are not g2_lh crashes and are not fixed by the Unified Dashboard update. The service was active and stable during deployment with no additional restart observed in STEP 5F. Track daemon diagnosis and future reflector-control qualification separately.
- Remote link management proposed for v0.6.0 was neither deployed nor tested by this upgrade. The v0.5.3 dashboard remains read-only.

Use the repeatable [STEP 5F acceptance checklist](TESTING.md#step-5f--post-upgrade-acceptance-testing) on other gateways. Site-specific results must not be generalized to untested platforms or all radio/linking functions.
