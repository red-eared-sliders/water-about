# water-about — Wiki-Style Obsidian Vault

An encyclopedic, wiki-style Obsidian knowledge base covering water science, aquatic chemistry, biological filtration, and habitat water systems for Red-Eared Sliders.

> Looking for operational logs, SOPs, and troubleshooting runbooks? See the companion vault: [`red-eared-sliders/water`](https://github.com/red-eared-sliders/water).

## Opening in Obsidian

1. Clone this repository:
   ```bash
   git clone https://github.com/red-eared-sliders/water-about.git
   ```
2. Open Obsidian -> **Open folder as vault** -> select the `water-about/` directory.
3. Start at [`00_Main_Page.md`](./00_Main_Page.md) or browse [`00_Index.md`](./00_Index.md).

## Vault Layout

```text
water-about/
├── .obsidian/                 # Preconfigured Obsidian vault settings & wiki graph color groups
├── 00_Main_Page.md            # Wiki Main Page with topic portals & featured articles
├── 00_Index.md                # Complete A–Z master directory
├── 00_Inbox/                  # Article stubs & drafts before promotion
├── 01_Fundamentals/           # Water (H2O), dissolved oxygen, temperature & thermoregulation
├── 02_Chemistry/              # pH & buffering, GH/KH hardness, chlorine & chloramine
├── 03_Biology_and_Ecology/    # Nitrogen cycle, beneficial bacteria/biofilm, algae & clarity
├── 04_Equipment_and_Systems/  # Filtration types & water testing methods
├── 05_Templates/              # Wiki Article, Portal Page, Glossary Entry & Changelog templates
├── 06_Changelog/              # Daily wiki curation logs (YYYY-MM-DD)
├── 07_Glossary/               # Atomic, cross-linked glossary definitions
└── 99_Attachments/            # Diagrams, charts, and media
```

## Wiki Conventions

- **Wikilinks everywhere:** Notes link using `[[Folder/Note|Display Text]]` so the Obsidian graph stays densely connected.
- **Structured frontmatter:** Every page declares `title`, `aliases`, `type` (`portal`, `article`, `glossary`, `changelog`), and `tags`.
- **Clean Git hygiene:** Dynamic Obsidian workspace files (`.obsidian/workspace*.json`, `.obsidian/cache/`, `.trash/`) and secrets are excluded via [`.gitignore`](./.gitignore).
