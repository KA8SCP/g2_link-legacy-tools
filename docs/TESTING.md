# Release and gateway acceptance tests

v0.5.1 release checks also run `tests/php-security-test.php` and `tests/php-security-test.sh`: fixed/vulnerable package boundaries, vendor/mixed/alternate runtime rejection, CLI ownership, stale worker detection, and initial-install failure before deployment. Existing updates deliberately skip the initial-install gate. Test custom web runtime routing separately; package fixtures do not establish it.

For stable v0.5.1, current production/operator evidence is in RELEASE-READINESS.md. Earlier qualification notes below are historical; they do not override that record.

Run `bash scripts/check-release.sh` in a release checkout. It verifies shell syntax, runtime hashes, PHP syntax/fixtures, transcript lifecycle, updater cancellation/rollback/configuration preservation and theme behavior. Node.js is a development-test dependency only. Fixtures use temporary paths and never change production gateways. The updater test substitutes its HTTP boundary, so passing automation alone does not qualify every real web setup.

The latest-release selector is tested to accept a published stable tag and reject drafts, prereleases and incomplete metadata. Optional --ref overrides select a reviewed tag or branch. Verify actual release discovery after publication without disabling TLS verification.

## Repeatable site acceptance

1. Record OS, PHP CLI/web versions, web worker/group, source paths, source commit and gateway callsign.
2. Confirm g2_link/DPlus already operate, QSO_DETAILS is enabled where detailed history is needed, status feeds are nonempty/readable, and the chosen URL renders PHP.
3. For an upgrade confirm the saved callsign/timezone/paths and ownership are preserved. For a new site enter its identity explicitly.
4. Review the summary; keep the transcript and rollback record. Verify HTTP success, footer version/revision and no unexpected gateway-service changes.
5. Compare a fresh Local RF transmission and remote/reflector activity with the native feeds/logs. Check RPT1/RPT2, suffix, source label and conservative Unknown associations.
6. Check filters/selected state, dark/light persistence, RF-reference panel and desktop/mobile presentation.
7. Exercise intentional cancellation, missing prerequisites, hash failure, unreadable inputs, unsafe paths/symlinks, failed HTTP rollback and backup restoration on an isolated test system rather than a working gateway.
8. Check archive continuity, clock/restart boundaries, sparse logs and copytruncate/append interaction. Actual rotation scheduling remains locally administered.

## STEP 5F — Post-upgrade acceptance testing

Run these checks after each **successful dashboard-only upgrade**, before declaring the site accepted. Capture a pre-upgrade baseline first (dashboard configuration and protected gateway-file checksums, current service state, link status and source freshness). Retain the installer transcript and rollback record. These checks are read-only; do not restart a gateway service, issue an RF/link command, change a timer or edit web configuration to make a check pass.

| Check | Acceptance criterion |
| --- | --- |
| Installed identity | `dashboard_release.php` and `dashboard-build.json` match the intended version and reviewed source revision; the rendered footer agrees. |
| HTTPS/PHP | Correct production hostname; certificate validation succeeds; actual dashboard returns HTTP 200 and renders PHP, not source code or an unrelated proxy page. |
| Required dashboard content | Correct gateway callsign, expected version, Unified Last Heard, RF Command Reference, Remote Users, Software & Sources; no PHP warnings, fatal errors or parse errors in the response. |
| Legacy route continuity | Existing root, DPlus status and native g2_link pages still work; verify both the unified dashboard directory and explicit PHP entry point. Adapt the legacy paths to the site. |
| Link continuity | Compare current DPlus and g2_link link state to the pre-upgrade baseline; no unexpected changes attributable to the upgrade. Do not infer RF idle from an empty g2_link status file. |
| Source freshness | Check configured status HTML, native dashboard, and both logs against their expected update cadence. A quiet log may legitimately have an older timestamp; investigate stale status independently. |
| Activity prerequisites | Read the native dashboard version and check `QSO_DETAILS=Y` in the configuration used by g2_link. Verify it is active and real QSO records appear when traffic is available. |
| Protected files | Compare saved SHA-256 baselines: g2_link executable/config, g2_lh executable/source if present, MonLink executable if present, applicable web-server configuration, and `dashboard.local.php`. Existing ownership and settings must be preserved. |
| Rollback | Confirm the updater's private, outside-web-root archive exists and is readable as an archive; retain its path and transcript. Archive integrity is not proof of a live restore. Exercise restoration separately on an isolated system. |
| Service continuity | Compare service states and, where supported, g2_link MainPID, restart counter and start timestamp. A pre-existing service fault is recorded separately; never claim that a dashboard upgrade repairs the gateway daemon. |

### Example local HTTPS verification (Nginx/Icom G3.20)

Use the site's actual hostname, routes, installed version and configured filesystem paths. On a gateway with a production TLS listener on loopback and a valid certificate for its hostname, run as the administrator:

```bash
(
set -euo pipefail
umask 077
HOST="your-gateway.dstargateway.org"  # replace with the actual TLS hostname
APP="/var/www/html/dashboard"
EXPECTED_VERSION="0.5.3"              # replace with the installed release
EXPECTED_CALLSIGN="YOURCALL"          # replace with the gateway callsign
BODY=$(mktemp)
trap 'rm -f -- "$BODY"' EXIT

cat "$APP/dashboard_release.php" "$APP/dashboard-build.json"
for ROUTE in / /status.html /fs.html /dashboard/ /dashboard/index.php; do
    RESULT=$(curl --fail --silent --show-error --max-time 60 \
        --resolve "$HOST:443:127.0.0.1" \
        --output "$BODY" \
        --write-out '%{http_code} %{ssl_verify_result}' \
        "https://$HOST$ROUTE")
    printf '%s: HTTP/TLS %s\n' "$ROUTE" "$RESULT"
    test "$RESULT" = "200 0"
    case "$ROUTE" in
        /dashboard/|/dashboard/index.php)
            for MARKER in "$EXPECTED_CALLSIGN" "$EXPECTED_VERSION" \
                "Unified Last Heard" "RF Command Reference" \
                "Remote Users" "Software &amp; Sources"; do
                grep -Fq -- "$MARKER" "$BODY"
            done
            if grep -Eiq '(<\?php|Fatal error:|Parse error:|Warning:)' "$BODY"; then
                echo "Unexpected PHP source or diagnostic output"
                exit 1
            fi
            ;;
    esac
done
echo "PASS: local HTTPS and expected dashboard content"
)
```

This checks the local production virtual host with normal certificate validation and the correct TLS hostname. Never use `curl -k`. A site without this loopback TLS route must use its own trusted verification route. Local HTTPS is distinct from external/router reachability; verify the public URL separately from a remote browser.

Complete the remaining table items using the site's pre-upgrade baseline and paths. Record outcomes as **PASS**, **FAIL**, or **Not tested**. Browser appearance (desktop/mobile, filters and theme), actual Local RF and remote/reflector traffic, and external access are separate acceptance checks; do not infer them from HTTP status or static content alone. If any required deployment check fails, investigate and use the documented [rollback procedure](ROLLBACK.md) as appropriate.

A completed production example is recorded in [K2BWK v0.5.3 acceptance](RELEASE-READINESS.md#v053-k2bwk-step-5f--post-upgrade-acceptance-testing-december-16-2026).

## Historical qualification notes
# Release and gateway acceptance tests

Run `bash scripts/check-release.sh` in a release checkout. It checks Bash syntax, all runtime checksums, PHP syntax and isolated PHP fixtures. The fixtures verify W4CRL-specific local header parsing, timezone conversion, duplicate ambiguity, archive continuity, restart clearing, independent suffixes, M17 and DPlus header applicability. They do not change live files or read real gateway logs.

Before qualifying an installer release on CentOS 7/PHP 5.4 and AlmaLinux 9:

1. Verify first installation into a new directory and v0.4 upgrade with an outside-web-root rollback archive.
2. Confirm web-user input readability, SELinux labeling and PHP rendering through the actual web server and PHP worker configuration.
3. Check missing-input handling, cancelled approval, hash failure, unreadable input, existing destination symlink and failed HTTP rollback.
4. Confirm local RF and reflector activity, DPlus connected hotspot, g2_link Software Clients and last-heard separation.
5. Confirm NXDN/P25/DMR/M17 suffixes preserve independent streams; transmitted messages remain separate.
6. Check midnight DPlus transition uncertainty, DPlus restart sessions and weekly archive recovery.
7. Check g2_link daily copytruncate, overlapping archives, missing archive days, re-link/restart and non-DCS replacement. Unknown associations must not be guessed.
8. Expand RF Command Reference in desktop/mobile layouts and verify its position above Remote Users.
9. Record site, OS, PHP CLI/web versions, checked commit, input/logrotate layout and test outcomes. Verify the backup restores the previous site.

WB1GOF production tests before portability are recorded in CHANGELOG.md. New installer acceptance and W4CRL deployment remain pending until observed on the gateways.

Portable-package checks, October 12: all PHP files pass PHP 8.4.26 CLI syntax checks; 15 isolated fixtures pass, including W4CRL page-title/RF-reference rendering. Bash 5.2 syntax validation passes for all scripts. WB1GOF also passed the full release checksum, syntax and 15-fixture check on PHP 5.4. Linux installer/rollback acceptance remains pending. W4CRL reports AlmaLinux 9.5, PHP 8.2.33 and PHP-FPM workers running as nginx; its upgrade remains pending.

## Mandatory prerequisite gate

On an isolated Linux test system, verify missing/non-executable g2_link, missing/empty status HTML and an alternate valid executable/status path. Failed cases must exit before PHP checks, Git downloads, backup creation and web deployment. For a qualifying case confirm subsequent PHP prerequisites are reached and the binary is never executed. Confirm no gateway or web service configuration changes. These new behavioral cases await Linux qualification; local Bash is unavailable in the Windows workspace.


## 0.5.0-rc.1 qualification

Automated checks now exercise transcript stdout/stderr, mode 0600, success/failure exit status and the actual early g2_link prerequisite failure in an isolated directory, plus footer version and invalid/missing build metadata. Before a stable release, confirm transcript capture on CentOS 7/Bash 4/PHP 5.4 and AlmaLinux, including cancellation, completed installation and HTTP rollback. Verify footer revision matches install records and no transcript is web-served. The administrator reported sparse-log dashboard upgrades on all three gateways and a fresh WB1GOF local RF association test; this does not complete every acceptance case above.
