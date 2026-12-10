# EDM-5471 handoff prototype, v2

[Open the clickable prototype](https://eldar101.github.io/edm-5471-prototype/v2/?scenario=default). This is a fixture-backed review mock, not the Flightctl UI or a live API client. The original prototype remains at the site root.

## What changed

- Follow the [UX handoff PR #87](https://github.com/flightctl/design-docs/pull/87): keep Updating as the coarse status, use one current-stage label in the list and details, provide separate stage help, preserve the status explanation, and keep history in the existing Events tab. The prototype offers direct multi-stage selection, Stage unavailable, and a separate Firmware update filter. “Applying update” is the UI label; the API selector still calls the stage `Applying`.
- Reflect the merged backend work: `Preparing` appears as Downloading; `ReadyToUpdate` stays Staged during a policy wait; `ApplyingUpdate` appears as Applying update; stable agent 1.5+ `Rebooting` appears as Rebooting; rollback reboot keeps Rolling back. Terminal rollback completion, failure, or explicit timeout ends the active stage and keeps the failure explanation under Out-of-date. Disconnection shows Unknown without an active stage. The CLI stage work is merged, though this prototype only shows the UI.
- Show the Events tab's existing Warning, Normal, and All types choices. Event text here is sample copy, since the stage and outcome event stories are not merged.
- Use one help control beside the current stage. Its popover explains the stage and shows the device's reported update message together, avoiding two adjacent help icons.

## Gaps to resolve before product implementation

- [Stage selector PR #3948](https://github.com/flightctl/flightctl/pull/3948) allows one of five stages per server query. The handoff chooses multiple stages, Stage unavailable, and a separate Firmware update filter. Those options work only on fixture data in this prototype; full-list backend semantics need agreement.
- [Delayed-report PR #3924](https://github.com/flightctl/flightctl/pull/3924) is open and the resource-version tradeoff is under review. This mock assumes the latest accepted status, but does not test report ordering.
- The [handoff PR #87](https://github.com/flightctl/design-docs/pull/87) remains in review. Its researcher approval is not engineering approval. Exact event copy and any difference between “Applying” and “Applying update” across surfaces remain open.

Source snapshot: handoff PR head `ab3e1d477d64967684d94aad5b60033a49fafbe0`; prototype backend comparison on 2026-12-09.
