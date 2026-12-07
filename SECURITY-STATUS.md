# Security status

Known vulnerabilities in **main**: its lock files, and the `:dev` image built from it,
found by `composer audit`, `npm audit` and [Trivy](https://trivy.dev). A release carries
this file as it was when it was tagged. Written every week by
[a scheduled workflow](.github/workflows/security-status.yml) - do not edit by hand.

Updated: 2026-12-07 16:38 UTC

Main at: `8e1462e`

| Source | Critical | High | Medium | Low | Unknown |
|--------|---------:|-----:|-------:|----:|--------:|
| PHP · ci4/composer.lock | 0 | 0 | 0 | 0 | 1 |
| JavaScript · vue/package-lock.json | 1 | 2 | 5 | 0 | 0 |
| Image · 4spaces/kubernetes-service-orchestrator:dev | 89 | 121 | 135 | 73 | 1 |

## PHP · ci4/composer.lock

*abandoned: vierbergenlars/php-semver*


<details><summary>1 low or unknown</summary>

| Severity | Id | Package | Installed | Fix | Title |
|----------|----|---------|-----------|-----|-------|
| unknown | [grpc/grpc/2026-10-28-1.yaml](https://github.com/grpc/grpc/security/advisories/GHSA-gvrc-7wf9-p7hg) | grpc/grpc | 1.82.0 | not <1.84.1 | gRPC PHP: bundled CA store trusts compromised eMudhra intermediate CAs |

</details>

## JavaScript · vue/package-lock.json

| Severity | Id | Package | Installed | Fix | Title |
|----------|----|---------|-----------|-----|-------|
| critical | [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) | cross-spawn | 7.0.6 | not >=7.0.0 <7.1.0 | cross-spawn: Command injection on Windows when spawning batch files |
| high | [GHSA-m6qr-m48x-3xhh](https://github.com/advisories/GHSA-m6qr-m48x-3xhh) | cross-spawn | 7.0.6 | not >=7.0.4 <7.1.0 | cross-spawn: Argument injection on Windows via backslashes before a double quote |
| high | [GHSA-w3gc-668g-rf8f](https://github.com/advisories/GHSA-w3gc-668g-rf8f) | cross-spawn | 7.0.6 | not >=7.0.0 <7.1.1 | cross-spawn: Command injection on Windows when the command is not a plain program name or path |
| medium | [GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4) | glob | 11.1.0 | not >=9.0.0 <13.0.7 | Glob: AbortSignal cancellation bypass allows post-timeout filesystem traversal |
| medium | [GHSA-c6wh-w8c3-cv3g](https://github.com/advisories/GHSA-c6wh-w8c3-cv3g) | glob | 11.1.0 | not <=14.0.5 | Glob: Absolute `ignore` pattern silently bypassed when `root`/`cwd` path contains braces |
| medium | [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4) | minimatch | 10.2.6 | not >=7.4.0 <=11.0.7 | minimatch: minimatch.escape() output matches more or less than the literal input |
| medium | [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249) | minimatch | 10.2.6 | not >=7.0.0 <11.0.1 | minimatch has potential denial of service via globparts amplification |
| medium | [GHSA-6jpm-p5cq-9q44](https://github.com/advisories/GHSA-6jpm-p5cq-9q44) | terser | 5.31.3 | not >=5.0.0 <5.51.3 | Terser: Input sourcemap sourcesContent leaks, revealing input source code |

## Image · 4spaces/kubernetes-service-orchestrator:dev

*built from 48289e0 - behind main, whose latest push is not built yet · alpine 3.24.4 · 4spaces/kubernetes-service-orchestrator@sha256:47c41427201a36e15e163d0583f1aa3b3f8f660db24edd74070d69ce2ae59b5e*

| Severity | Id | Package | Installed | Fix | Title |
|----------|----|---------|-----------|-----|-------|
| critical | [CVE-2026-119618](https://avd.aquasec.com/nvd/cve-2026-119618) | apache2 | 2.4.69-r0 | 2.4.71-r0 | httpd:2.4/mod_http2: mod_http2: httpd: Remote code execution in mod_http2 |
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
| high | [CVE-2026-140044](https://avd.aquasec.com/nvd/cve-2026-140044) | busybox | 1.37.0-r31 | 1.37.0-r32 | busybox: BusyBox: Information disclosure via unconfigured HTTP daemon document root |
| high | [CVE-2026-140044](https://avd.aquasec.com/nvd/cve-2026-140044) | busybox-binsh | 1.37.0-r31 | 1.37.0-r32 | busybox: BusyBox: Information disclosure via unconfigured HTTP daemon document root |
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
| high | [CVE-2026-140044](https://avd.aquasec.com/nvd/cve-2026-140044) | ssl_client | 1.37.0-r31 | 1.37.0-r32 | busybox: BusyBox: Information disclosure via unconfigured HTTP daemon document root |
| medium | [CVE-2026-109163](https://avd.aquasec.com/nvd/cve-2026-109163) | apache2 | 2.4.69-r0 | 2.4.71-r0 | httpd: httpd: Denial of Service via stack-based buffer overflow in mod_vhost_alias |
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
| medium | [CVE-2026-97054](https://avd.aquasec.com/nvd/cve-2026-97054) | go | 1.26.10-r0 | 1.26.11-r0 | net/http: golang: net/http: Denial of Service via race condition when handling oversized HTTP/1 requests |
| medium | [CVE-2026-128085](https://avd.aquasec.com/nvd/cve-2026-128085) | go.opentelemetry.io/otel/sdk | v1.46.0 | 1.47.0 | go.opentelemetry.io/otel/sdk: go.opentelemetry.io/otel/sdk/log: go.opentelemetry.io/otel/trace: OpenTelemetry-Go: Denia… |
| medium | [CVE-2026-128085](https://avd.aquasec.com/nvd/cve-2026-128085) | go.opentelemetry.io/otel/trace | v1.46.0 | 1.47.0 | go.opentelemetry.io/otel/sdk: go.opentelemetry.io/otel/sdk/log: go.opentelemetry.io/otel/trace: OpenTelemetry-Go: Denia… |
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
| medium | [CVE-2026-97054](https://avd.aquasec.com/nvd/cve-2026-97054) | stdlib | v1.27.3 | 1.26.11, 1.27.4 | net/http: golang: net/http: Denial of Service via race condition when handling oversized HTTP/1 requests |

<details><summary>74 low or unknown</summary>

| Severity | Id | Package | Installed | Fix | Title |
|----------|----|---------|-----------|-----|-------|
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
| unknown | GO-2026-5932 | golang.org/x/crypto | v0.58.0 | 0.58.1-0.20261009181718-2f1f834330b2 | The golang.org/x/crypto/openpgp package is unmaintained, unsafe by design, and has known security issues |

</details>
