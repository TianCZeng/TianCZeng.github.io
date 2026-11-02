# TianCZeng.github.io

Personal academic website for Tianchu Zeng — https://TianCZeng.github.io

A single hand-written `index.html` (HTML + CSS + a small vanilla-JS block). No build
step, no framework, no dependencies. Edit the file, commit, push — GitHub Pages redeploys
in a minute or two.

## Layout

```
index.html                          the whole site
assets/
  images/                           see assets/images/README.md
    portrait.jpg
    work-biophysical-brain-models.png
    work-statistical-validity.png
    work-brain-foundation-models.png
    beyond-research.jpg
    whackamon-logo.webp
  cv/
    TianchuZeng_Academic_CV.pdf     linked from the hero and the Contact section
docs/                               planning notes, image originals, and the master CV
                                    (TianchuZeng_master_CV.docx) — git-ignored
```

Use `docs/Memory.txt` and the current Word CVs for facts on the page (advisors, research
interests, projects, software). Existing PDFs can lag the Word files. Export the PDF
into `assets/cv/` when requested, and walk the sections below to sync the site.

## Page structure

`Hero → News → Selected Work → Publications → Talks, Awards & Teaching → Open Source → Background → Beyond Research → Contact`

The hero is the "about me". **Background** holds only the Tsinghua undergraduate story, so
it sits near the end as the bridge into the personal sections rather than between News and
Selected Work.

Keep formal citations in Publications. Brief achievement highlights may repeat near the
top of the page, with the supporting methods, findings, and individual roles in Selected Work.

- **Selected Work** explains *what the problem is and what we did*. Each entry is a small
  figure thumbnail on the left and the text on the right; the thumbnail is a visual label,
  not a display figure, so it has no caption and links to the full-size PNG. The section
  deliberately carries no author lists.
- **Publications** carries the formal citations — authors, venue, year, links — once. The
  three `<ol class="pubs">` blocks run journal articles → preprints →
  conference proceedings, so current work sits above the 2022 undergraduate papers. They
  continue one shared counter with hard offsets (`style="counter-reset: pub N"`), so adding
  an item to an earlier block means bumping N in every later block. Author lists follow the
  CV, including the `⁺` co-corresponding markers.
- **News** records milestones as dated one-liners. The hero also highlights the
  co-first-author Nature Methods study and the scale of the brain-modeling work.
- **Open Source** is one `.repo` card each: chips + monospace name + two short paragraphs
  (what it does and my contribution, then useful implementation details) + the GitHub link. Copy an existing card to
  add one. Order is by substance, not date: research software first (DELSSOME, sharp-cv,
  the SHARP agent workflow, CBIG), then side projects (admissions-ops), then repositories I
  only contribute to — those get `class="repo repo-compact"`, a role chip, and a single
  paragraph (see career-ops). A project that is built but not yet public keeps a card with a
  `Release in preparation` chip, a plain (unlinked) `<h3>`, and no `.linkrow`; swap in the
  repo slug and the link when it goes public. The SHARP agent workflow is the current one.
- **Advisors** are named once, in the hero fact row, with their institutions in brackets.
  Thomas Yeo → the Yeo lab page; Tom Nichols → his Google Scholar profile. Background carries
  only the Tsinghua story, so it does not repeat the hero. The Tsinghua advisors
  (Jianming Hu, Yi Zhang) are named in Background only, unlinked.
- **Research summary** lives once, in the hero pitch. Background and Selected Work do not
  restate it.
- **Talks, Awards & Teaching** groups by *title*, not by appearance: when one talk or poster
  went to several venues, list the title once and put the venues in a nested `<ul class="venues">`
  rather than repeating the title per venue.

When adding a paper, add the citation to **Publications**. Only promote it to **Selected
Work** if you have a figure and something to say about it beyond the citation.

## Editing notes

- **Images** — overwrite the file of the same name in `assets/images/`. Paths are explicit,
  so keep filenames exactly as they are. See `assets/images/README.md`.
- **CV** — overwrite the PDF in `assets/cv/` (English only). The links use `target="_blank"`, so the PDF
  opens in a new tab and the browser's own viewer handles saving.
- **Job-search line** — the hero fact row has a `Next` entry saying I expect to complete my PhD
  in 2027 and am seeking industry roles or postdoctoral positions in AI and neuroscience,
  particularly AI for science and computational neuroscience, anywhere in the world (with a
  light-hearted line about visa sponsorship), plus a mailto link; delete that one `<li>`
  when the search is over.
- **Footer** — copyright, Whackamon, and Back to top only. The contact links live in the
  hero and the Contact section, so the footer does not repeat them.
- **Tone** — Beyond Research and Contact stay personal and light; they do not need to
  tie back to research.
- **Names** — the hero shows the English name in `<h1>` and the Chinese name below it in
  `<p class="name-zh" lang="zh-Hans">`; the same pair is mirrored in the JSON-LD block as
  `name` / `alternateName`.
- **Dark mode** — follows the system setting; the header toggle overrides it and the choice
  is remembered in `localStorage`.
- **Theme colours** — all in the `:root` custom properties at the top of the `<style>` block,
  with a matching dark set. Change them in both places.
- **Adding a nav item** — add the link in `.nav-links` and give the section a matching `id`.
  The scroll-spy picks it up automatically.

### Research wording

- Introduce DELSSOME as a deep-learning framework, SHARP as a statistical method that
  redesigns cross-validation, and CBIG as an open-source neuroimaging software repository.
  Prefer these descriptions over full acronym expansions.
- DELSSOME's 50–100× fitting speedup is relative to Euler-based optimization, excluding
  one-time training-data generation and network training. The 1,500–8,000× figure is a
  different metric: evaluating one candidate's fit vs. numerical simulation. Simulation remains for validation.
  E/I estimates are model-derived; avoid unverified priority claims.
- SHARP's 59% finding concerns re-analyzed studies whose abstract claims relied on invalid
  tests: at least one supporting comparison lost significance after accounting for correlation.
  It is not a percentage of claims or of all 184 reviewed studies.
- Describe the agent workflow as based on SHARP's meta-analysis procedures. Its relationship
  to the original review and the claimed 200+ paper count await clarification. Automated checks
  should be described concretely, without implying guaranteed extraction or interpretation accuracy.
- Keep brain-foundation-model comparisons both across foundation models and against classical
  methods; use “Manuscript in preparation” until a public preprint is confirmed.

## Preview locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

A local server is not strictly required any more, but relative paths behave more like the
deployed site than `file://` does.

## Still to do

- [ ] Confirm the official English wording of the National Level II Athlete designation.
- [ ] Swap the *Nature Methods* link from the bioRxiv preprint to the journal DOI once it
      is issued (two places: Selected Work entry 1, and Publications item 1).
- [ ] Add the *Nature Methods* **Research Briefing** DOI once it is published, and link the
      title (two places: Publications item 2, and the Aug 2026 News line). Until then the
      Briefing's own text is under embargo — keep the site to title plus status only.
- [ ] When the brain-foundation-models preprint goes up, link it from Selected Work entry 3
      and add its citation (Ling, Z., Dong, Z., Zeng, T., … Yeo, B. T. T.) back to the
      Publications preprints block, bumping the conference block's counter-reset to 7. It is
      removed from Publications for now and is not listed in the CVs; Selected Work keeps it.
- [ ] Selected Work entry 2 is back to the split-half schematic as its thumbnail. The
      prevalence panels (69% / 59% dot matrices) are the stronger *finding*, but they are
      near-square and illegible at thumbnail size, where only the silhouette registers —
      and their numbers are already bolded in the adjacent text. They are kept at
      `docs/originals/SHARP_prevalence.png` and would work well as a display figure shown
      at full width, just not as a label in the left column.
- [ ] Both the CV and the site now say only "bioRxiv preprint / under review" for the SHARP
      manuscript. Name the journal once it is accepted, not before.
- [ ] Add the *Alzheimer's & Dementia* DOI once the paper is published, and link the title
      (Publications item 3). It was accepted with no preprint and no DOI, so the entry is
      currently title plus status only.
- [ ] Add a PyPI link to the sharp-cv card once a release is verified. The site currently
      directs readers to the repository for installation instructions.
- [ ] Give the SHARP agent workflow card its repo slug and GitHub link when it goes public,
      and drop the `Release in preparation` chip.
- [ ] Check the AI4X 2025 poster title — Google Scholar records it as *"Optimizing
      Biophysically-Plausible Large-Scale Circuit Models With Deep Neural Networks"*,
      which differs from the title currently listed under Talks. The three posters now
      share one grouped title, so if AI4X really used a different one it needs its own
      entry rather than an edit to the shared title.
- [ ] Add the itch.io URL to the Whackamon card if you want a second play link — the CV
      mentions the release but the site currently links `whackamon.com` only.
- [ ] Add homepage links for the Tsinghua advisors (Jianming Hu, Yi Zhang) in Background once
      the right pages are confirmed.
- [ ] career-ops moved from `santifer/career-ops` to `career-ops-hq/career-ops`; the star
      count chip on its card ("70k+") was correct on 2026-09-08 and will need bumping
      occasionally.
