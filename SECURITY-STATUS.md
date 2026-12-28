# Security status

Known vulnerabilities in **main**: its lock files, and the `:dev` image built from it,
found by `composer audit`, `npm audit` and [Trivy](https://trivy.dev). A release carries
this file as it was when it was tagged. Written every week by
[a scheduled workflow](.github/workflows/security-status.yml) - do not edit by hand.

Updated: 2026-12-28 13:52 UTC

Main at: `bed2fbf`

| Source | Critical | High | Medium | Low | Unknown |
|--------|---------:|-----:|-------:|----:|--------:|
| PHP · ci4/composer.lock | 0 | 1 | 10 | 6 | 14 |
| JavaScript · vue/package-lock.json | 2 | 3 | 6 | 0 | 0 |
| Image · 4spaces/kubernetes-service-orchestrator:dev | 91 | 149 | 185 | 86 | 6 |

## PHP · ci4/composer.lock

*abandoned: vierbergenlars/php-semver*

| Severity | Id | Package | Installed | Fix | Title |
|----------|----|---------|-----------|-----|-------|
| high | [GHSA-jxpx-53gf-mvvw](https://github.com/guzzle/guzzle/security/advisories/GHSA-jxpx-53gf-mvvw) | guzzlehttp/guzzle | 7.15.5 | not >=7.0.0,<7.19.1 | Proxy request header used as the HTTP proxy on CLI application servers |
| medium | [CVE-2026-145047](https://github.com/guzzle/guzzle/security/advisories/GHSA-hpvq-6rrx-pc47) | guzzlehttp/guzzle | 7.15.5 | not <7.16.3 | Malformed bracketed host can bypass host-based checks |
| medium | [CVE-2026-145603](https://github.com/guzzle/guzzle/security/advisories/GHSA-q8h8-pjjq-cq2h) | guzzlehttp/guzzle | 7.15.5 | not <7.16.5 | Malformed proxy URL can silently bypass the configured proxy |
| medium | [GHSA-jwvc-hj95-82hh](https://github.com/guzzle/psr7/security/advisories/GHSA-jwvc-hj95-82hh) | guzzlehttp/psr7 | 2.13.1 | not <2.13.4 | Host confusion via incomplete bracketed host validation |
| medium | [GHSA-jc37-9g3x-w3p6](https://github.com/KnpLabs/php-github-api/security/advisories/GHSA-jc37-9g3x-w3p6) | knplabs/github-api | v3.16.1 | not <=3.16.1 | Authentication sent to origins other than the GitHub API |
| medium | [GHSA-mv4f-4h5g-62q7](https://github.com/KnpLabs/php-github-api/security/advisories/GHSA-mv4f-4h5g-62q7) | knplabs/github-api | v3.16.1 | not <=3.16.1 | Path traversal through unencoded URL path parameters allows API requests to be redirected to other resources |
| medium | [CVE-2026-140253](https://github.com/CarbonPHP/carbon/security/advisories/GHSA-5m4p-gmwq-gpww) | nesbot/carbon | 2.73.0 | not >=1.25.0,<=3.15.1 | CarbonInterval::fromString() takes quadratic time in the number of parts (CPU exhaustion from a long duration string) |
| medium | [CVE-2026-141398](https://github.com/CarbonPHP/carbon/security/advisories/GHSA-2v85-79j8-g549) | nesbot/carbon | 2.73.0 | not >=2.0.0,<=3.15.1 | isoFormat() and translatedFormat() take quadratic time in the length of the format string |
| medium | [GHSA-5cvh-686p-h46c](https://github.com/CarbonPHP/carbon/security/advisories/GHSA-5cvh-686p-h46c) | nesbot/carbon | 2.73.0 | not <3.17.0 | Quadratic CPU time in Carbon::translateTimeString() when parsing long localized dates and durations |
| medium | [GHSA-c864-42vw-6fh2](https://github.com/php-http/client-common/security/advisories/GHSA-c864-42vw-6fh2) | php-http/client-common | 2.7.3 | not <=2.8.0 | CookiePlugin accepts Set-Cookie headers for unrelated domains |
| medium | [GHSA-3586-q26c-8wh6](https://github.com/php-http/message/security/advisories/GHSA-3586-q26c-8wh6) | php-http/message | 1.16.2 | not <=1.16.2 | Cookie::matchDomain() matches unrelated domains, which can leak cookies |

<details><summary>20 low or unknown</summary>

| Severity | Id | Package | Installed | Fix | Title |
|----------|----|---------|-----------|-----|-------|
| low | [CVE-2026-145096](https://github.com/guzzle/guzzle/security/advisories/GHSA-gqx6-m769-3x35) | guzzlehttp/guzzle | 7.15.5 | not <7.16.3 | URI fragments disclosed in stream handler request targets |
| low | [CVE-2026-156108](https://github.com/guzzle/guzzle/security/advisories/GHSA-fhrc-5gm6-wm85) | guzzlehttp/guzzle | 7.15.5 | not >=7.3.0,<7.17.1 | Proxy credentials disclosed to tunneled origins by the stream handler |
| low | [GHSA-q8xj-qg45-4pvq](https://github.com/guzzle/guzzle/security/advisories/GHSA-q8xj-qg45-4pvq) | guzzlehttp/guzzle | 7.15.5 | not <7.17.4 | Response header lines misread as separate headers |
| low | [GHSA-3hfg-7jjg-93f8](https://github.com/CarbonPHP/carbon/security/advisories/GHSA-3hfg-7jjg-93f8) | nesbot/carbon | 2.73.0 | not <3.17.0 | CarbonInterval::createFromFormat() takes quadratic time in format/interval length (CPU exhaustion) — residual sibling o… |
| low | [GHSA-3jfq-76j9-qmgg](https://github.com/phpdotenv/phpdotenv/security/advisories/GHSA-3jfq-76j9-qmgg) | vlucas/phpdotenv | v5.7.0 | not >=4.0.0,<5.8.1 | Nested variable references can consume excessive CPU time in vlucas/phpdotenv |
| low | [GHSA-v37r-475v-c294](https://github.com/phpdotenv/phpdotenv/security/advisories/GHSA-v37r-475v-c294) | vlucas/phpdotenv | v5.7.0 | not >=3.0.0,<5.8.1 | Multiline values can consume excessive CPU time in vlucas/phpdotenv |
| unknown | [codeigniter4/framework/2026-12-06-1.yaml](https://github.com/codeigniter4/CodeIgniter4/security/advisories/GHSA-pjqh-8… | codeigniter4/framework | v4.7.6 | not <4.7.7 | Auto Routing (Improved) bypasses route filters and access restrictions (see GHSA-pjqh-8mjx-prv5) |
| unknown | [codeigniter4/framework/2026-12-06-10.yaml](https://github.com/codeigniter4/CodeIgniter4/security/advisories/GHSA-r6ww-… | codeigniter4/framework | v4.7.6 | not <4.7.7 | Double decoding of URI paths bypasses dot-segment normalization (see GHSA-r6ww-xrh2-fhv4) |
| unknown | [codeigniter4/framework/2026-12-06-11.yaml](https://github.com/codeigniter4/CodeIgniter4/security/advisories/GHSA-fwrw-… | codeigniter4/framework | v4.7.6 | not <4.7.7 | SQL injection via positional bind placeholders in backslash-escaped string literals (see GHSA-fwrw-3m6c-cwjh) |
| unknown | [codeigniter4/framework/2026-12-06-12.yaml](https://github.com/codeigniter4/CodeIgniter4/security/advisories/GHSA-xvgh-… | codeigniter4/framework | v4.7.6 | not <4.7.7 | Quadratic backtracking in numeric and decimal validation rules can cause denial of service (see GHSA-xvgh-pg9q-6xg7) |
| unknown | [codeigniter4/framework/2026-12-06-13.yaml](https://github.com/codeigniter4/CodeIgniter4/security/advisories/GHSA-9mvf-… | codeigniter4/framework | v4.7.6 | not <4.7.7 | Oversized Unicode domains can cause denial of service in email validation (see GHSA-9mvf-vfhw-368r) |
| unknown | [codeigniter4/framework/2026-12-06-2.yaml](https://github.com/codeigniter4/CodeIgniter4/security/advisories/GHSA-5pj5-5… | codeigniter4/framework | v4.7.6 | not <4.7.7 | View Parser escaping context leak allows cross-site scripting (XSS) (see GHSA-5pj5-5pv5-6237) |
| unknown | [codeigniter4/framework/2026-12-06-3.yaml](https://github.com/codeigniter4/CodeIgniter4/security/advisories/GHSA-v2qp-3… | codeigniter4/framework | v4.7.6 | not <4.7.7 | Cross-site scripting in auto_link() via unsafe URL schemes and attribute injection (see GHSA-v2qp-3j3v-5gm5) |
| unknown | [codeigniter4/framework/2026-12-06-4.yaml](https://github.com/codeigniter4/CodeIgniter4/security/advisories/GHSA-q5rv-w… | codeigniter4/framework | v4.7.6 | not <4.7.7 | Client IP spoofing via X-Forwarded-For behind trusted proxies (see GHSA-q5rv-ww9h-ff7h) |
| unknown | [codeigniter4/framework/2026-12-06-5.yaml](https://github.com/codeigniter4/CodeIgniter4/security/advisories/GHSA-364h-j… | codeigniter4/framework | v4.7.6 | not <4.7.7 | Unauthenticated session forgery through a race in the file session handler (see GHSA-364h-j8x6-x34x) |
| unknown | [codeigniter4/framework/2026-12-06-6.yaml](https://github.com/codeigniter4/CodeIgniter4/security/advisories/GHSA-rfhq-c… | codeigniter4/framework | v4.7.6 | not >=4.5.0,<4.7.7 | Method-specific security filters bypassed by non-uppercase HTTP methods (see GHSA-rfhq-c8m5-9pcq) |
| unknown | [codeigniter4/framework/2026-12-06-7.yaml](https://github.com/codeigniter4/CodeIgniter4/security/advisories/GHSA-pvrx-9… | codeigniter4/framework | v4.7.6 | not <4.7.7 | SMTP command injection via CR/LF in recipient addresses (see GHSA-pvrx-9g2r-72cc) |
| unknown | [codeigniter4/framework/2026-12-06-8.yaml](https://github.com/codeigniter4/CodeIgniter4/security/advisories/GHSA-844g-v… | codeigniter4/framework | v4.7.6 | not >=4.3.0,<4.7.7 | SQL injection in deleteBatch() through an inline-escaped WHERE value (see GHSA-844g-vp44-q5q7) |
| unknown | [codeigniter4/framework/2026-12-06-9.yaml](https://github.com/codeigniter4/CodeIgniter4/security/advisories/GHSA-c588-m… | codeigniter4/framework | v4.7.6 | not >=4.4.0,<4.7.7 | Wildcard validation may include unvalidated data in getValidated() (see GHSA-c588-m3r4-fr4j) |
| unknown | [grpc/grpc/2026-10-28-1.yaml](https://github.com/grpc/grpc/security/advisories/GHSA-gvrc-7wf9-p7hg) | grpc/grpc | 1.82.0 | not <1.84.1 | gRPC PHP: bundled CA store trusts compromised eMudhra intermediate CAs |

</details>

## JavaScript · vue/package-lock.json

| Severity | Id | Package | Installed | Fix | Title |
|----------|----|---------|-----------|-----|-------|
| critical | [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) | cross-spawn | 7.0.6 | not >=7.0.0 <7.1.0 | cross-spawn: Command injection on Windows when spawning batch files |
| critical | [GHSA-p4f5-76q4-ffq7](https://github.com/advisories/GHSA-p4f5-76q4-ffq7) | vite | 8.3.6 | not >=8.3.0 <8.3.7 | Vite: Network-exposed development server permits remote code execution |
| high | [GHSA-6746-99mh-37fc](https://github.com/advisories/GHSA-6746-99mh-37fc) | axios | 1.20.0 | not >=1.7.6 <1.21.0 | axios: Prototype-polluted unsubscribe causes an uncaught exception in fetch signal cleanup |
| high | [GHSA-m6qr-m48x-3xhh](https://github.com/advisories/GHSA-m6qr-m48x-3xhh) | cross-spawn | 7.0.6 | not >=7.0.4 <7.1.0 | cross-spawn: Argument injection on Windows via backslashes before a double quote |
| high | [GHSA-w3gc-668g-rf8f](https://github.com/advisories/GHSA-w3gc-668g-rf8f) | cross-spawn | 7.0.6 | not >=7.0.0 <7.1.1 | cross-spawn: Command injection on Windows when the command is not a plain program name or path |
| medium | [GHSA-26pv-57r2-4g6r](https://github.com/advisories/GHSA-26pv-57r2-4g6r) | axios | 1.20.0 | not >=1.0.0 <1.22.0 | Axios: allowAbsoluteUrls bypass can redirect requests from a slash-only baseURL |
| medium | [GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4) | glob | 11.1.0 | not >=9.0.0 <13.0.7 | Glob: AbortSignal cancellation bypass allows post-timeout filesystem traversal |
| medium | [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4) | minimatch | 10.2.6 | not >=7.4.0 <=11.0.7 | minimatch: minimatch.escape() output matches more or less than the literal input |
| medium | [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249) | minimatch | 10.2.6 | not >=7.0.0 <11.0.1 | minimatch has potential denial of service via globparts amplification |
| medium | [GHSA-rfgr-cjwv-66j6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6) | semver | 6.3.1 | not >=6.0.0 <6.3.2 | node-semver has Regular Expression Denial of Service (ReDoS) in range parsing |
| medium | [GHSA-6jpm-p5cq-9q44](https://github.com/advisories/GHSA-6jpm-p5cq-9q44) | terser | 5.31.3 | not >=5.0.0 <5.51.3 | Terser: Input sourcemap sourcesContent leaks, revealing input source code |

## Image · 4spaces/kubernetes-service-orchestrator:dev

*built from 48289e0 - behind main, whose latest push is not built yet · alpine 3.24.4 · 4spaces/kubernetes-service-orchestrator@sha256:47c41427201a36e15e163d0583f1aa3b3f8f660db24edd74070d69ce2ae59b5e*

| Severity | Id | Package | Installed | Fix | Title |
|----------|----|---------|-----------|-----|-------|
| critical | [CVE-2026-119618](https://avd.aquasec.com/nvd/cve-2026-119618) | apache2 | 2.4.69-r0 | 2.4.71-r0 | httpd:2.4/mod_http2: mod_http2: httpd: Remote code execution in mod_http2 |
| critical | [CVE-2026-137827](https://avd.aquasec.com/nvd/cve-2026-137827) | apache2 | 2.4.69-r0 | 2.4.72-r0 | mod_http2: httpd: mod_http2: race condition in host name lookups can lead to heap corruption and possible RCE |
| critical | [CVE-2026-58016](https://avd.aquasec.com/nvd/cve-2026-58016) | glib | 2.88.1-r1 | 2.88.4-r1 | glib: integer underflow in gio/gdbusintrospection.c via "g_dbus_node_info_new_for_xml" |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-apache2 | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-apache2 | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-apache2 | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-apache2 | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-bcmath | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-bcmath | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-bcmath | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-bcmath | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-calendar | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-calendar | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-calendar | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-calendar | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-common | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-common | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-common | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-common | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-ctype | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-ctype | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-ctype | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-ctype | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-curl | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-curl | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-curl | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-curl | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-gd | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-gd | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-gd | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-gd | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-gmp | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-gmp | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-gmp | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-gmp | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-intl | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-intl | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-intl | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-intl | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-mbstring | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-mbstring | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-mbstring | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-mbstring | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-mysqli | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-mysqli | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-mysqli | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-mysqli | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-mysqlnd | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-mysqlnd | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-mysqlnd | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-mysqlnd | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-openssl | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-openssl | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-openssl | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-openssl | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-pdo | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-pdo | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-pdo | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-pdo | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-pdo_mysql | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-pdo_mysql | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-pdo_mysql | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-pdo_mysql | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-posix | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-posix | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-posix | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-posix | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-session | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-session | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-session | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-session | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-simplexml | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-simplexml | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-simplexml | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-simplexml | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-tokenizer | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-tokenizer | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-tokenizer | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-tokenizer | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-xml | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-xml | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-xml | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-xml | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-xmlwriter | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-xmlwriter | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-xmlwriter | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-xmlwriter | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| critical | [CVE-2026-115560](https://avd.aquasec.com/nvd/cve-2026-115560) | php85-zip | 8.5.12-r0 | 8.5.13-r0 | php: Session serializer mismatch can lead to remote code execution |
| critical | [CVE-2026-126714](https://avd.aquasec.com/nvd/cve-2026-126714) | php85-zip | 8.5.12-r0 | 8.5.13-r0 | php: Partially overwritten session files can lead to remote code execution |
| critical | [CVE-2026-129289](https://avd.aquasec.com/nvd/cve-2026-129289) | php85-zip | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM request smuggling through an unread HTTP request body) |
| critical | [CVE-2026-129496](https://avd.aquasec.com/nvd/cve-2026-129496) | php85-zip | 8.5.12-r0 | 8.5.13-r0 | php: Timezone cache use-after-free can lead to remote  code execution |
| high | [CVE-2026-106023](https://avd.aquasec.com/nvd/cve-2026-106023) | apache2 | 2.4.69-r0 | 2.4.71-r0 | mod_md: httpd: Denial of Service via NULL pointer dereference in mod_md |
| high | [CVE-2026-121991](https://avd.aquasec.com/nvd/cve-2026-121991) | apache2 | 2.4.69-r0 | 2.4.72-r0 | httpd: mod_ssl: use after free affecting ssl_callback_SSLVerify with per-directory SSLVerifyClient |
| high | [CVE-2026-130807](https://avd.aquasec.com/nvd/cve-2026-130807) | apache2 | 2.4.69-r0 | 2.4.72-r0 | httpd: mod_ssl UAF in connection shutdown with HTTP/2 |
| high | [CVE-2026-138782](https://avd.aquasec.com/nvd/cve-2026-138782) | apache2 | 2.4.69-r0 | 2.4.72-r0 | mod_http2: mod_http2 method pseudo-header NULL pointer dereference |
| high | [CVE-2026-141404](https://avd.aquasec.com/nvd/cve-2026-141404) | apache2 | 2.4.69-r0 | 2.4.72-r0 | mod_http2: mod_http2 assertion in stream setup |
| high | [CVE-2026-124747](https://avd.aquasec.com/nvd/cve-2026-124747) | busybox | 1.37.0-r31 | 1.37.0-r35 | busybox: Heap buffer overflow in wget FTP resume when the resume offset exceeds the reported file size |
| high | [CVE-2026-140044](https://avd.aquasec.com/nvd/cve-2026-140044) | busybox | 1.37.0-r31 | 1.37.0-r32 | busybox: BusyBox: Information disclosure via unconfigured HTTP daemon document root |
| high | [CVE-2026-38754](https://avd.aquasec.com/nvd/cve-2026-38754) | busybox | 1.37.0-r31 | 1.37.0-r33 | busybox: Busybox: Denial of Service via heap overflow in ifsbreakup() function |
| high | [CVE-2026-124747](https://avd.aquasec.com/nvd/cve-2026-124747) | busybox-binsh | 1.37.0-r31 | 1.37.0-r35 | busybox: Heap buffer overflow in wget FTP resume when the resume offset exceeds the reported file size |
| high | [CVE-2026-140044](https://avd.aquasec.com/nvd/cve-2026-140044) | busybox-binsh | 1.37.0-r31 | 1.37.0-r32 | busybox: BusyBox: Information disclosure via unconfigured HTTP daemon document root |
| high | [CVE-2026-38754](https://avd.aquasec.com/nvd/cve-2026-38754) | busybox-binsh | 1.37.0-r31 | 1.37.0-r33 | busybox: Busybox: Denial of Service via heap overflow in ifsbreakup() function |
| high | [CVE-2026-116591](https://avd.aquasec.com/nvd/cve-2026-116591) | github.com/klauspost/compress | v1.20.1 | 1.20.2 | github.com/klauspost/compress/zstd: klauspost/compress: Denial of Service via crafted zstd compressed input |
| high | [CVE-2026-97044](https://avd.aquasec.com/nvd/cve-2026-97044) | go | 1.26.10-r0 | 1.26.12-r0 | net/http: golang: golang: Denial of Service via unrestricted DNS label length in Unicode hostname conversion |
| high | [CVE-2026-97048](https://avd.aquasec.com/nvd/cve-2026-97048) | go | 1.26.10-r0 | 1.26.12-r0 | A maliciously-crafted Content-Type or Content-Disposition header could ... |
| high | [CVE-2026-97049](https://avd.aquasec.com/nvd/cve-2026-97049) | go | 1.26.10-r0 | 1.26.12-r0 | A Content-Disposition header containing a small field and/or file name ... |
| high | [CVE-2026-97050](https://avd.aquasec.com/nvd/cve-2026-97050) | go | 1.26.10-r0 | 1.26.12-r0 | When using the ReportErrorsWithLegacySemantics(true) option (always se ... |
| high | [CVE-2026-97053](https://avd.aquasec.com/nvd/cve-2026-97053) | go | 1.26.10-r0 | 1.26.12-r0 | Under certain circumstances, an HTTPS proxy could observe the content  ... |
| high | [CVE-2026-97044](https://avd.aquasec.com/nvd/cve-2026-97044) | golang.org/x/net | v0.62.0 | 0.64.0 | net/http: golang: golang: Denial of Service via unrestricted DNS label length in Unicode hostname conversion |
| high | [CVE-2026-137717](https://avd.aquasec.com/nvd/cve-2026-137717) | krb5-libs | 1.22.3-r0 | 1.22.4-r0 | krb5: krb5: Denial of Service via KDC stack exhaustion |
| high | [CVE-2026-144713](https://avd.aquasec.com/nvd/cve-2026-144713) | krb5-libs | 1.22.3-r0 | 1.22.4-r0 | krb5: krb5: Unauthorized access via improper auth_to_local principal matching |
| high | [CVE-2026-107494](https://avd.aquasec.com/nvd/cve-2026-107494) | libcrypto3 | 3.5.9-r0 | 3.5.10-r0 | openssl: OpenSSL: Denial of Service via unbounded QUIC frame queueing |
| high | [CVE-2026-124709](https://avd.aquasec.com/nvd/cve-2026-124709) | libcrypto3 | 3.5.9-r0 | 3.5.9-r2 | openssl: openssl: Denial of Service via memory leak in QUIC stream handling |
| high | [CVE-2026-107494](https://avd.aquasec.com/nvd/cve-2026-107494) | libssl3 | 3.5.9-r0 | 3.5.10-r0 | openssl: OpenSSL: Denial of Service via unbounded QUIC frame queueing |
| high | [CVE-2026-124709](https://avd.aquasec.com/nvd/cve-2026-124709) | libssl3 | 3.5.9-r0 | 3.5.9-r2 | openssl: openssl: Denial of Service via memory leak in QUIC stream handling |
| high | [CVE-2026-11979](https://avd.aquasec.com/nvd/cve-2026-11979) | libxml2 | 2.13.9-r2 | 2.13.9-r5 | libxml2: libxml2: Arbitrary code execution in xmlcatalog utility via buffer overflow |
| high | [CVE-2026-86138](https://avd.aquasec.com/nvd/cve-2026-86138) | libxml2 | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Arbitrary code execution via heap-based buffer overflow |
| high | [CVE-2026-86139](https://avd.aquasec.com/nvd/cve-2026-86139) | libxml2 | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Integer overflow in xmlURIEscapeStr may lead to arbitrary code execution |
| high | [CVE-2026-86140](https://avd.aquasec.com/nvd/cve-2026-86140) | libxml2 | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Arbitrary code execution via stack-based buffer overflow in xmlSnprintfElements |
| high | [CVE-2026-86142](https://avd.aquasec.com/nvd/cve-2026-86142) | libxml2 | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Heap-based buffer overflow in xmlXPtrEval due to xpointer length saturation |
| high | [CVE-2026-86143](https://avd.aquasec.com/nvd/cve-2026-86143) | libxml2 | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Data integrity issues due to integer overflow in write callbacks |
| high | [CVE-2026-86144](https://avd.aquasec.com/nvd/cve-2026-86144) | libxml2 | 2.13.9-r2 | 2.13.9-r3 | libxml2: libxml2: Information disclosure, SSRF, or denial of service due to improper parseFlags propagation. |
| high | [CVE-2026-11979](https://avd.aquasec.com/nvd/cve-2026-11979) | libxml2-dev | 2.13.9-r2 | 2.13.9-r5 | libxml2: libxml2: Arbitrary code execution in xmlcatalog utility via buffer overflow |
| high | [CVE-2026-86138](https://avd.aquasec.com/nvd/cve-2026-86138) | libxml2-dev | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Arbitrary code execution via heap-based buffer overflow |
| high | [CVE-2026-86139](https://avd.aquasec.com/nvd/cve-2026-86139) | libxml2-dev | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Integer overflow in xmlURIEscapeStr may lead to arbitrary code execution |
| high | [CVE-2026-86140](https://avd.aquasec.com/nvd/cve-2026-86140) | libxml2-dev | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Arbitrary code execution via stack-based buffer overflow in xmlSnprintfElements |
| high | [CVE-2026-86142](https://avd.aquasec.com/nvd/cve-2026-86142) | libxml2-dev | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Heap-based buffer overflow in xmlXPtrEval due to xpointer length saturation |
| high | [CVE-2026-86143](https://avd.aquasec.com/nvd/cve-2026-86143) | libxml2-dev | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Data integrity issues due to integer overflow in write callbacks |
| high | [CVE-2026-86144](https://avd.aquasec.com/nvd/cve-2026-86144) | libxml2-dev | 2.13.9-r2 | 2.13.9-r3 | libxml2: libxml2: Information disclosure, SSRF, or denial of service due to improper parseFlags propagation. |
| high | [CVE-2026-11979](https://avd.aquasec.com/nvd/cve-2026-11979) | libxml2-utils | 2.13.9-r2 | 2.13.9-r5 | libxml2: libxml2: Arbitrary code execution in xmlcatalog utility via buffer overflow |
| high | [CVE-2026-86138](https://avd.aquasec.com/nvd/cve-2026-86138) | libxml2-utils | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Arbitrary code execution via heap-based buffer overflow |
| high | [CVE-2026-86139](https://avd.aquasec.com/nvd/cve-2026-86139) | libxml2-utils | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Integer overflow in xmlURIEscapeStr may lead to arbitrary code execution |
| high | [CVE-2026-86140](https://avd.aquasec.com/nvd/cve-2026-86140) | libxml2-utils | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Arbitrary code execution via stack-based buffer overflow in xmlSnprintfElements |
| high | [CVE-2026-86142](https://avd.aquasec.com/nvd/cve-2026-86142) | libxml2-utils | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Heap-based buffer overflow in xmlXPtrEval due to xpointer length saturation |
| high | [CVE-2026-86143](https://avd.aquasec.com/nvd/cve-2026-86143) | libxml2-utils | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Data integrity issues due to integer overflow in write callbacks |
| high | [CVE-2026-86144](https://avd.aquasec.com/nvd/cve-2026-86144) | libxml2-utils | 2.13.9-r2 | 2.13.9-r3 | libxml2: libxml2: Information disclosure, SSRF, or denial of service due to improper parseFlags propagation. |
| high | [CVE-2026-107494](https://avd.aquasec.com/nvd/cve-2026-107494) | openssl | 3.5.9-r0 | 3.5.10-r0 | openssl: OpenSSL: Denial of Service via unbounded QUIC frame queueing |
| high | [CVE-2026-124709](https://avd.aquasec.com/nvd/cve-2026-124709) | openssl | 3.5.9-r0 | 3.5.9-r2 | openssl: openssl: Denial of Service via memory leak in QUIC stream handling |
| high | [CVE-2026-107494](https://avd.aquasec.com/nvd/cve-2026-107494) | openssl-dev | 3.5.9-r0 | 3.5.10-r0 | openssl: OpenSSL: Denial of Service via unbounded QUIC frame queueing |
| high | [CVE-2026-124709](https://avd.aquasec.com/nvd/cve-2026-124709) | openssl-dev | 3.5.9-r0 | 3.5.9-r2 | openssl: openssl: Denial of Service via memory leak in QUIC stream handling |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-apache2 | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-apache2 | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-apache2 | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-apache2 | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-bcmath | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-bcmath | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-bcmath | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-bcmath | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-calendar | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-calendar | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-calendar | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-calendar | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-common | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-common | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-common | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-common | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-ctype | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-ctype | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-ctype | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-ctype | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-curl | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-curl | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-curl | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-curl | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-gd | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-gd | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-gd | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-gd | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-gmp | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-gmp | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-gmp | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-gmp | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-intl | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-intl | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-intl | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-intl | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-mbstring | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-mbstring | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-mbstring | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-mbstring | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-mysqli | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-mysqli | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-mysqli | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-mysqli | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-mysqlnd | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-mysqlnd | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-mysqlnd | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-mysqlnd | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-openssl | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-openssl | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-openssl | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-openssl | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-pdo | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-pdo | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-pdo | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-pdo | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-pdo_mysql | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-pdo_mysql | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-pdo_mysql | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-pdo_mysql | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-posix | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-posix | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-posix | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-posix | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-session | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-session | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-session | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-session | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-simplexml | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-simplexml | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-simplexml | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-simplexml | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-tokenizer | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-tokenizer | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-tokenizer | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-tokenizer | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-xml | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-xml | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-xml | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-xml | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-xmlwriter | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-xmlwriter | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-xmlwriter | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-xmlwriter | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-127960](https://avd.aquasec.com/nvd/cve-2026-127960) | php85-zip | 8.5.12-r0 | 8.5.13-r0 | php: Denial of service through folded HTTP response headers |
| high | [CVE-2026-128064](https://avd.aquasec.com/nvd/cve-2026-128064) | php85-zip | 8.5.12-r0 | 8.5.13-r0 | php: Mixed-case HTTPS and FTPS URLs can expose data in plaintext |
| high | [CVE-2026-129291](https://avd.aquasec.com/nvd/cve-2026-129291) | php85-zip | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM epoll use-after-free can lead to local  privilege escalation |
| high | [CVE-2026-129481](https://avd.aquasec.com/nvd/cve-2026-129481) | php85-zip | 8.5.12-r0 | 8.5.13-r0 | php: Use-after-free after interrupted session shutdown |
| high | [CVE-2026-119373](https://avd.aquasec.com/nvd/cve-2026-119373) | sqlite-libs | 3.53.4-r0 | 3.54.1-r0 | sqlite: sqlite: Denial of service via heap-based buffer overflow in FTS5 |
| high | [CVE-2026-119374](https://avd.aquasec.com/nvd/cve-2026-119374) | sqlite-libs | 3.53.4-r0 | 3.54.1-r0 | sqlite: sqlite: Arbitrary code execution via corrupted FTS5 index |
| high | [CVE-2026-119379](https://avd.aquasec.com/nvd/cve-2026-119379) | sqlite-libs | 3.53.4-r0 | 3.54.1-r0 | sqlite: sqlite: Arbitrary code execution via crafted session changesets |
| high | [CVE-2026-119586](https://avd.aquasec.com/nvd/cve-2026-119586) | sqlite-libs | 3.53.4-r0 | 3.54.1-r1 | sqlite: sqlite: Arbitrary command execution via .recover command |
| high | [CVE-2026-124747](https://avd.aquasec.com/nvd/cve-2026-124747) | ssl_client | 1.37.0-r31 | 1.37.0-r35 | busybox: Heap buffer overflow in wget FTP resume when the resume offset exceeds the reported file size |
| high | [CVE-2026-140044](https://avd.aquasec.com/nvd/cve-2026-140044) | ssl_client | 1.37.0-r31 | 1.37.0-r32 | busybox: BusyBox: Information disclosure via unconfigured HTTP daemon document root |
| high | [CVE-2026-38754](https://avd.aquasec.com/nvd/cve-2026-38754) | ssl_client | 1.37.0-r31 | 1.37.0-r33 | busybox: Busybox: Denial of Service via heap overflow in ifsbreakup() function |
| high | [CVE-2026-97044](https://avd.aquasec.com/nvd/cve-2026-97044) | stdlib | v1.27.3 | 1.26.12, 1.27.5 | net/http: golang: golang: Denial of Service via unrestricted DNS label length in Unicode hostname conversion |
| high | [CVE-2026-97048](https://avd.aquasec.com/nvd/cve-2026-97048) | stdlib | v1.27.3 | 1.26.12, 1.27.5 | A maliciously-crafted Content-Type or Content-Disposition header could ... |
| high | [CVE-2026-97049](https://avd.aquasec.com/nvd/cve-2026-97049) | stdlib | v1.27.3 | 1.26.12, 1.27.5 | A Content-Disposition header containing a small field and/or file name ... |
| high | [CVE-2026-97050](https://avd.aquasec.com/nvd/cve-2026-97050) | stdlib | v1.27.3 | 1.27.5 | When using the ReportErrorsWithLegacySemantics(true) option (always se ... |
| high | [CVE-2026-97053](https://avd.aquasec.com/nvd/cve-2026-97053) | stdlib | v1.27.3 | 1.26.12, 1.27.5 | Under certain circumstances, an HTTPS proxy could observe the content  ... |
| medium | [CVE-2026-106165](https://avd.aquasec.com/nvd/cve-2026-106165) | apache2 | 2.4.69-r0 | 2.4.72-r0 | httpd: mod_ssl HTTP/2 per-location authentication bypass |
| medium | [CVE-2026-109163](https://avd.aquasec.com/nvd/cve-2026-109163) | apache2 | 2.4.69-r0 | 2.4.71-r0 | httpd: httpd: Denial of Service via stack-based buffer overflow in mod_vhost_alias |
| medium | [CVE-2026-128881](https://avd.aquasec.com/nvd/cve-2026-128881) | apache2 | 2.4.69-r0 | 2.4.72-r0 | httpd: mod_authn_socache race conditions |
| medium | [CVE-2026-136280](https://avd.aquasec.com/nvd/cve-2026-136280) | apache2 | 2.4.69-r0 | 2.4.72-r0 | httpd: event MPM defer_linger_chain UAF |
| medium | [CVE-2026-137884](https://avd.aquasec.com/nvd/cve-2026-137884) | apache2 | 2.4.69-r0 | 2.4.72-r0 | mod_http2: mod_http2 mmap() use-after-free |
| medium | [CVE-2026-38753](https://avd.aquasec.com/nvd/cve-2026-38753) | busybox | 1.37.0-r31 | 1.37.0-r34 | busybox: Busybox: Denial of Service via crafted AWK script in awk_sub() function |
| medium | [CVE-2026-38755](https://avd.aquasec.com/nvd/cve-2026-38755) | busybox | 1.37.0-r31 | 1.37.0-r35 | busybox: Busybox: Denial of Service via heap overflow in evalcommand() function |
| medium | [CVE-2026-38753](https://avd.aquasec.com/nvd/cve-2026-38753) | busybox-binsh | 1.37.0-r31 | 1.37.0-r34 | busybox: Busybox: Denial of Service via crafted AWK script in awk_sub() function |
| medium | [CVE-2026-38755](https://avd.aquasec.com/nvd/cve-2026-38755) | busybox-binsh | 1.37.0-r31 | 1.37.0-r35 | busybox: Busybox: Denial of Service via heap overflow in evalcommand() function |
| medium | [CVE-2026-97033](https://avd.aquasec.com/nvd/cve-2026-97033) | go | 1.26.10-r0 | 1.26.11-r0 | cmd/go: golang: cmd/go: Arbitrary code execution via unsafe cgo compiler and linker flags |
| medium | [CVE-2026-97034](https://avd.aquasec.com/nvd/cve-2026-97034) | go | 1.26.10-r0 | 1.26.11-r0 | cmd/go: golang: cmd/go: arbitrary command execution via untrusted GCC spec files |
| medium | [CVE-2026-97035](https://avd.aquasec.com/nvd/cve-2026-97035) | go | 1.26.10-r0 | 1.26.11-r0 | cmd/go: golang: cmd/go: arbitrary code execution via crafted cgo directives |
| medium | [CVE-2026-97037](https://avd.aquasec.com/nvd/cve-2026-97037) | go | 1.26.10-r0 | 1.26.11-r0 | cmd/go: golang: cmd/go: arbitrary code execution via malicious cgo linker flags |
| medium | [CVE-2026-97038](https://avd.aquasec.com/nvd/cve-2026-97038) | go | 1.26.10-r0 | 1.26.11-r0 | cmd/go: golang: cmd/go: Arbitrary code execution via crafted linker inputs |
| medium | [CVE-2026-97039](https://avd.aquasec.com/nvd/cve-2026-97039) | go | 1.26.10-r0 | 1.26.11-r0 | cmd/go: golang: cmd/go: arbitrary code execution via crafted pkg-config directives |
| medium | [CVE-2026-97040](https://avd.aquasec.com/nvd/cve-2026-97040) | go | 1.26.10-r0 | 1.26.11-r0 | cmd/go: cmd/link: golang: golang: Arbitrary code execution via crafted .syso files |
| medium | [CVE-2026-97041](https://avd.aquasec.com/nvd/cve-2026-97041) | go | 1.26.10-r0 | 1.26.11-r0 | cmd/compile: cmd/link: golang: golang: Arbitrary code execution via external linker flag injection |
| medium | [CVE-2026-97042](https://avd.aquasec.com/nvd/cve-2026-97042) | go | 1.26.10-r0 | 1.26.11-r0 | cmd/cgo: cmd/compile: cmd/link: golang: Go: Arbitrary code execution via unsafe linker arguments on Windows |
| medium | [CVE-2026-97043](https://avd.aquasec.com/nvd/cve-2026-97043) | go | 1.26.10-r0 | 1.26.11-r0 | cmd/go: cmd/compile: golang: golang: arbitrary code execution via crafted cgo compiler directives |
| medium | [CVE-2026-97047](https://avd.aquasec.com/nvd/cve-2026-97047) | go | 1.26.10-r0 | 1.26.12-r0 | A malicious backend returning a very large number of trailers could ca ... |
| medium | [CVE-2026-97054](https://avd.aquasec.com/nvd/cve-2026-97054) | go | 1.26.10-r0 | 1.26.11-r0 | net/http: golang: net/http: Denial of Service via race condition when handling oversized HTTP/1 requests |
| medium | [CVE-2026-128085](https://avd.aquasec.com/nvd/cve-2026-128085) | go.opentelemetry.io/otel/sdk | v1.46.0 | 1.47.0 | go.opentelemetry.io/otel/sdk: go.opentelemetry.io/otel/sdk/log: go.opentelemetry.io/otel/trace: OpenTelemetry-Go: Denia… |
| medium | [CVE-2026-128085](https://avd.aquasec.com/nvd/cve-2026-128085) | go.opentelemetry.io/otel/trace | v1.46.0 | 1.47.0 | go.opentelemetry.io/otel/sdk: go.opentelemetry.io/otel/sdk/log: go.opentelemetry.io/otel/trace: OpenTelemetry-Go: Denia… |
| medium | [CVE-2026-97047](https://avd.aquasec.com/nvd/cve-2026-97047) | golang.org/x/net | v0.62.0 | 0.64.0 | A malicious backend returning a very large number of trailers could ca ... |
| medium | [CVE-2026-131917](https://avd.aquasec.com/nvd/cve-2026-131917) | krb5-libs | 1.22.3-r0 | 1.22.4-r0 | krb5: krb5: Denial of Service via password-change service ping-pong loop |
| medium | [CVE-2026-131918](https://avd.aquasec.com/nvd/cve-2026-131918) | krb5-libs | 1.22.3-r0 | 1.22.4-r0 | krb5: krb5: Unauthorized ticket parameter modification via skipped authenticator checksum validation |
| medium | [CVE-2026-138338](https://avd.aquasec.com/nvd/cve-2026-138338) | krb5-libs | 1.22.3-r0 | 1.22.4-r0 | krb5: krb5: Account lockout bypass via multiple PA-DATA elements |
| medium | [CVE-2026-144714](https://avd.aquasec.com/nvd/cve-2026-144714) | krb5-libs | 1.22.3-r0 | 1.22.4-r0 | krb5: krb5: Denial of service via excessive memory consumption during cross-realm principal lookup |
| medium | [CVE-2026-144716](https://avd.aquasec.com/nvd/cve-2026-144716) | krb5-libs | 1.22.3-r0 | 1.22.4-r0 | krb5: krb5: Information disclosure via principal impersonation in iprop service |
| medium | [CVE-2026-107496](https://avd.aquasec.com/nvd/cve-2026-107496) | libcrypto3 | 3.5.9-r0 | 3.5.9-r1 | openssl: openssl: Denial of Service via crafted EC certificate in CMS encryption |
| medium | [CVE-2026-121482](https://avd.aquasec.com/nvd/cve-2026-121482) | libcrypto3 | 3.5.9-r0 | 3.5.10-r0 | openssl: openssl: Denial of Service via crafted CMS or PKCS#7 SignedData message |
| medium | [CVE-2026-84786](https://avd.aquasec.com/nvd/cve-2026-84786) | libcrypto3 | 3.5.9-r0 | 3.5.10-r0 | openssl: OpenSSL: Denial of Service via NULL pointer dereference during DANE TLSA record processing |
| medium | [CVE-2026-95691](https://avd.aquasec.com/nvd/cve-2026-95691) | libcrypto3 | 3.5.9-r0 | 3.5.9-r1 | openssl: openssl: Denial of Service via overlapping QUIC CRYPTO frame processing |
| medium | [CVE-2026-95692](https://avd.aquasec.com/nvd/cve-2026-95692) | libcrypto3 | 3.5.9-r0 | 3.5.9-r1 | openssl: OpenSSL: Denial of Service via out-of-bounds read in AES-GCM-SIV |
| medium | [CVE-2026-124317](https://avd.aquasec.com/nvd/cve-2026-124317) | libexpat | 2.10.0-r0 | 2.11.0-r0 | libexpat through 2.10.0 contains an out-of-bounds read vulnerability i ... |
| medium | [CVE-2026-128241](https://avd.aquasec.com/nvd/cve-2026-128241) | libexpat | 2.10.0-r0 | 2.11.0-r0 | expat: libexpat xmlwf through 2.10.0 Symlink Following via -d Output Directory |
| medium | [CVE-2026-134703](https://avd.aquasec.com/nvd/cve-2026-134703) | libexpat | 2.10.0-r0 | 2.11.0-r0 | libexpat through 2.10.0 contains an improper Unicode handling vulnerab ... |
| medium | [CVE-2026-107496](https://avd.aquasec.com/nvd/cve-2026-107496) | libssl3 | 3.5.9-r0 | 3.5.9-r1 | openssl: openssl: Denial of Service via crafted EC certificate in CMS encryption |
| medium | [CVE-2026-121482](https://avd.aquasec.com/nvd/cve-2026-121482) | libssl3 | 3.5.9-r0 | 3.5.10-r0 | openssl: openssl: Denial of Service via crafted CMS or PKCS#7 SignedData message |
| medium | [CVE-2026-84786](https://avd.aquasec.com/nvd/cve-2026-84786) | libssl3 | 3.5.9-r0 | 3.5.10-r0 | openssl: OpenSSL: Denial of Service via NULL pointer dereference during DANE TLSA record processing |
| medium | [CVE-2026-95691](https://avd.aquasec.com/nvd/cve-2026-95691) | libssl3 | 3.5.9-r0 | 3.5.9-r1 | openssl: openssl: Denial of Service via overlapping QUIC CRYPTO frame processing |
| medium | [CVE-2026-95692](https://avd.aquasec.com/nvd/cve-2026-95692) | libssl3 | 3.5.9-r0 | 3.5.9-r1 | openssl: OpenSSL: Denial of Service via out-of-bounds read in AES-GCM-SIV |
| medium | [CVE-2026-0990](https://avd.aquasec.com/nvd/cve-2026-0990) | libxml2 | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Denial of Service via uncontrolled recursion in XML catalog processing |
| medium | [CVE-2026-1757](https://avd.aquasec.com/nvd/cve-2026-1757) | libxml2 | 2.13.9-r2 | 2.13.9-r5 | libxml2: Memory Leak Leading to Local Denial of Service in xmllint Interactive Shell |
| medium | [CVE-2026-86137](https://avd.aquasec.com/nvd/cve-2026-86137) | libxml2 | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Denial of Service via out-of-bounds read in xmlFAParsePosCharGroup |
| medium | [CVE-2026-0990](https://avd.aquasec.com/nvd/cve-2026-0990) | libxml2-dev | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Denial of Service via uncontrolled recursion in XML catalog processing |
| medium | [CVE-2026-1757](https://avd.aquasec.com/nvd/cve-2026-1757) | libxml2-dev | 2.13.9-r2 | 2.13.9-r5 | libxml2: Memory Leak Leading to Local Denial of Service in xmllint Interactive Shell |
| medium | [CVE-2026-86137](https://avd.aquasec.com/nvd/cve-2026-86137) | libxml2-dev | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Denial of Service via out-of-bounds read in xmlFAParsePosCharGroup |
| medium | [CVE-2026-0990](https://avd.aquasec.com/nvd/cve-2026-0990) | libxml2-utils | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Denial of Service via uncontrolled recursion in XML catalog processing |
| medium | [CVE-2026-1757](https://avd.aquasec.com/nvd/cve-2026-1757) | libxml2-utils | 2.13.9-r2 | 2.13.9-r5 | libxml2: Memory Leak Leading to Local Denial of Service in xmllint Interactive Shell |
| medium | [CVE-2026-86137](https://avd.aquasec.com/nvd/cve-2026-86137) | libxml2-utils | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Denial of Service via out-of-bounds read in xmlFAParsePosCharGroup |
| medium | [CVE-2026-140253](https://avd.aquasec.com/nvd/cve-2026-140253) | nesbot/carbon | 2.73.0 | 3.15.2 | Carbon: CarbonInterval::fromString() takes quadratic time in the number of parts (CPU exhaustion from a long duration s… |
| medium | [CVE-2026-141398](https://avd.aquasec.com/nvd/cve-2026-141398) | nesbot/carbon | 2.73.0 | 3.15.2 | Carbon: isoFormat() and translatedFormat() take quadratic time in the length of the format string |
| medium | [CVE-2026-107496](https://avd.aquasec.com/nvd/cve-2026-107496) | openssl | 3.5.9-r0 | 3.5.9-r1 | openssl: openssl: Denial of Service via crafted EC certificate in CMS encryption |
| medium | [CVE-2026-121482](https://avd.aquasec.com/nvd/cve-2026-121482) | openssl | 3.5.9-r0 | 3.5.10-r0 | openssl: openssl: Denial of Service via crafted CMS or PKCS#7 SignedData message |
| medium | [CVE-2026-84786](https://avd.aquasec.com/nvd/cve-2026-84786) | openssl | 3.5.9-r0 | 3.5.10-r0 | openssl: OpenSSL: Denial of Service via NULL pointer dereference during DANE TLSA record processing |
| medium | [CVE-2026-95691](https://avd.aquasec.com/nvd/cve-2026-95691) | openssl | 3.5.9-r0 | 3.5.9-r1 | openssl: openssl: Denial of Service via overlapping QUIC CRYPTO frame processing |
| medium | [CVE-2026-95692](https://avd.aquasec.com/nvd/cve-2026-95692) | openssl | 3.5.9-r0 | 3.5.9-r1 | openssl: OpenSSL: Denial of Service via out-of-bounds read in AES-GCM-SIV |
| medium | [CVE-2026-107496](https://avd.aquasec.com/nvd/cve-2026-107496) | openssl-dev | 3.5.9-r0 | 3.5.9-r1 | openssl: openssl: Denial of Service via crafted EC certificate in CMS encryption |
| medium | [CVE-2026-121482](https://avd.aquasec.com/nvd/cve-2026-121482) | openssl-dev | 3.5.9-r0 | 3.5.10-r0 | openssl: openssl: Denial of Service via crafted CMS or PKCS#7 SignedData message |
| medium | [CVE-2026-84786](https://avd.aquasec.com/nvd/cve-2026-84786) | openssl-dev | 3.5.9-r0 | 3.5.10-r0 | openssl: OpenSSL: Denial of Service via NULL pointer dereference during DANE TLSA record processing |
| medium | [CVE-2026-95691](https://avd.aquasec.com/nvd/cve-2026-95691) | openssl-dev | 3.5.9-r0 | 3.5.9-r1 | openssl: openssl: Denial of Service via overlapping QUIC CRYPTO frame processing |
| medium | [CVE-2026-95692](https://avd.aquasec.com/nvd/cve-2026-95692) | openssl-dev | 3.5.9-r0 | 3.5.9-r1 | openssl: OpenSSL: Denial of Service via out-of-bounds read in AES-GCM-SIV |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-apache2 | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-apache2 | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-apache2 | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-apache2 | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-bcmath | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-bcmath | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-bcmath | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-bcmath | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-calendar | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-calendar | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-calendar | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-calendar | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-common | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-common | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-common | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-common | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-ctype | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-ctype | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-ctype | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-ctype | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-curl | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-curl | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-curl | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-curl | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-gd | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-gd | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-gd | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-gd | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-gmp | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-gmp | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-gmp | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-gmp | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-intl | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-intl | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-intl | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-intl | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-mbstring | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-mbstring | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-mbstring | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-mbstring | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-mysqli | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-mysqli | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-mysqli | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-mysqli | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-mysqlnd | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-mysqlnd | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-mysqlnd | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-mysqlnd | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-openssl | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-openssl | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-openssl | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-openssl | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-pdo | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-pdo | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-pdo | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-pdo | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-pdo_mysql | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-pdo_mysql | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-pdo_mysql | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-pdo_mysql | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-posix | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-posix | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-posix | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-posix | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-session | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-session | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-session | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-session | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-simplexml | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-simplexml | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-simplexml | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-simplexml | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-tokenizer | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-tokenizer | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-tokenizer | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-tokenizer | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-xml | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-xml | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-xml | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-xml | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-xmlwriter | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-xmlwriter | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-xmlwriter | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-xmlwriter | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-128090](https://avd.aquasec.com/nvd/cve-2026-128090) | php85-zip | 8.5.12-r0 | 8.5.13-r0 | php: PHAR OpenSSL signature bypass via algorithm downgrade |
| medium | [CVE-2026-129292](https://avd.aquasec.com/nvd/cve-2026-129292) | php85-zip | 8.5.12-r0 | 8.5.13-r0 | php: PHP-FPM status endpoint XSS via unescaped user and script fields) |
| medium | [CVE-2026-129501](https://avd.aquasec.com/nvd/cve-2026-129501) | php85-zip | 8.5.12-r0 | 8.5.13-r0 | php: Double free during DOM XML serialization) |
| medium | [CVE-2026-129538](https://avd.aquasec.com/nvd/cve-2026-129538) | php85-zip | 8.5.12-r0 | 8.5.13-r0 | php: PHP-CGI out-of-bounds read and write during PATH_INFO correction |
| medium | [CVE-2026-107784](https://avd.aquasec.com/nvd/cve-2026-107784) | pyc | 3.14.10-r1 | 3.14.11-r0 | python: python: Arbitrary file write via tarfile path traversal on Windows |
| medium | [CVE-2026-115791](https://avd.aquasec.com/nvd/cve-2026-115791) | pyc | 3.14.10-r1 | 3.14.11-r0 | When tarfile or zipfile command line interface (CLI) is used to  decom ... |
| medium | [CVE-2026-116566](https://avd.aquasec.com/nvd/cve-2026-116566) | pyc | 3.14.10-r1 | 3.14.11-r0 | python: python: Security bypass via null byte truncation in socket.getaddrinfo() |
| medium | [CVE-2026-119170](https://avd.aquasec.com/nvd/cve-2026-119170) | pyc | 3.14.10-r1 | 3.14.11-r0 | python: python: Cryptographic bypass via improper FIPS algorithm enforcement in hashlib |
| medium | [CVE-2026-124249](https://avd.aquasec.com/nvd/cve-2026-124249) | pyc | 3.14.10-r1 | 3.14.11-r0 | python: Python: Unauthorized cross-domain cookie deletion via expired Set-Cookie headers |
| medium | [CVE-2026-16052](https://avd.aquasec.com/nvd/cve-2026-16052) | pyc | 3.14.10-r1 | 3.14.11-r0 | python: python: Cookie restriction bypass via unescaped semicolons in http.cookies.Morsel |
| medium | [CVE-2026-107784](https://avd.aquasec.com/nvd/cve-2026-107784) | python3 | 3.14.10-r1 | 3.14.11-r0 | python: python: Arbitrary file write via tarfile path traversal on Windows |
| medium | [CVE-2026-115791](https://avd.aquasec.com/nvd/cve-2026-115791) | python3 | 3.14.10-r1 | 3.14.11-r0 | When tarfile or zipfile command line interface (CLI) is used to  decom ... |
| medium | [CVE-2026-116566](https://avd.aquasec.com/nvd/cve-2026-116566) | python3 | 3.14.10-r1 | 3.14.11-r0 | python: python: Security bypass via null byte truncation in socket.getaddrinfo() |
| medium | [CVE-2026-119170](https://avd.aquasec.com/nvd/cve-2026-119170) | python3 | 3.14.10-r1 | 3.14.11-r0 | python: python: Cryptographic bypass via improper FIPS algorithm enforcement in hashlib |
| medium | [CVE-2026-124249](https://avd.aquasec.com/nvd/cve-2026-124249) | python3 | 3.14.10-r1 | 3.14.11-r0 | python: Python: Unauthorized cross-domain cookie deletion via expired Set-Cookie headers |
| medium | [CVE-2026-16052](https://avd.aquasec.com/nvd/cve-2026-16052) | python3 | 3.14.10-r1 | 3.14.11-r0 | python: python: Cookie restriction bypass via unescaped semicolons in http.cookies.Morsel |
| medium | [CVE-2026-107784](https://avd.aquasec.com/nvd/cve-2026-107784) | python3-pyc | 3.14.10-r1 | 3.14.11-r0 | python: python: Arbitrary file write via tarfile path traversal on Windows |
| medium | [CVE-2026-115791](https://avd.aquasec.com/nvd/cve-2026-115791) | python3-pyc | 3.14.10-r1 | 3.14.11-r0 | When tarfile or zipfile command line interface (CLI) is used to  decom ... |
| medium | [CVE-2026-116566](https://avd.aquasec.com/nvd/cve-2026-116566) | python3-pyc | 3.14.10-r1 | 3.14.11-r0 | python: python: Security bypass via null byte truncation in socket.getaddrinfo() |
| medium | [CVE-2026-119170](https://avd.aquasec.com/nvd/cve-2026-119170) | python3-pyc | 3.14.10-r1 | 3.14.11-r0 | python: python: Cryptographic bypass via improper FIPS algorithm enforcement in hashlib |
| medium | [CVE-2026-124249](https://avd.aquasec.com/nvd/cve-2026-124249) | python3-pyc | 3.14.10-r1 | 3.14.11-r0 | python: Python: Unauthorized cross-domain cookie deletion via expired Set-Cookie headers |
| medium | [CVE-2026-16052](https://avd.aquasec.com/nvd/cve-2026-16052) | python3-pyc | 3.14.10-r1 | 3.14.11-r0 | python: python: Cookie restriction bypass via unescaped semicolons in http.cookies.Morsel |
| medium | [CVE-2026-107784](https://avd.aquasec.com/nvd/cve-2026-107784) | python3-pycache-pyc0 | 3.14.10-r1 | 3.14.11-r0 | python: python: Arbitrary file write via tarfile path traversal on Windows |
| medium | [CVE-2026-115791](https://avd.aquasec.com/nvd/cve-2026-115791) | python3-pycache-pyc0 | 3.14.10-r1 | 3.14.11-r0 | When tarfile or zipfile command line interface (CLI) is used to  decom ... |
| medium | [CVE-2026-116566](https://avd.aquasec.com/nvd/cve-2026-116566) | python3-pycache-pyc0 | 3.14.10-r1 | 3.14.11-r0 | python: python: Security bypass via null byte truncation in socket.getaddrinfo() |
| medium | [CVE-2026-119170](https://avd.aquasec.com/nvd/cve-2026-119170) | python3-pycache-pyc0 | 3.14.10-r1 | 3.14.11-r0 | python: python: Cryptographic bypass via improper FIPS algorithm enforcement in hashlib |
| medium | [CVE-2026-124249](https://avd.aquasec.com/nvd/cve-2026-124249) | python3-pycache-pyc0 | 3.14.10-r1 | 3.14.11-r0 | python: Python: Unauthorized cross-domain cookie deletion via expired Set-Cookie headers |
| medium | [CVE-2026-16052](https://avd.aquasec.com/nvd/cve-2026-16052) | python3-pycache-pyc0 | 3.14.10-r1 | 3.14.11-r0 | python: python: Cookie restriction bypass via unescaped semicolons in http.cookies.Morsel |
| medium | [CVE-2026-119371](https://avd.aquasec.com/nvd/cve-2026-119371) | sqlite-libs | 3.53.4-r0 | 3.54.1-r0 | sqlite: sqlite: Denial of Service via stack exhaustion from deeply nested Common Table Expressions |
| medium | [CVE-2026-119372](https://avd.aquasec.com/nvd/cve-2026-119372) | sqlite-libs | 3.53.4-r0 | 3.54.1-r0 | sqlite: sqlite: Denial of Service via use-after-free in full-text search |
| medium | [CVE-2026-119375](https://avd.aquasec.com/nvd/cve-2026-119375) | sqlite-libs | 3.53.4-r0 | 3.54.1-r0 | sqlite: sqlite: Information disclosure via undersized WAL page size |
| medium | [CVE-2026-119376](https://avd.aquasec.com/nvd/cve-2026-119376) | sqlite-libs | 3.53.4-r0 | 3.54.1-r0 | sqlite: sqlite: Denial of Service via stack exhaustion from chained COLLATE operators |
| medium | [CVE-2026-119378](https://avd.aquasec.com/nvd/cve-2026-119378) | sqlite-libs | 3.53.4-r0 | 3.54.1-r0 | sqlite: sqlite: Denial of Service via use-after-free in R-Tree extension |
| medium | [CVE-2026-119591](https://avd.aquasec.com/nvd/cve-2026-119591) | sqlite-libs | 3.53.4-r0 | 3.54.1-r0 | sqlite: sqlite: Denial of Service via stack exhaustion in countOfViewOptimization() |
| medium | [CVE-2026-38753](https://avd.aquasec.com/nvd/cve-2026-38753) | ssl_client | 1.37.0-r31 | 1.37.0-r34 | busybox: Busybox: Denial of Service via crafted AWK script in awk_sub() function |
| medium | [CVE-2026-38755](https://avd.aquasec.com/nvd/cve-2026-38755) | ssl_client | 1.37.0-r31 | 1.37.0-r35 | busybox: Busybox: Denial of Service via heap overflow in evalcommand() function |
| medium | [CVE-2026-97047](https://avd.aquasec.com/nvd/cve-2026-97047) | stdlib | v1.27.3 | 1.26.12, 1.27.5 | A malicious backend returning a very large number of trailers could ca ... |
| medium | [CVE-2026-97054](https://avd.aquasec.com/nvd/cve-2026-97054) | stdlib | v1.27.3 | 1.26.11, 1.27.4 | net/http: golang: net/http: Denial of Service via race condition when handling oversized HTTP/1 requests |

<details><summary>92 low or unknown</summary>

| Severity | Id | Package | Installed | Fix | Title |
|----------|----|---------|-----------|-----|-------|
| low | [CVE-2026-130902](https://avd.aquasec.com/nvd/cve-2026-130902) | apache2 | 2.4.69-r0 | 2.4.72-r0 | httpd: htcacheclean escalations of privileges |
| low | [CVE-2026-135118](https://avd.aquasec.com/nvd/cve-2026-135118) | apache2 | 2.4.69-r0 | 2.4.72-r0 | httpd: mod_authnz_ldap incorrect authorization with "AuthLDAPCompareDNOnServer  ON" and "Require ldap-dn" |
| low | [CVE-2026-138785](https://avd.aquasec.com/nvd/cve-2026-138785) | apache2 | 2.4.69-r0 | 2.4.72-r0 | mod_http2: mod_http2 race condition in allocator |
| low | [CVE-2026-140065](https://avd.aquasec.com/nvd/cve-2026-140065) | apache2 | 2.4.69-r0 | 2.4.72-r0 | httpd: mod_ssl per-directory SSLVerifyDepth bypass |
| low | [CVE-2026-58577](https://avd.aquasec.com/nvd/cve-2026-58577) | apache2 | 2.4.69-r0 | 2.4.72-r0 | mod_http2: mod_http2 Use-After-Free in nghttp2 user_data |
| low | [CVE-2025-60876](https://avd.aquasec.com/nvd/cve-2025-60876) | busybox | 1.37.0-r31 | 1.37.0-r35 | busybox: BusyBox wget: HTTP request-target allows header injection |
| low | [CVE-2025-60876](https://avd.aquasec.com/nvd/cve-2025-60876) | busybox-binsh | 1.37.0-r31 | 1.37.0-r35 | busybox: BusyBox wget: HTTP request-target allows header injection |
| low | [CVE-2026-107493](https://avd.aquasec.com/nvd/cve-2026-107493) | libcrypto3 | 3.5.9-r0 | 3.5.9-r2 | openssl: openssl: Denial of Service via malformed PEM data in PEM_X509_INFO_read_bio_ex |
| low | [CVE-2026-120666](https://avd.aquasec.com/nvd/cve-2026-120666) | libcrypto3 | 3.5.9-r0 | 3.5.10-r0 | openssl: openssl: Message forgery via improper processing of additional authenticated data in AES-SIV |
| low | [CVE-2026-84785](https://avd.aquasec.com/nvd/cve-2026-84785) | libcrypto3 | 3.5.9-r0 | 3.5.10-r0 | openssl: OpenSSL: Denial of Service via unbounded out-of-order QUIC stream fragment buffering |
| low | [CVE-2026-88822](https://avd.aquasec.com/nvd/cve-2026-88822) | libcrypto3 | 3.5.9-r0 | 3.5.9-r1 | openssl: openssl: Information disclosure via uninitialized memory in QUIC peer detection |
| low | [CVE-2026-88823](https://avd.aquasec.com/nvd/cve-2026-88823) | libcrypto3 | 3.5.9-r0 | 3.5.9-r1 | openssl: OpenSSL: Message authentication bypass via zero-length AAD update |
| low | [CVE-2026-107493](https://avd.aquasec.com/nvd/cve-2026-107493) | libssl3 | 3.5.9-r0 | 3.5.9-r2 | openssl: openssl: Denial of Service via malformed PEM data in PEM_X509_INFO_read_bio_ex |
| low | [CVE-2026-120666](https://avd.aquasec.com/nvd/cve-2026-120666) | libssl3 | 3.5.9-r0 | 3.5.10-r0 | openssl: openssl: Message forgery via improper processing of additional authenticated data in AES-SIV |
| low | [CVE-2026-84785](https://avd.aquasec.com/nvd/cve-2026-84785) | libssl3 | 3.5.9-r0 | 3.5.10-r0 | openssl: OpenSSL: Denial of Service via unbounded out-of-order QUIC stream fragment buffering |
| low | [CVE-2026-88822](https://avd.aquasec.com/nvd/cve-2026-88822) | libssl3 | 3.5.9-r0 | 3.5.9-r1 | openssl: openssl: Information disclosure via uninitialized memory in QUIC peer detection |
| low | [CVE-2026-88823](https://avd.aquasec.com/nvd/cve-2026-88823) | libssl3 | 3.5.9-r0 | 3.5.9-r1 | openssl: OpenSSL: Message authentication bypass via zero-length AAD update |
| low | [CVE-2026-0989](https://avd.aquasec.com/nvd/cve-2026-0989) | libxml2 | 2.13.9-r2 | 2.13.9-r5 | libxml2: Unbounded RelaxNG Include Recursion Leading to Stack Overflow |
| low | [CVE-2026-0992](https://avd.aquasec.com/nvd/cve-2026-0992) | libxml2 | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Denial of Service via crafted XML catalogs |
| low | [CVE-2026-86141](https://avd.aquasec.com/nvd/cve-2026-86141) | libxml2 | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Denial of Service due to NULL pointer dereference in xmlRegNewParserCtxt |
| low | [CVE-2026-0989](https://avd.aquasec.com/nvd/cve-2026-0989) | libxml2-dev | 2.13.9-r2 | 2.13.9-r5 | libxml2: Unbounded RelaxNG Include Recursion Leading to Stack Overflow |
| low | [CVE-2026-0992](https://avd.aquasec.com/nvd/cve-2026-0992) | libxml2-dev | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Denial of Service via crafted XML catalogs |
| low | [CVE-2026-86141](https://avd.aquasec.com/nvd/cve-2026-86141) | libxml2-dev | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Denial of Service due to NULL pointer dereference in xmlRegNewParserCtxt |
| low | [CVE-2026-0989](https://avd.aquasec.com/nvd/cve-2026-0989) | libxml2-utils | 2.13.9-r2 | 2.13.9-r5 | libxml2: Unbounded RelaxNG Include Recursion Leading to Stack Overflow |
| low | [CVE-2026-0992](https://avd.aquasec.com/nvd/cve-2026-0992) | libxml2-utils | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Denial of Service via crafted XML catalogs |
| low | [CVE-2026-86141](https://avd.aquasec.com/nvd/cve-2026-86141) | libxml2-utils | 2.13.9-r2 | 2.13.9-r4 | libxml2: libxml2: Denial of Service due to NULL pointer dereference in xmlRegNewParserCtxt |
| low | [CVE-2026-107493](https://avd.aquasec.com/nvd/cve-2026-107493) | openssl | 3.5.9-r0 | 3.5.9-r2 | openssl: openssl: Denial of Service via malformed PEM data in PEM_X509_INFO_read_bio_ex |
| low | [CVE-2026-120666](https://avd.aquasec.com/nvd/cve-2026-120666) | openssl | 3.5.9-r0 | 3.5.10-r0 | openssl: openssl: Message forgery via improper processing of additional authenticated data in AES-SIV |
| low | [CVE-2026-84785](https://avd.aquasec.com/nvd/cve-2026-84785) | openssl | 3.5.9-r0 | 3.5.10-r0 | openssl: OpenSSL: Denial of Service via unbounded out-of-order QUIC stream fragment buffering |
| low | [CVE-2026-88822](https://avd.aquasec.com/nvd/cve-2026-88822) | openssl | 3.5.9-r0 | 3.5.9-r1 | openssl: openssl: Information disclosure via uninitialized memory in QUIC peer detection |
| low | [CVE-2026-88823](https://avd.aquasec.com/nvd/cve-2026-88823) | openssl | 3.5.9-r0 | 3.5.9-r1 | openssl: OpenSSL: Message authentication bypass via zero-length AAD update |
| low | [CVE-2026-107493](https://avd.aquasec.com/nvd/cve-2026-107493) | openssl-dev | 3.5.9-r0 | 3.5.9-r2 | openssl: openssl: Denial of Service via malformed PEM data in PEM_X509_INFO_read_bio_ex |
| low | [CVE-2026-120666](https://avd.aquasec.com/nvd/cve-2026-120666) | openssl-dev | 3.5.9-r0 | 3.5.10-r0 | openssl: openssl: Message forgery via improper processing of additional authenticated data in AES-SIV |
| low | [CVE-2026-84785](https://avd.aquasec.com/nvd/cve-2026-84785) | openssl-dev | 3.5.9-r0 | 3.5.10-r0 | openssl: OpenSSL: Denial of Service via unbounded out-of-order QUIC stream fragment buffering |
| low | [CVE-2026-88822](https://avd.aquasec.com/nvd/cve-2026-88822) | openssl-dev | 3.5.9-r0 | 3.5.9-r1 | openssl: openssl: Information disclosure via uninitialized memory in QUIC peer detection |
| low | [CVE-2026-88823](https://avd.aquasec.com/nvd/cve-2026-88823) | openssl-dev | 3.5.9-r0 | 3.5.9-r1 | openssl: OpenSSL: Message authentication bypass via zero-length AAD update |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-apache2 | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-apache2 | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-bcmath | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-bcmath | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-calendar | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-calendar | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-common | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-common | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-ctype | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-ctype | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-curl | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-curl | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-gd | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-gd | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-gmp | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-gmp | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-intl | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-intl | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-mbstring | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-mbstring | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-mysqli | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-mysqli | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-mysqlnd | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-mysqlnd | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-openssl | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-openssl | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-pdo | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-pdo | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-pdo_mysql | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-pdo_mysql | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-posix | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-posix | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-session | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-session | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-simplexml | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-simplexml | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-tokenizer | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-tokenizer | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-xml | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-xml | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-xmlwriter | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-xmlwriter | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-129506](https://avd.aquasec.com/nvd/cve-2026-129506) | php85-zip | 8.5.12-r0 | 8.5.13-r0 | php: SOAP use-after-free when processing DTD entity references |
| low | [CVE-2026-15353](https://avd.aquasec.com/nvd/cve-2026-15353) | php85-zip | 8.5.12-r0 | 8.5.13-r0 | php: SOAP information disclosure through malformed array dimensions) |
| low | [CVE-2026-115559](https://avd.aquasec.com/nvd/cve-2026-115559) | pyc | 3.14.10-r1 | 3.14.11-r0 | python: python: Response injection in imaplib via unpurged buffer during STARTTLS |
| low | [CVE-2026-115559](https://avd.aquasec.com/nvd/cve-2026-115559) | python3 | 3.14.10-r1 | 3.14.11-r0 | python: python: Response injection in imaplib via unpurged buffer during STARTTLS |
| low | [CVE-2026-115559](https://avd.aquasec.com/nvd/cve-2026-115559) | python3-pyc | 3.14.10-r1 | 3.14.11-r0 | python: python: Response injection in imaplib via unpurged buffer during STARTTLS |
| low | [CVE-2026-115559](https://avd.aquasec.com/nvd/cve-2026-115559) | python3-pycache-pyc0 | 3.14.10-r1 | 3.14.11-r0 | python: python: Response injection in imaplib via unpurged buffer during STARTTLS |
| low | [CVE-2026-119377](https://avd.aquasec.com/nvd/cve-2026-119377) | sqlite-libs | 3.53.4-r0 | 3.54.1-r0 | sqlite: sqlite: Authorization bypass via USING clause in JOIN queries |
| low | [CVE-2025-60876](https://avd.aquasec.com/nvd/cve-2025-60876) | ssl_client | 1.37.0-r31 | 1.37.0-r35 | busybox: BusyBox wget: HTTP request-target allows header injection |
| unknown | GO-2026-5932 | golang.org/x/crypto | v0.58.0 | 0.58.1-0.20261009181718-2f1f834330b2 | The golang.org/x/crypto/openpgp package is unmaintained, unsafe by design, and has known security issues |
| unknown | [CVE-2026-145047](https://avd.aquasec.com/nvd/cve-2026-145047) | guzzlehttp/guzzle | 7.15.5 | 7.16.3 | Guzzle (guzzlehttp/guzzle) before 7.16.3 accepts bracketed request URI ... |
| unknown | [CVE-2026-145096](https://avd.aquasec.com/nvd/cve-2026-145096) | guzzlehttp/guzzle | 7.15.5 | 7.16.3, 8.5.2 | Guzzle before 7.16.3 and 8.5.2 contains an information disclosure vuln ... |
| unknown | [CVE-2026-145603](https://avd.aquasec.com/nvd/cve-2026-145603) | guzzlehttp/guzzle | 7.15.5 | 7.16.5, 8.5.4 | Guzzle before 7.16.5 and 8.5.4 contains a proxy bypass vulnerability i ... |
| unknown | [CVE-2026-156108](https://avd.aquasec.com/nvd/cve-2026-156108) | guzzlehttp/guzzle | 7.15.5 | 8.6.1, 7.17.1 | Guzzle 7.3.0 before 7.17.1 and 8.0.0 before 8.6.1 contains an informat ... |
| unknown | [CVE-2026-155441](https://avd.aquasec.com/nvd/cve-2026-155441) | krb5-libs | 1.22.3-r0 | 1.22.5-r0 | In MIT krb5 (aka Kerberos 5) 1.22.4, an authenticated attacker ca ... |

</details>
