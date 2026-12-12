# Moki portfolio preview

Moki is presented with English and Spanish project content, a featured home card, and a localized detail page. It is a closed-source project: its content sets `closedSource: true`, omits source and website URLs, and the schema rejects external links on closed-source entries.

The PNG assets in `src/assets/moki/` are real Qt Widgets captures generated on 2026-12-12 from the available local Moki pilot appearance-test executable. They show isolated, synthetic test records, including the fictional Alex Rivera / MokiDemoAdmin account. No production database or customer records were used. No Moki source files are included in this repository.

Captures were rendered with Qt's offscreen platform at 1440 × 960 using the appearance suite's `walkBothThemes` flow. The final capture run completed with 3 passed and 0 failed checks. These images document that local pilot build; they do not certify the current Moki source or a released installation.

`MokiPreview.astro` displays catalog, sales, and product form captures. The product form uses the matching application language; catalog and sales captures retain the original English UI, which the Spanish alternative text identifies. Light/dark screenshots follow the portfolio theme. Astro generates responsive WebP previews, and visitors can open each original PNG at full size. Without JavaScript, all three views remain available.

To refresh the preview, generate captures against an empty disposable database, inspect them for personal data and visual defects, and replace only the corresponding image assets. Keep both portfolio translations and the closed-source checks intact.
