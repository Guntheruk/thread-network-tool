# Mac Eero developer alpha: tester quickstart

> [!WARNING]
> **Eero joins may revert after a restart.** Keep Join off working networks. Use only isolated spare equipment with an empty source network. If a result is uncertain, stop and check status without retrying. [Read the evidence and test criteria](EERO-PERSISTENCE.md).

This developer prerelease welcomes code review and isolated testing. The packaged join has been tested with synthetic peers; retail Eero migration and recovery remain unverified. The Mac package is ad hoc signed, with no Developer ID or notarization; clean-Mac installation and full-app execution on Intel hardware are unverified. General household pilot participation has separate [pilot gates](PILOT.md). See the [acceptance record](MAC-ALPHA-ACCEPTANCE.md) for compiled-code evidence and the [release assets](RELEASE-ASSETS.md) for the published ZIP's source and checksum.

**Do not use a working household as a test network.** A real join needs a separately authorized, controlled setup. The action changes the entire source Thread network, not just the Eero you select. It can interrupt that network, does not move accessories, and has no automatic rollback. The source must have no accessories; independently inventory it and all source Eeros. A missing advertisement or an empty list in the app does not prove the network is empty or that every Eero is present.

## Prepare

- Use the exact prerelease package named in the release asset record. The ordinary package is read-only; the Mac alpha download includes the join worker. If macOS blocks it, report the message; trusted signing, notarization and installation are open work. Developers can build locally using [the packaging guide](MACOS-BUILD.md).
- Identify the **Network to keep** and the **Eero Thread network to move** (the empty source). You need the complete Active operational dataset for each. Treat both datasets as passwords: do not put them in messages, screenshots, reports or command lines.
- For the Eero source, choose the guided eero route and copy its Active operational dataset from the eero app. The guide does not prescribe a fixed vendor menu path. For Network to keep, use an existing authorized Home Assistant import or Advanced entry. Home Assistant is optional; the Mac app cannot retrieve Apple credentials. Do not regenerate credentials to make a test possible.

## Review a controlled setup

1. Open **Join Eeros to a network** in the top action row. Use **Find routers** when needed. Discovery is only an advertisement, not proof of identity or a complete inventory.
2. Set up **Network to keep**, select its router and choose **Check Network to keep**. Set up **Eero Thread network to move**, then **Check Eero** for each source router. Resolve failed, missing, changed or mismatched endpoints before proceeding. Link-local IPv6 addresses with a zone identifier are unsupported.
3. Confirm from your independent inventory that the source is your Eero network, every source Eero is represented and the source has no accessories. Read the whole-source review. Only proceed through the final confirmation if the controlled operation has been explicitly authorized and the details remain correct.
4. Keep the app in the foreground while it waits for propagation and performs its bounded read-only checks. A configuration-verified result means the original source endpoints repeatedly authenticated with the target settings and the target stayed unchanged; it does not prove accessory connectivity, radio coverage or a working Thread data path.

## If interrupted or uncertain

Stop and preserve the result. **Do not repeat the join**, reset devices, regenerate credentials or assume a timeout means nothing happened. A response can be lost after a change was sent, and rollback is not guaranteed. If the app is closed, backgrounded or the screen is left, automatic checks stop; after reopening, recovery checks are manual. Re-enter the same two credentials and use the original endpoint bindings. Changed or missing endpoints need attention rather than substitution. If the app cannot establish the result, leave the operation unresolved and seek help before any further change. See [alpha recovery details](MAC-ALPHA.md).

## Share a useful, safe report

The app offers a **Redacted report** preview and optional copy. Review it before sharing. It is an assessment report, not proof of a completed move. Share the exact app build, macOS version and architecture, the stage reached, the visible result category and a redacted report if useful. Do not share datasets, keys, tokens, network or household names, addresses, device identities, screenshots containing them, raw logs or the app's private recovery files. Report sharing is optional and does not enroll you in telemetry or research.
