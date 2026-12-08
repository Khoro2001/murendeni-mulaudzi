# Murendeni Mulaudzi · Portfolio

Personal portfolio of **Murendeni Mulaudzi**, Junior Data Engineer and Microsoft Certified Azure Data Engineer Associate.

🔗 **Live site:** https://khoro2001.github.io/murendeni-mulaudzi/

The site brings together my 14 live projects, each linked to its live page and source code: 11 data projects (data engineering, database development, analytics and BI, DevOps and real-time machine learning) and 3 software projects (a Java inventory system, a learning management system and a computer-vision dart scorer).

## Tech stack

| Area | Tools |
|---|---|
| 3D scene | Three.js: an isometric data pipeline (sources → ingest chip → bronze/silver/gold warehouse → dashboard and ML model) with data packets moving through the pipes, soft shadows and drag-to-rotate |
| Interface | HTML, CSS and JavaScript, no framework or build step |
| Design | Clean dark theme with one accent colour, Geist and Geist Mono type, frosted-glass panels, monitoring-style metric tiles, pipeline chips on every project card, 3D card tilt and scroll reveals |
| Accessibility | Respects `prefers-reduced-motion`, semantic sections, responsive down to small phones |
| Hosting | GitHub Pages |

## Folder structure

```
murendeni-mulaudzi/
├── index.html            # the whole site: markup, styles, scripts and the 3D scene
├── assets/
│   └── murendeni.jpg     # profile photo
├── vendor/
│   ├── three.module.min.js   # Three.js r164
│   ├── RoomEnvironment.js    # environment lighting
│   └── RoundedBoxGeometry.js # rounded blocks for the 3D scene
└── README.md
```

## New projects appear automatically

When the page loads it asks the GitHub API for the public repositories on [Khoro2001](https://github.com/Khoro2001) and adds new ones as project cards. The project counts on the page update to match.

- **Shown:** public repositories (not forks or archived) created after 8 December 2026, and any older repository with the topic `portfolio`.
- **Hidden:** any repository with the topic `hide-from-portfolio`.
- **Card content:** the repository's description, its language and topics (the topics also set the filter, e.g. `data-engineering`, `postgresql`, `power-bi`, `kubernetes`), and its website. The *Live dashboard* button links to the repo's Website field or its GitHub Pages site.

The 14 main projects are written by hand in `index.html`, so they keep their pipeline, key result and stack.

## Contact

- Email: [khorodev@gmail.com](mailto:khorodev@gmail.com)
- LinkedIn: [linkedin.com/in/khoro-dev](https://www.linkedin.com/in/khoro-dev)
- GitHub: [github.com/Khoro2001](https://github.com/Khoro2001)
