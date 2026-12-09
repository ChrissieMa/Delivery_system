# Delivery document logo refresh

- Status: release_candidate; not merged or deployed.
- Fresh clean-clone base: 4af19f38ef6a51659e0c952fa0b97a1e21bc3032, origin/main. No old clone/worktree or rewritten history was reused.
- Owner's corrected final mapping: only **Package Detail** and **DRIVER DELIVERY NOTE** use the PDF-derived line logo. All other documents, including ordinary customer/batch delivery notes and the legacy print page, use the supplied three-dimensional PNG.

## Assets and consumers

`client/public/lks-delivery-logo-20261209.png` is a full-page 1400 x 936 PNG render of the supplied single-page vector PDF, preserving its design and aspect ratio. Source PDF SHA-256: `be8d763a2bece4e1691b849c3524d5fb597441c6117b4772404a534193487114`; rendered asset SHA-256: `31653a24b458a83efc49b3a72efca285e669a0fa6b0c11a783bc2833bf82f870`. DeliveryLabelCard, label-pdf, DriverNoteCard and driver-note-pdf use it.

`client/public/lks-document-logo-20261209.png` is the Owner's unchanged PNG (SHA-256 `220333757ba00a77a2d32a2ce8eefb0b49495cf6f71d8ce60379ae2fbf78516d`). CustomerInvoice, BatchInvoice and InvoicePrint use it. Their normal delivery-note headings remain unchanged; file/component names do not mean they are Quote System financial Invoices. Versioned same-origin paths prevent reuse of the old cached logo. Original source assets are retained; no business records are changed.

## Validation and release boundary

2026-12-09 HKT, workstation Node 24.14.1: all 33 tests passed, type check passed and build passed. Installation used the existing Dockerfile's `npm install --legacy-peer-deps` approach, with local lockfile generation disabled. The repository's pre-existing pnpm manifest/lock mismatch prevents frozen pnpm installation; no dependency manifest or lockfile change is included in this branding task.

Actual local built-client preview uses synthetic data and mock tRPC only. Customer delivery note loaded the corrected PNG asset. Actual Package Detail and driver-note 100 x 150 mm PDFs were generated through the existing UI, downloaded and rendered with Poppler; both contain the PDF-derived line logo, preserve aspect ratio and retain legible content within page boundaries. Synthetic screenshots/PDFs stay outside Git. Existing dimension-placeholder text in the synthetic fixture is not a production-data result.

No production reads/writes, authentication change, Airtable/schema, secret, Railway settings, merge or deployment. Merge/deployment require separate Owner approval. Rollback target is the fresh base above; preserve real business data. Previously downloaded PDFs are unchanged; newly generated documents use the new assets after deployment.
