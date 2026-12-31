<div align="center">

<picture>
  <img src="https://1dayexploit.com/assets/Logo-PNG.png" alt="1dayexploit" width="200" />
</picture>

# 1dayexploit - archive

**Technical deep-dives and root cause analyses of recently disclosed CVEs.**

[![Website](https://img.shields.io/badge/web-1dayexploit-443A48?style=flat-square)](https://1dayexploit.com)

</div>

---

## About

This repository collects technical write-ups of recently disclosed CVEs — the 1-day window between patch release and widespread exploitation.

Each analysis contains:

- Affected product, vendor, and version range
- Patch diff and root cause analysis
- Proof-of-concept demonstrating the vulnerability
- Detection guidance for defenders
- References to the original disclosure

---

## Analyses

| CVE | Vendor | Product | Class | Severity | Write-up |
|-----|--------|---------|-------|----------|----------|
| `CVE-2026-160850` | gggeek (phpXmlRpc project) | phpxmlrpc 4.11.7 and earlier | Code Injection / RCE | High | [Read](./analyses/cve-2026-160850-phpxmlrpc-php-code-injection/) |
| `CVE-2026-161908` | XWiki SAS | XWiki Platform 13.2-rc-1 through 18.3.0 | Script Injection / RCE | Critical | [Read](./analyses/cve-2026-161908-xwiki-notifications-uix-rce/) |
| `GHSA-5f8v-c933-4pq5` | MariaDB | MariaDB Server 10.11-13.1 (CVE pending) | RPAD() Character-Set Buffer Overflow (post-auth) | Critical | [Read](./analyses/mariadb-rpad-charset-overflow/) |
| `CVE-2026-159562` | Argoproj | Argo CD 1.8.0-3.6.6 | Path Traversal (Symlink into .git) | Critical | [Read](./analyses/cve-2026-159562-argo-cd-symlink-rce/) |
| `CVE-2026-160086` | Authentik Security GmbH | authentik proxy outpost (nginx forward-auth) 2026.5.x and 2026.8.x | Authentication Bypass | Critical | [Read](./analyses/cve-2026-160086-authentik-nginx-auth-bypass/) |
| `CVE-2026-160093` | OpenSign Labs | OpenSign < 3.3.1 | Missing Authorization / Auth Bypass | Critical | [Read](./analyses/cve-2026-160093-opensign-auth-bypass/) |
| `CVE-2026-159537` | Argo Project | Argo CD 2.8.0-3.6.2 | Stored XSS | High | [Read](./analyses/cve-2026-159537-argo-cd-stored-xss/) |
| `CVE-2026-159452` | SQLite | SQLite < 3.55.0 | Heap Buffer Overflow | High | [Read](./analyses/cve-2026-159452-sqlite-fts5-heap-oob-write/) |
| `CVE-2020-37295` | - | node-git-lib (npm: git-lib) <= 1.6.0 | Command Injection | Critical | [Read](./analyses/cve-2020-37295-git-lib-command-injection/) |
| `CVE-2026-154786` | Open WebUI | Open WebUI 0.13.0-0.13.4 | Auth Bypass | Critical | [Read](./analyses/cve-2026-154786-open-webui-auth-bypass/) |
| Research | Palo Alto Networks | GlobalProtect 6.x (macOS) | HIP Posture Forgery (client-side) | High | [Read](./analyses/bypassing-globalprotect-hip-posture-control-macos/) |
| `CVE-2026-158983` | Webmin Project | Webmin <= 2.680 (miniserv) | Auth Bypass | High | [Read](./analyses/cve-2026-158983-webmin-auth-bypass-rce/) |
| `CVE-2026-157312` | Proxmox Server Solutions GmbH | Proxmox VE spiceterm < 3.4.3 | Heap Buffer Overflow | Critical | [Read](./analyses/cve-2026-157312-proxmox-spiceterm-heap-buffer-overflow/) |
| `CVE-2026-142621` | Grafana Labs | Grafana 13.1.0 - 13.4.0 (and 12.x with sqlExpressions toggle) | Data Race / Memory Corruption | Critical | [Read](./analyses/cve-2026-142621-grafana-sql-expression-data-race/) |
| `CVE-2026-157866` | LibVNC | LibVNCServer through 0.9.15 | Heap Buffer Overflow | Critical | [Read](./analyses/cve-2026-157866-libvncserver-tight-rce/) |
| `CVE-2026-155682` | Nextcloud GmbH | Nextcloud Server 33.x, 34.x, 35.x | Authentication Bypass | Medium | [Read](./analyses/cve-2026-155682-nextcloud-2fa-bypass/) |
| `CVE-2026-156569` | Webmin | Webmin through 2.680 | Authentication Bypass | Critical | [Read](./analyses/cve-2026-156569-webmin-pre-auth-rce/) |
| `CVE-2026-123633` | nginx | nginx 1.19.7 - 1.31.8 | Use-After-Free | High | [Read](./analyses/cve-2026-123633-nginx2root-http2-uaf/) |
| `CVE-2026-143945` | Node.js Foundation | Node.js 26.0.0-26.15.0 | Use-After-Free | Critical | [Read](./analyses/cve-2026-143945-nodejs-json-parse-uaf/) |
| `CVE-2026-151113` | PHP Foundation | PHP 8.2.x, 8.3.x, 8.4.x, 8.5.x, 8.6.x (apache2handler) | Use-After-Free (Memory Corruption) | Critical | [Read](./analyses/cve-2026-151113-php-apache-uaf/) |
| `CVE-2026-150691` | PHP Group | PHP 8.2 < 8.2.37, 8.3.0-8.3.37, 8.4.0-8.4.28, 8.5.0-8.5.13, 8.6.0 | Memory Corruption | Critical | [Read](./analyses/cve-2026-150691-php-opcache-jit-memory-corruption/) |
| `CVE-2026-128988` | The PHP Group | PHP 8.2.0-8.6.0 | OS Command Injection | Critical | [Read](./analyses/cve-2026-128988-php-escapeshellcmd-bypass/) |
| `CVE-2026-151070` | PHP Foundation | PHP ext/mysqlnd | SQL Injection | Critical | [Read](./analyses/cve-2026-151070-php-mysqlnd-gb18030-sqli/) |
| `CVE-2026-154269` | Drupal | Drupal core 11.0.0-11.4.14, 11.5.0, 12.0.0, <10.6.24 | Broken Access Control / Information Disclosure | Critical | [Read](./analyses/cve-2026-154269-drupal-json-api-access-control-bypass/) |
| `CVE-2026-135902` | Apache Software Foundation | Apache Tomcat 8.5.71-11.0.29 | Authentication Bypass | Critical | [Read](./analyses/cve-2026-135902-apache-tomcat-auth-bypass/) |
| `CVE-2026-127507` | Oracle | Database Server XML DB 19.3-19.32 / 21.3-21.24 / 23.4.0-23.26.3 | Pre-Auth OOB Write → verified RCE (CWE-787) | Critical | [Read](./analyses/cve-2026-127507-oracle-xdb-pre-auth-oob-write/) |
| `CVE-2026-120164` | SAP | Kyma API Gateway 3.12.1 and earlier | Authorization Bypass | Critical | [Read](./analyses/cve-2026-120164-kyma-api-gateway-auth-bypass/) |
| `CVE-2026-137827` | Apache Software Foundation | Apache HTTP Server 2.4.17-2.4.71 (mod_http2) | Memory Corruption (Heap) | Critical | [Read](./analyses/cve-2026-137827-apache-httpd-heap-corruption/) |
| `CVE-2026-142748` | Microsoft | IIS 10 + ASP.NET Framework 4.x (targetFramework < 4.6.2) | Pre-Auth RCE (chained logic gadgets) | Critical | [Read](./analyses/cve-2026-142748-nemesiis-iis-aspnet-preauth-rce/) |
| `CVE-2026-109618` | PHP Foundation | PHP 5.4.0 - 8.2.34, 8.3.35, 8.4.26, 8.5.11 | Use-After-Free / RCE | Critical | [Read](./analyses/cve-2026-109618-php-php2shell-rce/) |
| `CVE-2026-141455` | Xylus Themes | WP Event Aggregator 1.9.5 | RCE / Code Injection | Critical | [Read](./analyses/cve-2026-141455-wp-event-aggregator-rce/) |
| `CVE-2026-93646` | Zimbra | Zimbra Collaboration Suite 10.1.16 - 10.1.20 | Improper Authorization | Critical | [Read](./analyses/cve-2026-93646-zimbra-onlyoffice-auth-bypass-rce/) |
| `CVE-2026-115689` | Apache Software Foundation | Apache Camel camel-netty-http 4.0.0-4.24.0 | Authentication Bypass | Critical | [Read](./analyses/cve-2026-115689-apache-camel-auth-bypass/) |
| `CVE-2026-144233` | RabbitMQ Ltd | RabbitMQ 4.2.9-4.4.0 | Authentication Bypass | High | [Read](./analyses/cve-2026-144233-rabbitmq-oauth-auth-bypass/) |
| `CVE-2026-124827` | Django Software Foundation | Django 5.2.0-5.2.19, 6.0.0-6.0.10, 6.1.0-6.1.3 | Arbitrary File Write | High | [Read](./analyses/cve-2026-124827-django-arbitrary-file-write/) |
| `CVE-2026-133325` | Apache Software Foundation | Apache Tomcat 9.0.124, 10.1.62, 11.0.28-11.0.29 | Authentication Bypass | Critical | [Read](./analyses/cve-2026-133325-tomcat-cluster-auth-bypass/) |
| `CVE-2026-94482` | Vercel | Next.js 13.0.0-16.4.0 (App Router) | Denial of Service | High | [Read](./analyses/cve-2026-94482-nextjs-server-actions-dos/) |
| `CVE-2026-101296` | Apache Software Foundation | Apache Tomcat 9.0.0-9.0.122, 10.1.0-10.1.60, 11.0.0-11.0.26 | Authentication Bypass | Critical | [Read](./analyses/cve-2026-101296-tomcat-jndirealm-auth-bypass/) |
| `CVE-2026-133968` | Project MONAI | MONAI Label 0.8.5 and earlier | Path Traversal | Critical | [Read](./analyses/cve-2026-133968-monai-label-path-traversal-rce/) |
| `CVE-2026-123024` | agentscope-ai | AgentScope 2.0.0 - 2.0.11 | Auth Bypass | High | [Read](./analyses/cve-2026-123024-agentscope-auth-bypass/) |
| `CVE-2026-114952` | Oracle | MySQL Server 8.4.0-8.4.13, 9.7.0-9.7.4, 26.10; MySQL Cluster 8.0.0-8.0.50, 8.4.0-8.4.13, 9.7.0-9.7.4, 26.10 | Auth Bypass | Critical | [Read](./analyses/cve-2026-114952-mysql-client-auth-bypass/) |
| `CVE-2026-129349` | Apache Software Foundation | Apache Shiro < 3.0.1 | Auth Bypass | Critical | [Read](./analyses/cve-2026-129349-shiro-ldap-auth-bypass/) |
| `CVE-2026-54831` | AyeCode Ltd | GeoDirectory 2.8.162 and earlier | SQL Injection | Critical | [Read](./analyses/cve-2026-54831-geodirectory-blind-sqli/) |
| `CVE-2026-125423` | Gitea | Gitea < 28.4.0 | Race Condition / RCE | High | [Read](./analyses/cve-2026-125423-gitea-auto-init-rce/) |
| `CVE-2026-119618` | Apache Software Foundation | Apache HTTP Server 2.4.55-2.4.70 (mod_http2) | Data Race - Heap Corruption - RCE | Critical | [Read](./analyses/cve-2026-119618-apache-mod-http2-data-race-rce/) |
| `CVE-2026-126187` | Meta | react-server-dom-webpack 19.0.0-19.3.0 | Deserialization RCE | Critical | [Read](./analyses/cve-2026-126187-react-zero-wire-rce/) |
| `CVE-2026-96677` | Apache Software Foundation | Apache Juneau 9.2.0 and earlier | Reflected XSS | Critical | [Read](./analyses/cve-2026-96677-apache-juneau-xss/) |
| `CVE-2026-123158` | OpenSSH Project | OpenSSH portable < 10.6p2 (musl libc, without PAM) | Authentication Bypass | High | [Read](./analyses/cve-2026-123158-openssh-sshhole-auth-bypass/) |
| `CVE-2026-117691` | Red Hat | Keycloak 26.8.1 and earlier | Authentication Bypass | Critical | [Read](./analyses/cve-2026-117691-keycloak-saml-auth-bypass/) |
| `CVE-2026-93389` | LiteSpeed Technologies | LiteSpeed Cache 7.9.0-7.9.1 | Info Disclosure | High | [Read](./analyses/cve-2026-93389-litespeed-cache-leak/) |
| `CVE-2026-119977` | Automattic | WordPress Core 4.7.0 - 7.1.3 | Predictable Web-Accessible Staging Directory / RCE | High | [Read](./analyses/cve-2026-119977-wordpress-core-rce/) |
| `CVE-2026-121802` | Better Auth | @better-auth/expo 1.4.0-beta.6 to 1.7.15 | Authentication Bypass | Critical | [Read](./analyses/cve-2026-121802-better-auth-account-takeover/) |
| `CVE-2026-88811` | SUSE | Rancher Manager 2.11.0-2.15.2 | Information Disclosure | Critical | [Read](./analyses/cve-2026-88811-rancher-credential-leak/) |
| `CVE-2026-93680` | Langflow Inc | Langflow OSS 1.0.0-1.12.8 | Auth Bypass | Critical | [Read](./analyses/cve-2026-93680-langflow-auth-bypass/) |
| `CVE-2026-108497` | TMS | Amelia 2.4.10 and earlier | SQL Injection | Critical | [Read](./analyses/cve-2026-108497-amelia-sql-injection/) |
| `CVE-2026-108587` | 10Web | 10Web Booster (tenweb-speed-optimizer) 2.34.10 and earlier | RCE via Arbitrary File Upload | Critical | [Read](./analyses/cve-2026-108587-10web-booster-rce/) |
| `CVE-2026-115188` | Mautic Community | Mautic 7.0.0-7.2.1 | Unrestricted File Upload / RCE | Critical | [Read](./analyses/cve-2026-115188-mautic-file-upload-rce/) |
| `CVE-2026-77366` | The 40 Thieves | obsidian-tc < 1.3.1 | Authorization Bypass | Critical | [Read](./analyses/cve-2026-77366-obsidian-tc-auth-bypass/) |
| `CVE-2026-87930` | MaxSite | MaxSite CMS 0.78-109.6 | Object Injection / RCE | High | [Read](./analyses/cve-2026-87930-maxsite-cms-object-injection-rce/) |
| `CVE-2026-97229` | GitLab | GitLab CE/EE 19.2.x, 19.3.x, 19.4.x | Integer Overflow / RCE | Critical | [Read](./analyses/cve-2026-97229-gitlab-ci-regexp-rce/) |
| `CVE-2026-18937` | WPMU DEV | Broken Link Checker < 2.4.12 | RCE | Critical | [Read](./analyses/cve-2026-18937-broken-link-checker-rce/) |
| `CVE-2026-18480` | SureCart | SureCart 4.0.0-4.6.2 | Privilege Escalation / Account Takeover | High | [Read](./analyses/cve-2026-18480-surecart-account-takeover/) |
| `CVE-2026-107645` | Creative Themes | Blocksy Companion <= 2.1.58 | Privilege Escalation | Critical | [Read](./analyses/cve-2026-107645-blocksy-companion-privilege-escalation/) |
| `CVE-2018-1160` | Netatalk Project | Netatalk 3.1.x before 3.1.12 (and 2.x before 2.2.7) | Out-of-Bounds Write | Critical | [Read](./analyses/cve-2018-1160-netatalk-oob-write-rce/) |
| `CVE-2026-65008` | Grav Foundation | Grav CMS 2.0.0-2.0.6 | Remote Code Execution | Critical | [Read](./analyses/cve-2026-65008-grav-cms-rce/) |
| `CVE-2026-19949` | ServMask | All-in-One WP Migration and Backup <= 7.109 | SQL Injection | High | [Read](./analyses/cve-2026-19949-aiowm-sql-injection/) |
| `CVE-2026-87902` | Automattic / WordPress.org | WordPress core 4.7.0-7.1.1 | Path Traversal / File Inclusion | High | [Read](./analyses/cve-2026-87902-wordpress-path-traversal-rce/) |
| `CVE-2026-65634` | Erlang/OTP Foundation | Erlang/OTP 17.0 - 29.1.0 | Algorithmic Complexity DoS | High | [Read](./analyses/cve-2026-65634-erlang-oid-dos/) |
| `CVE-2026-53940` | Conda (Anaconda Inc.) | Conda 26.5.0-26.5.1 | Path Traversal | High | [Read](./analyses/cve-2026-53940-conda-entry-point-rce/) |
| `CVE-2026-60004` | Gitea | Gitea 1.17.0-1.27.0 | Remote Code Execution | Critical | [Read](./analyses/cve-2026-60004-gitea-diffpatch-rce/) |
| `CVE-2026-37266` | trippo | Responsive FileManager 9.14.0 and prior | RCE / Path Traversal / Extension Whitelist Bypass | High | [Read](./analyses/cve-2026-37266-responsive-filemanager-rce/) |
| `CVE-2026-78159` | StellarWP | The Events Calendar <= 6.17.3 | Type Confusion / Code Injection | Critical | [Read](./analyses/cve-2026-78159-events-calendar-type-confusion-rce/) |
| `CVE-2026-85706` | GitLab B.V. | GitLab CE/EE 18.7.0-19.3.1 | Path Traversal / Arbitrary File Read | Critical | [Read](./analyses/cve-2026-85706-gitlab-arbitrary-file-read/) |
| `CVE-2026-78006` | StellarWP | The Events Calendar 6.17.3-6.17.4 | PHP Object Injection / RCE | Critical | [Read](./analyses/cve-2026-78006-events-calendar-rce/) |
| `CVE-2026-84647` | Jenkins project / Cloudbees | Jenkins 2.579 (weekly) / 2.568.2 (LTS); Stapler 2107.v8dfcb_e8ed317 | Deserialization / Type Confusion | High | [Read](./analyses/cve-2026-84647-jenkins-stapler-type-confusion/) |
| `CVE-2026-75816` | DynamiApps | Frontend Admin <= 3.29.12 (WordPress plugin acf-frontend-form-element) | Auth Bypass | Critical | [Read](./analyses/cve-2026-75816-frontend-admin-auth-bypass/) |
| `CVE-2026-16723` | Alibaba | fastjson 1.2.68-1.2.83 | Unsafe Class Resolution / RCE | Critical | [Read](./analyses/cve-2026-16723-fastjson-rce/) |
| `CVE-2026-83627` | WPMU DEV | Hummingbird <= 3.21.0 | Code Injection / RCE | Critical | [Read](./analyses/cve-2026-83627-hummingbird-rce/) |
| `CVE-2026-59313` | Spring (VMware Tanzu / Broadcom) | Spring Framework 5.3.0-5.3.49, 6.0.0-6.0.30, 6.1.0-6.1.28, 6.2.0-6.2.19, 7.0.0-7.0.8 | CR/LF Injection | Critical | [Read](./analyses/cve-2026-59313-spring-framework-sse-crfl-injection/) |
| `CVE-2026-76581` | Incsub / WPMU DEV | WPMU DEV Dashboard 5.0.1 | Auth Bypass | Critical | [Read](./analyses/cve-2026-76581-wpmu-dev-hub-sso-bypass/) |
| `CVE-2025-55182` | Meta / Facebook Inc. | React Server Components 19.0.0, 19.1.0-19.1.1, 19.2.0 | Insecure Deserialization / RCE | Critical | [Read](./analyses/cve-2025-55182-react2shell-pre-auth-rce/) |
| `CVE-2026-55634` | Pimcore | Pimcore 11.5.x, 12.3.x, 2026.1.x | PHP Code Injection + SQL Identifier Injection | Critical | [Read](./analyses/cve-2026-55634-pimcore-dataobject-php-injection-rce/) |
| `CVE-2026-16639` | Drupal Security Team | Internationalization Single Sign-On (i18n_sso) - versions < 8.x-1.8 | Authentication Bypass | Critical | [Read](./analyses/cve-2026-16639-drupal-i18n-sso-auth-bypass/) |
| `CVE-2026-68525` | Apache Software Foundation | Apache Tomcat 7.0.0 - 11.0.24 | Authorization Bypass | Critical | [Read](./analyses/cve-2026-68525-apache-tomcat-auth-bypass/) |
| `CVE-2026-77998` | miniOrange | miniOrange SAML SSO for Joomla < 11.0.2, SAML SP Single Sign On - Login with ADFS < 6.4, SAML SP Single Sign On - SAML SSO login with Google Apps < 6.4 | Authentication Bypass | Critical | [Read](./analyses/cve-2026-77998-miniorange-saml-joomla-auth-bypass/) |
| `CVE-2026-18963` | Red Hat / Keycloak Project | Keycloak 26.0.0 - 26.7.1 | Auth Bypass | Critical | [Read](./analyses/cve-2026-18963-keycloak-auth-bypass/) |
| `CVE-2026-10053` | GitLab B.V. | GitLab CE/EE 18.8 - 19.2.1 | Path Traversal / Arbitrary File Write | High | [Read](./analyses/cve-2026-10053-gitlab-npm-path-traversal-rce/) |
| `CVE-2026-77647` | SPIP | SPIP < 4.4.20 | Code Injection / RCE | Critical | [Read](./analyses/cve-2026-77647-spip-pre-auth-rce/) |
| `CVE-2026-19478` | GitLab B.V. | GitLab CE/EE 18.2-19.2.3 | Authorization Bypass | Critical | [Read](./analyses/cve-2026-19478-gitlab-graphql-bypass/) |
| `CVE-2026-55674` | Discourse Project | Discourse 3.5.0.beta2 - 2026.6.0 | XSS (Cache Poisoning) | Critical | [Read](./analyses/cve-2026-55674-discourse-xss/) |
| `CVE-2026-75143` | FFmpeg | FFmpeg 4.4 - 9.0 | Heap Buffer Overflow | Critical | [Read](./analyses/cve-2026-75143-ffmpeg-rist-heap-oob-write/) |
| `CVE-2026-18051` | BoldGrid | W3 Total Cache < 2.10.5 | Path Traversal (Arbitrary File Write) | Critical | [Read](./analyses/cve-2026-18051-w3-total-cache-arbitrary-file-write/) |
| `CVE-2026-18366` | Automast Ltd | Events Manager 7.1 - 7.4.0.1 | Privilege Escalation | Critical | [Read](./analyses/cve-2026-18366-events-manager-privilege-escalation/) |
| `CVE-2026-47686` | patriksimek (vm2 project) | vm2 <= 3.11.5 | Sandbox Escape / RCE | Critical | [Read](./analyses/cve-2026-47686-vm2-sandbox-escape-rce/) |
| `CVE-2026-15571` | Keycloak | Keycloak 26.7.x, 26.6.x | Authentication Bypass | High | [Read](./analyses/cve-2026-15571-keycloak-account-linking-auth-bypass/) |
| `CVE-2026-42945` | F5 / NGINX Inc | NGINX Open Source, NGINX Plus 0.6.27-1.30.0 | Heap Buffer Overflow | Critical | [Read](./analyses/cve-2026-42945-nginx-rift-heap-overflow/) |
| `CVE-2021-20295` | QEMU Project | QEMU 2.6.0-5.0.x; libslirp <= 4.3.0 | Out-of-Bounds Read | Medium | [Read](./analyses/cve-2021-20295-qemu-slirp-ipv6-oob-read/) |
| `CVE-2026-56654` | Gitea Project | Gitea 1.26.4 and earlier | Privilege Escalation | Critical | [Read](./analyses/cve-2026-56654-gitea-token-scope-escalation/) |
| `CVE-2026-19598` | The Pods Team | Pods - Custom Content Types and Fields 3.3.0-3.3.9 | Authorization Bypass | Critical | [Read](./analyses/cve-2026-19598-pods-auth-bypass/) |
| `CVE-2026-28185` | rtCamp | Log in with Google 1.4.2 | Auth Bypass | Critical | [Read](./analyses/cve-2026-28185-login-with-google-auth-bypass/) |
| `CVE-2026-34486` | Apache Software Foundation | Apache Tomcat 9.0.116, 10.1.53, 11.0.20 | Encryption Bypass / RCE | High | [Read](./analyses/cve-2026-34486-tomcat-tribes-rce/) |
| `CVE-2026-3195` | QEMU Project | QEMU 8.2.0-10.2.1 | Heap Buffer Overflow | High | [Read](./analyses/cve-2026-3195-qemu-virtio-sound-heap-oob/) |
| `CVE-2025-12464` | QEMU Project | QEMU 8.1.0 - 10.1.2 (e1000 network device) | Buffer Overflow | Medium | [Read](./analyses/cve-2025-12464-qemu-e1000-stack-oob/) |
| `CVE-2019-10349` | Jenkins Project | Jenkins Dependency Graph Viewer Plugin 0.13 | Stored XSS | Medium | [Read](./analyses/cve-2019-10349-jenkins-dependency-graph-stored-xss/) |
| `CVE-2026-3842` | QEMU Project | QEMU 7.1.0 - 10.2.1 | Out-of-Bounds Write | High | [Read](./analyses/cve-2026-3842-qemu-hv-syndbg-oob-write/) |
| `CVE-2026-18391` | Automattic (WooCommerce) | WooCommerce Subscriptions < 9.1.0 | PHP Object Injection / RCE | Critical | [Read](./analyses/cve-2026-18391-woocommerce-subscriptions-rce/) |
| `CVE-2026-67282` | fabrikar.com | Fabrik 1.0.0-4.6.7 | PHP Code Injection (RCE) | Critical | [Read](./analyses/cve-2026-67282-fabrik-rce/) |
| `CVE-2026-72772` | n8n | n8n <= 2.31.4, 2.32.0 | Authentication Bypass | High | [Read](./analyses/cve-2026-72772-n8n-auth-bypass/) |
| `CVE-2026-59083` | Apache Software Foundation | Apache Tomcat 8.5.0-11.0.23 | Auth Bypass (URL-Encoding Mismatch) | Critical | [Read](./analyses/cve-2026-59083-tomcat-url-encoding-bypass/) |
| `CVE-2026-59851` | libssh | libssh 0.12.0 | Authorization Bypass | High | [Read](./analyses/cve-2026-59851-libssh-gssapi-keyex-auth-bypass/) |
| `CVE-2026-12080` | QEMU Project / Red Hat | QEMU Guest Agent 5.2.0 - 11.0.3 | Privilege Escalation | High | [Read](./analyses/cve-2026-12080-qemu-guest-agent-privesc/) |
| `CVE-2026-72585` | Grafana Labs | Grafana 11.6.9 - 13.1.3 | Authorization Bypass | Medium | [Read](./analyses/cve-2026-72585-grafana-authorization-bypass/) |
| `CVE-2026-66915` | Fabrik | Fabrik 1.0.0-4.6.6 | Pre-Auth RCE | Critical | [Read](./analyses/cve-2026-66915-fabrik-rce/) |
| `CVE-2026-72568` | Redis Labs | Redis through 8.8.1 | Out-of-Bounds Read | High | [Read](./analyses/cve-2026-72568-redis-oob-read/) |
| `CVE-2026-72899` | Metabase | Metabase 0.58.0-0.63.4 (0.58.x - 0.63.x vulnerable range) | SQL Injection | Critical | [Read](./analyses/cve-2026-72899-metabase-sqli/) |
| `CVE-2026-72898` | Metabase | Metabase 0.58.0-0.63.4 | SQL Injection | Critical | [Read](./analyses/cve-2026-72898-metabase-sqli/) |
| `CVE-2024-7347` | F5 Networks / nginx project | nginx 1.5.13 - 1.27.0 | Buffer Over-read / DoS | Medium | [Read](./analyses/cve-2024-7347-nginx-mp4-dos/) |
| `CVE-2025-24813` | Apache Software Foundation | Apache Tomcat 9.0.0-9.0.98, 10.1.0-10.1.34, 11.0.0-11.0.2, 8.5.0-8.5.100 | Path Equivalence + Unsafe Deserialization | Critical | [Read](./analyses/cve-2025-24813-tomcat-rce/) |
| `CVE-2026-13001` | Podlove Project | Podlove Podcast Publisher 4.5.1 | RCE via Arbitrary File Upload | Critical | [Read](./analyses/cve-2026-13001-podlove-rce/) |
| `CVE-2026-34966` | Gitea | Gitea 1.26.4 and earlier | SSRF | High | [Read](./analyses/cve-2026-34966-gitea-ssrf/) |
| `CVE-2026-71285` | Uptime Kuma (louislam) | Uptime Kuma 2.1.0-2.5.0 | Stored XSS | High | [Read](./analyses/cve-2026-71285-uptime-kuma-matomo-stored-xss/) |
| `CVE-2026-71327` | Traefik Labs | Traefik 3.0.0-3.6.24 and 3.7.0-3.7.9 | Authorization Bypass | High | [Read](./analyses/cve-2026-71327-traefik-route-identity-collision/) |
| `CVE-2026-14364` | Automattic Inc. (WordPress plugin ecosystem) | TrueBooker - Appointment Booking and Scheduler System <= 1.2.3 | Auth Bypass / Account Takeover | Critical | [Read](./analyses/cve-2026-14364-truebooker-auth-bypass/) |
| `CVE-2026-4878` | kernel.org (libcap maintainers) | libcap 2.04 - 2.77 | TOCTOU Race Condition | Medium | [Read](./analyses/cve-2026-4878-libcap-toctou-race-privilege-escalation/) |
| `CVE-2026-17594` | Sonatype | Nexus Repository 3 (CE and Pro) 3.0.0-3.94.x | Privilege Escalation | High | [Read](./analyses/cve-2026-17594-nexus-privilege-escalation/) |
| `CVE-2026-64638` | WordPress | WordPress Core 4.7.0-7.0.2 | Pre-Auth RCE via XSS | High | [Read](./analyses/cve-2026-64638-wordpress-xss2shell-rce/) |
| `CVE-2026-71238` | DjangoCRM | DjangoCRM 0.91 - 2.4.0 | Information Disclosure | Critical | [Read](./analyses/cve-2026-71238-djangocrm-debug-disclosure/) |
| `CVE-2026-71269` | OpenJS Foundation | Node-RED 3.0.0-5.0.4 | Denial of Service | High | [Read](./analyses/cve-2026-71269-node-red-dos/) |
| `CVE-2026-35210` | OpenCTI Platform / Filigran | OpenCTI < 7.260326.0 | Authorization Bypass | High | [Read](./analyses/cve-2026-35210-opencti-authorization-bypass/) |
| `CVE-2026-9082` | Drupal | Drupal core 8.9.0 - 11.3.9 (PostgreSQL) | SQL Injection | Critical | [Read](./analyses/cve-2026-9082-drupal-sql-injection/) |
| `CVE-2026-42208` | BerriAI | LiteLLM 1.81.16-1.83.6 | SQL Injection | Critical | [Read](./analyses/cve-2026-42208-litellm-pre-auth-sqli/) |
| `CVE-2026-69251` | FlowiseAI | Flowise <= 3.1.2 | Code Injection / RCE | Critical | [Read](./analyses/cve-2026-69251-flowise-authenticated-rce/) |
| `CVE-2025-8110` | Gogs Project | Gogs 0.13.0-0.13.3 | Arbitrary File Write via Symlink Following | High | [Read](./analyses/cve-2025-8110-gogs-symlink-rce/) |
| `CVE-2026-66012` | SiYuan (Open Source) | SiYuan kernel 3.7.0 - 3.7.1 | Auth Bypass | Critical | [Read](./analyses/cve-2026-66012-siyuan-auth-bypass-admin-takeover/) |
| `CVE-2026-18363` | osTicket / Enhancesoft LLC | osTicket 1.17.x and 1.18.0-1.18.3 | Auth Bypass | Critical | [Read](./analyses/cve-2026-18363-osticket-password-reset-bypass/) |
| `CVE-2026-44966` | shepherdwind / Apache Velocity project | Velocity.js (velocityjs) 0.3.1 - 2.1.5 | Prototype Pollution | High | [Read](./analyses/cve-2026-44966-velocityjs-prototype-pollution/) |
| `CVE-2026-45668` | TriliumNext | Trilium Notes 0.0.9 - 0.102.1 | Path Traversal + RCE | Critical | [Read](./analyses/cve-2026-45668-trilium-notes-rce-path-traversal/) |
| `CVE-2026-47668` | DbGate | DbGate 7.1.8 and prior | Remote Code Execution | Critical | [Read](./analyses/cve-2026-47668-dbgate-rce/) |
| `CVE-2026-24061` | GNU Project | GNU Inetutils telnetd 1.9.3-2.7 | Argument Injection / Auth Bypass | Critical | [Read](./analyses/cve-2026-24061-inetutils-telnetd-auth-bypass/) |
| `CVE-2026-63030` | WordPress | WordPress 6.9.0-6.9.4, 7.0.0-7.0.1 | Route Confusion / RCE | Critical | [Read](./analyses/cve-2026-63030-wordpress-wp2shell-rce/) |
| `CVE-2026-42151` | Prometheus | Prometheus 2.48.0-3.5.2, 3.6.0-3.11.2 | Information Disclosure | High | [Read](./analyses/cve-2026-42151-prometheus-info-disclosure/) |
| `CVE-2026-37709` | Grokability | Snipe-IT 8.4.0 and before | Authorization Bypass | Critical | [Read](./analyses/cve-2026-37709-snipe-it-authorization-bypass/) |
| `CVE-2026-33589` | - | Open Notebook 1.8.3 | Path Traversal / LFI | High | [Read](./analyses/cve-2026-33589-open-notebook-lfi/) |
| `CVE-2026-7482` | Ollama Project | Ollama < 0.17.1 | Heap Out-of-Bounds Read / Info Disclosure | Critical | [Read](./analyses/cve-2026-7482-ollama-heap-oob-read/) |
| `CVE-2026-27960` | OpenCTI-Platform | OpenCTI 6.6.0-6.9.12 | Authentication Bypass | Critical | [Read](./analyses/cve-2026-27960-opencti-auth-bypass/) |

> Full analyses live in their own subdirectories. Browse [`/analyses`](./analyses) for the complete list.

---

## The Collective

1dayexploit is a small, closed team of offensive security researchers publishing technical deep-dives into recently disclosed vulnerabilities.

For our own coordinated-disclosed CVEs, see [`advisories`](https://github.com/1dayexploit/advisories).

---

<div align="center">

<sub>Responsible research. Defenders and red teamers alike.</sub>

</div>
