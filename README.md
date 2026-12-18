# Peng Kuang's personal website

A responsive, static academic homepage styled to match [Yujin Tang’s homepage](https://yyyujintang.github.io/) for [Peng Kuang](https://krumperisok.github.io/), built with semantic HTML and CSS. No JavaScript, build step, or external font downloads are required.

## Preview locally

Open `index.html` in a browser, or run:

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:4173`.

## Updating the page

- Edit the biography, profile links, and publication content in `index.html`. The page uses a sticky profile sidebar, Georgia typography, blue links, and compact publication rows; paper titles link directly to the papers, with italic full venue names, bold red abbreviations, and publication years.
- Add news items to the `news-list` in `index.html`, newest first. Use confirmed milestone or announcement months in both the visible date and `<time datetime="YYYY-MM">`, or just `YYYY` when the month is unknown. Keep news focused on 2026 onward, conference publications, open-source releases, and career milestones; omit preprint announcements. Keep all updates in the same scrollable news list. Conference appearance updates use the conference month. Explicit acceptance announcements use the confirmed announcement month; the December 2026 acceptance news follows the author’s update on December 18.
- Use compact Paper, Code, and Project link buttons beneath publication venues. Every paper gets a Paper button; add Code and Project only when the public repository or dedicated project page is verified as belonging to that paper.
- Adjust colors and typography using the variables at the top of `stylesheet.css`.
- Keep publication figures in `images/`; the layout displays them without cropping except `Rethinking.png`, which uses a CSS crop to show subfigure (a), including its caption, while preserving the source image.
- Education, internships, and honors follow the résumé’s documented details, with award years confirmed by Peng; omit unconfirmed start dates. Institution logos and their source log are in `images/institutions/`.
- The profile photo is `images/peng.jpeg`.
- Keep the page title, description, Open Graph, and Twitter metadata in `index.html` consistent with the research introduction. Sharing previews use the profile photo. The blue PK favicon lives in `images/favicon/` as SVG, a 16/32/48px ICO fallback, and a 180px Apple touch icon.
- `Research_Reseme*.pdf` files are private reference material. Keep them ignored, unlinked, and out of commits and deployments. Do not disclose submission venues on the public page.
- Import any new bibliography entries verbatim from a trustworthy online source and maintain the required provenance log; never reconstruct or edit bibliography metadata by hand.
- Official citation exports for the October 2026 publication update are in `_bibliography/`, with source URLs, retrieval dates, and SHA-256 checksums in `_bibliography/provenance.json`. These files are excluded from the built site. KV-PRM's NeurIPS 2026 venue label follows the author-provided résumé; its arXiv citation export is preserved unchanged.

- December 2026 update: research direction, expected graduation (May 2030), STITCH/BabelArena ICLR 2027 acceptance, TIM-PRM EACL 2027 Findings acceptance, and the new OpenReview links follow the December 18 résumé. The ICLR news total of three includes Learning to Communicate (https://openreview.net/forum?id=owvLYlVH0T), as confirmed by Peng; it is intentionally omitted from Selected Publications. Official citation exports stay unchanged even when the displayed acceptance labels are newer. TIM-PRM’s author remains Wentao Liu per the arXiv export; the résumé spells it Wenchao Liu.

- Selected Publications contains four first-author main-conference papers (STITCH, BabelArena, KV-PRM, and Optimal Aggregation), plus Agent Primitives; TIM-PRM (EACL Findings) stays last. Keep the EACL acceptance in the publication entry only, without a separate news item.
