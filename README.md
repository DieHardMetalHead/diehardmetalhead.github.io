# Workflow: Adding Projects & Engineering Notes

## 1. Add a New Project
1. Put your photos and Python-exported plots in a folder under `assets/media/projects/<project-slug>/`.
2. Create `_projects/<project-slug>.md` with this header:

```markdown
---
title: "Your Project Title"
date: 2026-12-15
category: "PCB & AFE"
spec: "4-Layer • 50x50 mm"
summary: "One- or two-sentence summary shown on the home page card."
thumbnail: "/assets/media/projects/<project-slug>/photo.webp"
---

## Hardware & Measurements

![Bench setup](/assets/media/projects/<project-slug>/photo.webp)
*Optional italic caption under the image.*

| Parameter | Target | Measured |
| :--- | :--- | :--- |
| Ripple | < 5 mV | 2.3 mV |
```

When you push to GitHub, the home page card and `/projects/<project-slug>/` page are generated automatically.

## 2. Add a New Engineering Note
Create `_notes/YYYY-MM-DD-note-slug.md`:

```markdown
---
title: "Your Note Title"
date: 2026-12-15
summary: "Short summary shown under the title."
---

Write your note in Markdown here.
```
