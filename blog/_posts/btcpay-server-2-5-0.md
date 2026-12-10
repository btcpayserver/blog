---
title: "BTCPay Server 2.5.0: Storefront Languages, Plugin Management and Security Fixes"
date: 2026-12-10
author: Pavlenex
category:
  - "releases"
tags:
  - "btcpay-server"
  - "release"
  - "2.5.0"
  - "security"
coverImage: "/images/btcpay-2-5-featured.png"
---

We are releasing **BTCPay Server 2.5.0**. You can now choose separate languages for your dashboard and storefront, control how long invoice and receipt links stay public, and set expiry dates and request restrictions on API keys. We’ve also simplified the Installed Plugins page and added an option to turn off the admin interface on servers managed through the API. This release includes security fixes, and we recommend that all server operators update. We’re also launching **Security Switch**, a new plugin that can lock down your server or disable an affected plugin when a security advisory applies.

## 🛡️ Security

We committed to prioritizing security fixes in our [response to the August incident](/btcpay-server-security-incident-response-and-next-steps/).

Since September, we’ve closed more than **380 security advisory reports**, over 180 of them since 2.4.7. In the same period, we’ve worked through nearly **2,000 findings** in [BTCPay Warden](#btcpay-warden): we fixed more than 1,100 and ruled out over 800 as false positives or duplicates.

Thank you to [Anthropic](https://www.anthropic.com/) for giving us early access to advanced models for security research and sharing findings through its [OSS Scanner program](https://red.anthropic.com/oss-scanner/). That gave us a chance to find and fix vulnerabilities before attackers could use the same capabilities against BTCPay Server.

We’ve also reviewed reports from [independent researchers](#-thank-you), [Project Loupe](https://www.projectloupe.org/), the [Bitcoin Red Team](https://opensats.org/funds/red) and [Prem AI](https://www.premai.io/). If you find a vulnerability, please use our [private reporting process](https://docs.btcpayserver.org/BTCPayServer/Security/).

### BTCPay Warden

We built **BTCPay Warden** in collaboration with [Ark Labs](https://arklabs.xyz/) and Prem AI to keep up with the reports. It’s our self-hosted security review tool for BTCPay Server and the projects around it, including NBitcoin, our e-commerce integrations, Plugin Builder and the Docker deployment.

Warden uses AI models to review source code and looks for the authorization and payment-logic bugs that pattern-matching scanners tend to miss. It tries to disprove its own findings against the code before we look at them, and it checks our dependencies for known vulnerabilities every day.

Reports from GitHub, email and external scanners land in the same place. Warden checks each one against the code revision it describes and points out findings we already track, so maintainers can decide what’s a duplicate. We can then file a finding privately on GitHub or link it to an existing advisory, and re-check it once a fix lands.

We’re going to **open source Warden** so anyone can run it on their own projects.

### New plugin: Security Switch

Kukks built **Security Switch** to protect your server when a security advisory affects it and you aren’t around to respond. It works as a kill switch for affected plugins and can lock down BTCPay Server itself.

Every hour, Security Switch checks BTCPay’s public advisory feed against the versions of BTCPay Server and the plugins you run. When an advisory applies, it alerts your server admins and, depending on your settings, it can:

- **Disable the affected plugin.** This is on by default, but you can opt out.
- **Put BTCPay Server into lockdown mode** when the advisory affects BTCPay Server itself. Checkout and regular web and API access pause until the server is updated or an admin overrides the advisory, while background services keep running. Server admins can still sign in, review the advisory and request an update on supported deployments. This is also on by default, but you can opt out.
- **Update automatically**, if you opt in. You can turn on automatic updates for BTCPay Server on supported deployments and for each plugin separately. Once on, Security Switch installs regular releases as well as security fixes. Both are off by default.

By default, Security Switch acts only on critical advisories, and you can lower that threshold. Every matching advisory still appears in your notifications. You can also turn on lockdown mode yourself at any time, for example if you suspect your server has been compromised. Manual lockdown stays on through restarts until you turn it off.

The feed is published from the public [btcpayserver/advisories](https://github.com/btcpayserver/advisories) repository, and every change to it needs an approving review. Security Switch requires BTCPay Server 2.4.7 or later. See the [plugin listing](https://plugin-builder.btcpayserver.org/public/plugins/security-switch) and [Kukks’s video demo](https://www.youtube.com/watch?v=4TAsYxTK7sY).

## 🌍 Translation improvements

The dashboard and storefront now use the same language packs. An account or store with no language preference uses the server default. Server admins can install packs under **Server Settings > Translations**.

### Dashboard language

To change the dashboard language for your account, go to **Account > Manage account** and choose an installed language from the **User Language** dropdown next to your name.

### Storefront language

Set **Storefront language** under **Store Settings > General**. Your choice applies to customer-facing pages such as checkout, receipts, Payment Requests, Pull Payments, Point of Sale, Crowdfund and subscriptions.

### Language overrides

Server admins can correct wording in an installed language pack under **Server Settings > Translations**. Select **Edit** for the pack, find the source key in **Translations**, then add that key and your replacement wording in **Overrides** and save. The change applies wherever that pack is selected and stays in place when you update it.

## 🔑 API improvements

When you create an API key, you can choose a preset expiry or set a custom date. Use **Enable path restrictions** to further limit the key’s permissions with allow or deny rules for request paths and HTTP methods. Rules support wildcards, and the first match wins. You choose whether to allow or deny requests that match no rule. For example, you can give a script or AI agent a one-hour key that can only read invoices for a single store.

### New Greenfield endpoints

Server admins can use the Greenfield API to list, install, update, enable, disable and remove plugins. Plugin changes take effect after a restart, which you can request through the API on supported deployments. Integrations can also look up the exchange rates recorded when an invoice was created and read on-chain wallet details such as account public keys and the output descriptor.

## 🖥️ Disabling the admin interface

If you use BTCPay Server as the payment backend for another app, you can turn off the account, store and server administration pages. This also turns off browser sign-in, account recovery and the interactive API docs. Greenfield and public payment pages such as checkout stay available, and payment processing continues in the background.

Set up the API keys you need before switching. To enable the mode, use `--disableui`, set `disableui=true` in the configuration file, or set `BTCPAY_DISABLEUI=true` in BTCPay Server’s environment. Restart after changing the setting. To restore browser access, turn the setting off and restart again. [Operator guide](https://docs.btcpayserver.org/Operators/#disable-account-and-administration-ui)

## 🛠️ What else is new

- **Public invoice and receipt links** expire separately. The defaults are 30 days for invoice links and 90 days for receipts, counted from the end of the invoice’s payment monitoring period. Change either period under **Store Settings > Checkout Experience > Public Links**, or enter `0` to disable expiry. These settings also apply to existing invoices. An expired invoice link can still take the customer to a receipt that remains public.
- **Installed Plugins** brings plugin versions, available updates and pending changes together in one table. When available, you can open release notes from the **Update available** badge or copy failure details from the **Disabled** badge.
- **Bitcoin wallet** settings now show the output descriptor. The final review screen highlights **Broadcast** and warns you if you use its back or close controls after signing without broadcasting.
- BTCPay Server can now connect to **Core Lightning** through its built-in REST API.
- **Checkout settings** now explain how a single QR code lets customers pay on-chain or over Lightning.

## ⚠️ Before you upgrade

:::warning Breaking changes in 2.5.0
- **Checkout** uses your storefront language, and customers can no longer switch languages at checkout. If your store has no storefront language set, recognized checkout languages carry over on upgrade. Only English is bundled. Install or update any other language packs under **Server Settings > Translations** and check your storefront setting after upgrading. Translation dictionaries no longer inherit from another dictionary.
- **On-chain payments** now need at least one confirmation for an invoice to settle automatically.
- **Cloud storage** support for Amazon S3, Azure Blob Storage and Google Cloud Storage has been removed. Copy existing uploads to the `LocalStorage` folder in your BTCPay data directory before updating. Keep the existing filenames.
- **Payjoin v1** sending and receiving have been removed, along with the related settings and API options. Payjoin helps protect on-chain privacy by letting the sender and receiver contribute inputs to the same Bitcoin transaction. Security advisories prompted us to review our v1 implementation. Fixing it safely would add complexity we aren’t comfortable maintaining. We’re aiming to bring Payjoin back as an optional v2 plugin, and feedback from people who use it will help guide that work.
- **Servers older than 2.0.0** must upgrade to 2.0.x first.
- **Integrations** using `/payment-methods/OnChain/{cryptoCode}` should switch to `/payment-methods/{cryptoCode}-CHAIN`. The per-invoice checkout language option and the RPC wallet import option have also been removed.
:::

On a standard Docker deployment, go to **Server Settings > Maintenance > Update** or run `btcpay-update.sh` over SSH. See the [update instructions](https://docs.btcpayserver.org/FAQ/ServerSettings/#how-to-update-btcpay-server) and [full release notes](https://github.com/btcpayserver/btcpayserver/releases/tag/v2.5.0).

## 💚 Thank you

Thanks to everyone who contributed to this release.

We’re grateful to Anthropic’s [@oss-scanner](https://github.com/oss-scanner) and to the security researchers who reported issues or helped us review the findings, including [@0xGenesi](https://github.com/0xGenesi), [@456765445681](https://github.com/456765445681), [@arefki](https://github.com/arefki), [@carcabot](https://github.com/carcabot), [@DianaFoxington](https://github.com/DianaFoxington), [@DicksonWu654](https://github.com/DicksonWu654), [@furious-taro](https://github.com/furious-taro), [@Heru1933](https://github.com/Heru1933), [@hokvo](https://github.com/hokvo), [@Larslllllll](https://github.com/Larslllllll), [@let-the-dreamers-rise](https://github.com/let-the-dreamers-rise), [@lmtlssss](https://github.com/lmtlssss), [@MrHodlX](https://github.com/MrHodlX), [@Nuhiat-Arefin](https://github.com/Nuhiat-Arefin), [@ostermayer](https://github.com/ostermayer), [@OverHzn](https://github.com/OverHzn), [@roblittle083-byte](https://github.com/roblittle083-byte), [@superbot-helper](https://github.com/superbot-helper), [@tcp-raw](https://github.com/tcp-raw), [@tokenistq](https://github.com/tokenistq), [@whp-wessel](https://github.com/whp-wessel), and [@xzensuai](https://github.com/xzensuai).

If you run into an issue or have feedback, join us on [Telegram](https://t.me/btcpayserver) or [open an issue on GitHub](https://github.com/btcpayserver/btcpayserver/issues/new/choose).

The BTCPay Server team 💚
