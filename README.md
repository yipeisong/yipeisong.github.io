# yipeisong.github.io

Personal static hosting portal with **namespace-isolated directories** so independent projects, blogs, tools, and encrypted private pages can coexist cleanly without style/script/storage conflicts.

## Directory Isolation Convention

```text
.
├── .nojekyll               # Raw static serving (safe for any future frontend build)
├── robots.txt              # Blocks crawlers from /trips/ while keeping public sections indexable
├── index.html              # Independent root portal (freely replaceable anytime)
├── trips/                  # Isolated private/encrypted pages (unlisted, noindex, zero root links)
│   ├── index.html          # Directory listing disabled
│   └── <slug>/             # Self-contained bundle (own styles/JS & scoped localStorage)
├── blog/                   # (Reserved for future blog / notes)
├── projects/               # (Reserved for future project demos)
└── tools/                  # (Reserved for future standalone web utilities)
```
