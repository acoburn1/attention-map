# Research expansion — 2 October 2026

## Research direction, not a website feature

The Princeton Thalamus Conte Center is background context for finding relevant research, not a reader-facing component of this site. Use its research themes and primary publications as leads, alongside the broader literature. Do not reintroduce a center lens, project/cores directory, investigator badges, or institutional framing in the public interface. Evaluate and cite papers on their scientific relevance and evidence. This reflects the user's clarification on October 6, 2026.

The region explorer supplements the short map panels with orientation, mechanisms, experiment walkthroughs, and proposed discriminating tests for all 17 elements. Source links are attached to the relevant passages. The reference library includes the original collection and 35 additional primary papers, spanning foundational physiology through 2026.

This was a targeted literature review, not an exhaustive systematic review. Searches focused on the questions raised by the existing map and on underrepresented cortical, basal-ganglia, retinal, and projection-specific thalamic evidence. Publication pages, PubMed records, and available full text were used to check bibliographic information, species, interventions, findings, and the scope of interpretation. Reviews provide orientation; proposed tests are editorial synthesis.

Key additions and corrections:

- Separate encoding, selection bias, and behavioral readout using [Zénon & Krauzlis (2012)](https://www.nature.com/articles/nature11497), [Wilke et al. (2013)](https://pubmed.ncbi.nlm.nih.gov/23574581/), and the existing dorsal-pulvinar signal-detection study.
- Distinguish task phases and projection targets within MD using [Bolkan et al. (2017)](https://www.nature.com/articles/nn.4568), [Peräkylä et al. (2017)](https://pubmed.ncbi.nlm.nih.gov/28777058/), and the [SC–MD–FEF movement-monitoring pathway](https://pubmed.ncbi.nlm.nih.gov/14573558/).
- Label PFC control of sensory TRN as indirect via basal-ganglia intermediates, following [Nakajima et al. (2019)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6886709/). The BG→SC inhibitory output refers to SNr, not a direct striatal projection.
- Place the physiologically identified SC→pulvinar→MT route in inferior visual pulvinar, following [Berman & Wurtz (2010)](https://pubmed.ncbi.nlm.nih.gov/20445060/). The SC→dorsal-pulvinar priority arrow is marked unresolved.
- Compare target-specific visual, locomotor and state signals in mouse LP using [Bennett et al. (2019)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8638696/), [Blot et al. (2021)](https://pubmed.ncbi.nlm.nih.gov/33979633/), and the published [Neske & Cardin (2025)](https://pubmed.ncbi.nlm.nih.gov/39937647/) paper rather than its earlier preprint.
- Distinguish unchanged communication dimensionality from unchanged geometry using [Srinath et al. (2021)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8665027/). Their data concern MT–SC and V1–MT; the V4 guide presents this as a comparator.
- Identify human intracranial recordings separately from imaging, keep clinical stimulation conclusions within the studies' scope, and retain the provisional status of the [V1 theta reviewed preprint](https://elifesciences.org/reviewed-preprints/107731).

`region-content.js` contains the complete additions and their publication links. Existing map coordinates remain schematic. Pulvinar labels overlap, broad cortical/BG nodes compress multiple territories, and mouse LP subdivisions are not a one-to-one primate atlas.

## Weekly update — 5 October 2026

Last successful literature search: **2026-10-05**. First-run window: **2026-09-05 through 2026-10-05**, plus an explicitly labeled earlier addition. This is a targeted search, not a systematic review. Next run should search from **2026-09-28** through its actual run date to overlap by a week and catch delayed indexing.

Searched primary publication and PubMed records for pulvinar/LP, MD, TRN, superior colliculus and their attention/cortical/basal-ganglia interactions, using September 2026 and date variants. Checked existing titles and identifiers before adding references. No existing entries were superseded by these three additions.

Sources and date decisions:

- **Xu, Jasper & Kohn (2026)** — [PubMed / author abstract](https://pubmed.ncbi.nlm.nih.gov/42784457/), DOI `10.1016/j.celrep.2026.117989`. Online September 23. Added to visual pulvinar experiments and the digest. Interpretation is limited to the indexed author abstract; full-text details and numerical estimates were not inferred.
- **Yu et al. (2026)** — [published full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC13600250/), DOI `10.1126/sciadv.aee2152`. Published September 23; September 25 is the issue/collection date. Use the published paper rather than the November 2025 preprint. Added to MD experiments and the digest.
- **Ramezanpour et al. (2026)** — [PubMed and figure descriptions](https://pubmed.ncbi.nlm.nih.gov/42668539/) and [publisher discussion](https://doi.org/10.1016/j.isci.2026.116316). Online August 21, September 18 collection: explicitly classified as an earlier paper newly added, not a September discovery. Added to basal-ganglia experiments and the digest. The publisher discussion identifies missing sham and timing blinding; these limitations are retained.

Triage and follow-ups:

- The September SC review by Heymans, Reinhard & Farrow is a review, not a new primary finding; not added as news.
- MD itch and TRN seizure studies found in the date window were outside this update's attention focus. No equally relevant new LP or SC primary study was verified in this targeted pass; this is not a claim that none exists.
- Follow up the centromedian ultrasound paper, DOI `10.1016/j.brs.2026.103171`, before including it: the primary full-text endpoint returned 403, and online date/method details need verification. Do not use its September–October issue date as the online publication date.
- Revisit the existing V1 theta reviewed preprint (`107731`) for a version-of-record or assessment change in a future pass; no status change verified this run.
- For Xu et al., inspect full methods when accessible before adding subdivision, sample-size or quantitative communication claims. Keep human ultrasound targeting separate from the map's primate pulvinar subdivisions.

Implementation: added a Latest research panel, separate collapsed Developer notes, shareable `#latest` and `#developer-notes` links, and an archive for digest entries beyond the newest six. Three library records and three experiment walkthroughs added; network topology unchanged.

Validation: the documented Node/Playwright suite passed with Microsoft Edge: 17 guides, 41 experiment walkthroughs, 31 pathways and 95 references. Checks include the new digest source/region links, separate paper/addition dates, direct section links, keyboard expansion and focus return, existing filters, and local-file loading. Desktop (1440 px), phone (390 px) and tablet (768 px) layouts were checked for overflow; desktop and phone previews were visually inspected. `git diff --check` passed. Publication will use the existing `main`-branch GitHub Pages deployment; remote `main` matched the local starting commit before publication.

## Research follow-up — 6 October 2026

Last successful literature search: **2026-10-06**. Searched **2026-09-28 through 2026-10-06** (overlap with yesterday), plus pending older-paper checks. Next run: start **2026-09-29**, ending on its actual run date. This additional run follows the updated task instructions; it does not change the weekly cadence.

Searches covered pulvinar/LP, MD, TRN, SC and attention with late-September/October date terms, then exact-title searches on primary publisher pages and PubMed. No new narrowly relevant MD/TRN/LP paper was verified in this pass; this is a targeted search, not an exhaustive absence claim.

Added:
- **Sepe, Panormita et al.** — [primary article](https://academic.oup.com/cercor/article/36/9/bhag138/8864861), DOI `10.1093/cercor/bhag138`. Published **October 5**, despite the September issue label. Verified against publisher abstract, methods and discussion. Added to V1 experiments and linked to SC as a question, not a demonstrated route.
- **Tomić, Raimundo & Bays** — [PubMed author abstract](https://pubmed.ncbi.nlm.nih.gov/42823538/) and [publisher record](https://www.nature.com/articles/s41562-026-02573-7), DOI `10.1038/s41562-026-02573-7`. Version of record **October 1**; do not cite the 2025/May 2026 preprint instead. Added as a behavioral comparator in the basal-ganglia guide, without assigning its model to that structure.
- **Caulfield et al.** — [PubMed record and author abstract](https://pubmed.ncbi.nlm.nih.gov/42480914/), DOI `10.1016/j.brs.2026.103171`. Online **July 21**, not its September–October issue date. Resolves yesterday's bibliographic/method checkpoint via the indexed primary abstract. Full text remains inaccessible; only abstract-supported design and outcomes are used. Added to central-thalamus experiments, explicitly as an earlier paper.

New feature: optional Theory connections in the digest. The initial entry places the reward study beside the 1995 biased-competition framework and [Reynolds et al. (1999)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6782185/). This is labeled editorial synthesis, not an assertion that the newer model replaces the earlier theory or identifies its circuit. Native disclosure controls support keyboard opening/closing without motion.

Status and follow-ups:
- eLife `107731`: direct access hit a client challenge; the indexed publisher version history still lists reviewed preprint v1 (August 29, 2025). No version-of-record change verified; retain provisional status.
- The October 5 Goodale/Corneil item is commentary on Sepe et al., not a separate primary result. The primary methods specify 3–4 weeks postlesion; avoid propagating the commentary's two-week shorthand.
- Keep yesterday's Xu full-methods follow-up open. The centromedian study still warrants full-text review before dose-response, targeting-specificity or safety expansion.
- Before adding another theory connection, identify a useful conceptual comparison and verify its sources; there is no feature quota.

Upstream: fast-forwarded from `682e291` to `609b30e` before editing, preserving the user’s subtitle change. Validation: Node/Playwright suite passed with Microsoft Edge (17 guides, 44 experiment walkthroughs, 31 pathways, 98 references). Added theory-source checks plus keyboard disclosure open/close, optional-field fallback, and phone/tablet overflow coverage. Desktop and phone screenshots visually inspected. The sandbox initially blocked browser temporary files; the authorized run outside it passed. git diff --check passed. Publication uses the existing main-branch GitHub Pages workflow.

## Browser refresh follow-up — 6 October 2026

The user reported seeing new papers through the chat link but older content in their regular browser. The deployed files include the new content; both live HTML and research-script responses advertise `Cache-Control: max-age=600`. This supports caching as the likely cause; the user's regular browser cache was not inspected directly. Added a content-derived version to the research script URL, a small refresh command documented in README, and a regression check requiring the URL to match the content. Version calculation normalizes line endings for Windows/Linux consistency. Existing open documents still require reload, and HTML remains subject to GitHub Pages caching.

Validation: all three Node/Playwright checks passed, including citation integrity, navigation, keyboard disclosures, local-file loading, and mobile overflow. No layout or research findings changed. The literature-search checkpoint remains October 6 above.

## Integrated theory development — 6 October 2026

At the user's request, added a substantial historical synthesis as a permanent site section: ten circuit histories, 47 milestones, 65 cited sources, region-specific interpretations for all 17 nodes and contextual links for all 31 connections. Ten foundational/theoretical/methodological papers bring the library to 108 references. Existing 44 experiment walkthroughs remain available. The site update date is October 6; paper dates span 1971–2026. Older additions are not news. See THEORY.md for source review, interpretive decisions, access limitations and future maintenance.

The core interface now exposes Theory development in the header, reference navigation, map overview, node and edge panels, every region guide and relevant Latest research cards. Histories distinguish original proposals, correlations, interventions, method challenges and editorial synthesis. The SC–dorsal-pulvinar and other hypothetical arrows retain their limitations. Citation associations include theory sources in related-region library filtering.

Interface correction, October 6: removed the Conte Center lens, project/cores content, library affiliation badges and overview institutional framing. The underlying papers and scientific material remain. Research direction is recorded above so future updates keep the center in its intended background role.

Validation: data and browser checks cover every history, every region's history and every connection route, all milestone source references, filtering, map entry points, keyboard interaction, browser Back, local files and responsive overflow at 390/768 px. Desktop and phone screenshots reviewed. The expanded route checks caught and fixed the existing V1/V4 guide-link parser's rejection of digits. This historical review does not advance or replace the weekly literature-search checkpoint above.

## Weekly update — 12 October 2026

Last successful literature search: **2026-10-12**. Window: **2026-09-29 through 2026-10-12**, overlapping the October 6 search. Next run: start **2026-10-05** and end on its actual run date. Targeted publisher/PubMed and preprint searches covered pulvinar/LP, MD, TRN, SC, and cortical/basal-ganglia attention interactions. This is not a systematic review or an absence claim for other new papers.

- **Chen et al.**, [Nature Neuroscience](https://www.nature.com/articles/s41593-026-02480-0), DOI `10.1038/s41593-026-02480-0`: publication date October 7 verified on the indexed publisher page, with primary abstract and methods. Added to SC experiments, digest and orienting history. Direct page opens failed; indexed primary sections were accessible. Do not infer cell-type mechanisms from imaging depth.
- **Xie et al.**, [Translational Psychiatry](https://www.nature.com/articles/s41398-026-04495-4), DOI `10.1038/s41398-026-04495-4`: October 7, peer-reviewed accepted manuscript awaiting final version. Verified author list, date, sample and limitations against the indexed publisher abstract. Added as a broad clinical comparator in mdPul guide, explicitly without subdivision localization. Full methods were not available through the browser; no additional analytical details inferred.

Follow-ups: revisit Xie for the final version and independent validation; retain the unresolved Xu full-methods and centromedian-ultrasound full-text checks. Xu's PubMed record still gives September 23 online publication; the October 27 issue date in the institutional record must not be treated as a new release. eLife 107731 still lists reviewed preprint v1 (August 29, 2025) in the indexed publisher version history; no status upgrade verified. Hosford's representation-updating paper is an older-online candidate despite its October issue; defer detailed integration until its original date and full methods are checked. TRN seizure/motor and posterior-thalamic pain reports do not supply new visual-attention findings for this pass.

Implementation: two papers, two experiment walkthroughs and one theory milestone; no new interface feature. The six-entry digest now exercises its existing archive. Updated browser checks to open older entries using the disclosure control. Preserved upstream header correction 9573883. Validation: all three documented Node/Edge checks passed (17 guides, 46 experiments, 31 pathways, 110 sources). Citation references, navigation, keyboard archive expansion, local-file loading and 390/768 px overflow passed. Desktop and 390 px digest screenshots visually reviewed. The browser initially required permission for temporary files; the authorized run passed. git diff --check passed.

## Weekly update — 19 October 2026

Last successful literature search: **2026-10-19**. Window: **2026-10-05 through 2026-10-19**, with a one-week overlap and the pending Hosford follow-up. Next run: start **2026-10-12** through its actual run date. Targeted searches covered pulvinar/LP, MD, TRN, SC and cortical/basal-ganglia attention interactions across primary publisher, PubMed and preprint records. This was not an exhaustive systematic review.

- **Banerjee, Kothari & Mysore (2026)**: [PubMed primary abstract and publication record](https://pubmed.ncbi.nlm.nih.gov/42855310/), DOI `10.1523/JNEUROSCI.2296-25.2026`, online October 9. Added the published article, not the earlier preprint. Publisher full text was inaccessible; retained only abstract-supported recording/model claims. Preparation, sample sizes and intervention details await full-methods review.
- **Hosford, Mei et al. (2026)**: [publisher article](https://doi.org/10.1016/j.neuron.2026.04.045) and [PubMed record](https://pubmed.ncbi.nlm.nih.gov/42214337/). Resolved the previous date/methods checkpoint: online May 29, October 7 issue. Indexed primary Results and STAR Methods describe auditory trials, inter-trial perturbations and passive recordings. The authors call mouse lateral posterior thalamus PUL to distinguish it from their low-pass stimulus abbreviation. It is an earlier paper newly added; mouse PPC is not identified with macaque LIP. Direct publisher opening failed, but indexed primary sections were accessible.

Triage and follow-ups:
- No additional new MD/TRN/LP attention study was verified in this targeted pass; this does not establish absence. Erythropoietin/TRN plasticity and anesthesia commentary had different scope and/or earlier online dates.
- Ezeiza-Ortega, Saluja & Triplett's eye-specific SC tracing [preprint record](https://pubmed.ncbi.nlm.nih.gov/42856185/) is dated September 28, not the October 10 secondary listing. It remains a possible anatomy expansion; not added as an attention finding.
- Xie still carries the accepted-manuscript notice on the indexed publisher page. eLife 107731 still lists reviewed-preprint v1; neither status was upgraded. Xu and centromedian-ultrasound full-methods checks remain pending.
- Follow up Banerjee full text before assigning inhibitory cell types, identifying a demonstrated anatomical motif, or adding quantitative effects.

Implementation: two references, two experiment walkthroughs, a TRN mechanism comparison and one routing-history milestone. No new interface feature or map edge. Literature now contains 112 records and 48 experiment walkthroughs. Repository was clean at start; upstream main matched 2bb0b5b. Validation: all three documented Node/Edge checks passed, covering citations, all guides/pathways, keyboard access, archive expansion, browser navigation, local files and 390/768 px overflow. Desktop and phone digest screenshots were visually reviewed. Edge could not launch in the sandbox; the authorized run outside it passed. git diff --check passed.

## Weekly update — 26 October 2026

Last successful literature search: **2026-10-26**. Window: **2026-10-12 through 2026-10-26**, overlapping the previous search. Next run: **2026-10-19** through its actual date. Targeted PubMed, publisher and bioRxiv searches covered pulvinar/LP, MD, TRN, SC and cortical/basal-ganglia interactions. Not a systematic review; indexing and access gaps remain.

Added **Vaughn, Uygun, Basheer, Bender & Haas**, [published primary abstract, figures and metadata](https://pubmed.ncbi.nlm.nih.gov/42873885/), DOI 10.1126/sciadv.aed7447. Online **October 14**, issue October 16. The published record supports the methods, species and findings used. Publisher full text returned 403 and PMC a browser challenge; no unverified full-methods details were inferred. The earlier preprint (PMC12991111) is not the cited version. The library now has 113 references and the guides 49 experiment walkthroughs; theory totals remain unchanged.

Triage and follow-ups:
- No additional narrowly relevant MD/pulvinar/SC attention finding was verified in this pass. MD Fmr1 morphology and the October 15 anesthesia-response letter address different questions; the latter is not a new primary attention study.
- A search lead titled Electrical stimulation of the human pulvinar generates visual percepts (PMID 42833358) could not be corroborated on the primary page; do not add or treat its suggested date as verified.
- The bioRxiv directory lists Cooperative processing of visual threat across collicular pathways, DOI 10.64898/2026.10.12.758428, posted October 22. Follow up the actual preprint before assigning results or attention relevance; a directory entry alone is insufficient.
- No new version status was verified for Xie or eLife 107731; retain current labels. Previous Xu, Caulfield and Banerjee full-methods follow-ups remain open. For Vaughn, inspect final full methods before adding quantitative network-size or cell-type comparisons.

Implementation: one paper, TRN orientation context and one experiment; no feature or topology changes. Updated browser checks to expand the archive before interacting with older research cards. Working tree was clean and upstream matched 2243e20. Validation: all three documented Node/Edge checks passed (17 guides, 49 experiment walkthroughs, 31 pathways and 113 references), including citations, keyboard/archive access, navigation, local-file loading and phone/tablet overflow. Desktop and 390 px digest screenshots visually inspected. An ambiguous nested summary selector in the tests was corrected before the successful run. git diff --check passed.

## Weekly update — 2 November 2026

Last successful literature search: **2026-11-02**. Window: **2026-10-19 through 2026-11-02**, with a one-week overlap. Next run: **2026-10-26** through its actual date. Targeted publisher, PubMed and preprint searches covered pulvinar/LP, MD, TRN, SC and cortical/basal-ganglia interactions. This is not a systematic review or an absence claim.

Added **Hopkins, Cain, White, Abakians & Monti**, [primary publisher article](https://www.nature.com/articles/s42003-026-10637-7), DOI 10.1038/s42003-026-10637-7, published **October 26**. Verified metadata, design, results and limitations against indexed primary Abstract, Results, Discussion and Methods. Direct opening hit a publisher identity-provider redirect; indexed sections were accessible. Avoided treating the abstract’s pulvinar summary as uniformly significant. No clinical efficacy or anatomically isolated suppression claim was added.

Triage and follow-ups:
- The [human pulvinar visual-percepts letter](https://pubmed.ncbi.nlm.nih.gov/42833358/) now has a primary bibliographic record: Kemball-Cook et al., DOI 10.1016/j.brs.2026.103231, October 5. Methods/results remain unverified; do not integrate based on its title.
- Cooperative processing of visual threat across collicular pathways (10.64898/2026.10.12.758428) still needs primary preprint inspection before assigning findings.
- Follow up [collision-detection imaging](https://doi.org/10.1162/IMAG.a.1432), identified through an October institutional report. Verify primary publication metadata, patient numbers and analyses before integration; functional connectivity must not be equated with a demonstrated pathway mechanism.
- Phensy et al., [published record](https://pubmed.ncbi.nlm.nih.gov/42259288/), DOI 10.1016/j.neuron.2026.05.002, is an older-online candidate for PFC–MD gamma context (June 8 online; October 21 issue), not new October publication.
- eLife 107731 indexed version history still lists reviewed-preprint v1. No Xie status upgrade verified. Xu, Caulfield, Banerjee and Vaughn full-methods follow-ups remain open.

Implementation: one reference, one experiment walkthrough and one guide comparison. Expected totals: 114 references and 50 experiments. No feature, map edge or theory milestone added. Working tree was clean at start; origin/main matched a3309df. Validation: all three documented Node/Edge checks passed (17 guides, 50 experiments, 31 pathways, 114 references), covering citation integrity, navigation, archive expansion, keyboard access, local-file loading and 390/768 px overflow. Desktop and 390 px digest screenshots were visually inspected. No layout regression found. git diff --check passed. Upstream remained unchanged before publication.

## Weekly update — 9 November 2026

Last successful literature search: **2026-11-09**. Window: **2026-10-26 through 2026-11-09**, overlapping the previous search by one week. Next run: **2026-11-02** through its actual date. Targeted primary publisher, PubMed/PMC and preprint searches covered pulvinar/LP, MD, TRN, SC and cortical/basal-ganglia interactions. This is not a systematic review.

- **Butler et al.**, [publisher record](https://www.nature.com/articles/s41467-026-78945-4), DOI 10.1038/s41467-026-78945-4, **November 2**. Verified title, authors, species, task and qualitative findings against the indexed primary abstract; publisher labels it a peer-reviewed accepted manuscript. Direct opening encountered an identity-provider redirect. No sample counts, latencies or quantitative claims were taken from secondary summaries. Full methods and final-version status remain follow-ups.
- **Zou, Wang, Qian & Zhang**, [primary full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC13722050/) and [PubMed record](https://pubmed.ncbi.nlm.nih.gov/42965178/), DOI 10.1162/IMAG.a.1432. Both primary records date publication **October 29**, superseding the unverified October 9 date in the earlier institutional report. Verified Methods, Results and Discussion; explicitly retained the patient reanalysis, analysis-dependent connectivity result and resolution/group-comparison boundaries. This resolves the November 2 primary-access follow-up.

Triage and follow-ups:
- No additional directly relevant new MD/TRN attention study was verified in this targeted pass. November 4 diabetes morphometry is a cross-sectional clinical comparator, not evidence for a new visual-attention mechanism. November issue dates alone did not establish new publication of the pupil/zoom-lens and gaze-bias candidates.
- Cooperative processing of visual threat across collicular pathways now has an apparent PubMed lead (42990176), but direct opening failed. Secondary dates differ (October 18/22 versus November 6 indexing); verify the primary version/date and methods before adding. Do not treat indexing as a new publication.
- Xie still carries the accepted-manuscript notice in indexed primary text; eLife 107731 still lists reviewed-preprint v1. No status upgrades made.
- Prior Kemball-Cook visual-percepts letter, Phensy PFC–MD gamma candidate, and Xu/Caulfield/Banerjee/Vaughn full-methods follow-ups remain open.

Implementation: two references, two experiments, a visual-pulvinar comparison and one ACC theory milestone; no new map edge or interface feature. Expected totals: 116 references, 52 experiments, 50 milestones and 68 history sources. Working tree was clean and upstream matched 2d308d2. Validation: all three documented Node/Edge tests passed (17 guides, 52 experiments, 31 pathways and 116 references), including citation integrity, navigation, archive/keyboard access, local-file loading and 390/768 px overflow. Desktop and phone previews were inspected. git diff --check passed.

Preview correction: the history footer had a fixed October 6 review date. It now renders per-history update dates, with the original date retained for unchanged histories; routing/orienting use their documented October updates and monitoring uses November 9.

## Weekly update — 16 November 2026

Last successful literature search: **2026-11-16**. Window: **2026-11-02 through 2026-11-16** with one-week overlap; next run starts **2026-11-09** and ends on its actual date. Targeted publisher/PubMed/PMC and preprint searches covered pulvinar/LP, MD, TRN, SC and cortical/basal-ganglia interactions. Not a systematic review.

- **Cover, Wang, Paletzki, Gerfen & Krauzlis**, [primary full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC13736815/), DOI 10.1002/cne.70216, published **November 5**. Verified metadata, species, tracing methods, Results and Discussion. Kept Cre-off labeling putative and projection anatomy separate from synaptic/behavioral function. Added SC experiment and visual-pulvinar anatomy context; no new attention arrow.
- **Rafeh et al.**, [primary publisher record](https://www.nature.com/articles/s41467-026-79329-4), DOI 10.1038/s41467-026-79329-4, **November 11**, peer-reviewed accepted manuscript. Verified authors, date, modality and qualitative results in indexed primary abstract and article-in-press PDF text. Direct page/PDF opening hit publisher identity-provider redirects; full methods, sample counts and quantitative effects remain unverified and were not inferred. Added V4 experiment and V1 measurement boundary.

Triage and follow-ups:
- **Nuttin et al.**, Cooperative processing of visual threat across collicular pathways, now has a [primary bibliographic record and abstract](https://pubmed.ncbi.nlm.nih.gov/42990176/) giving **October 28**, DOI 10.64898/2026.10.12.758428, explicitly a preprint. PMC13733716 returned a browser challenge. Resolve version history and inspect methods before integrating; secondary October 18/22 and November 6 dates are not used as publication facts.
- Follow up the November 9 human intracortical biased-competition study, DOI 10.1038/s41598-026-78323-6, for patient sample, recording scope and final-version status before extending human single-unit claims.
- Hidden Vision and Beyond (J Neurosci, November 11) and the TRN psychosis framework are synthesis/review candidates, not new primary visual-attention experiments. Registered trials and future conference abstracts were not treated as completed findings. No additional directly relevant MD/TRN primary attention result was verified in this targeted pass.
- Butler and Xie retain accepted-manuscript labels in indexed primary pages; no eLife 107731 status upgrade was verified. Earlier Kemball-Cook, Phensy, Xu, Caulfield, Banerjee and Vaughn follow-ups remain open.

Implementation: two references, two experiment walkthroughs and two guide comparisons; 118 references and 54 experiments. Theory totals remain 50 milestones / 68 sources. No new feature or topology change. The working tree was clean; fast-forwarded upstream 2cfd3f3 (README simplified to the site link) and preserved it. Validation continues with the existing documented Node/Edge test suite and content-version script, also described in THEORY.md and earlier research notes. Moved the earlier-paper-label browser assertion after archive expansion, since those entries are now archived. Validation: all three Node/Edge tests passed (17 guides, 54 experiments, 31 pathways and 118 references), covering citations, navigation, archive/keyboard access, local-file loading and 390/768 px overflow. Desktop and 390 px digest screenshots were visually inspected. git diff --check passed.


## Weekly update — 23 November 2026

Last successful literature search: **2026-11-23**. Window: **2026-11-09 through 2026-11-23**, with one-week overlap; next run starts **2026-11-16**. Targeted primary-literature searches covered pulvinar/LP, MD, TRN, SC and cortical/basal-ganglia interactions. Not a systematic review.

- **Vanhoyland, Garcia Ramirez, Janssen & Theys**, [publisher](https://www.nature.com/articles/s41598-026-78323-6), November 9, DOI 10.1038/s41598-026-78323-6. Verified metadata/abstract and indexed primary manuscript clinical and receptive-field methods: two epilepsy patients, multi-unit recordings. Resolves last week's sample/scope follow-up; retain accepted-manuscript status.
- **Mackenzie et al.**, [publisher](https://www.nature.com/articles/s41467-026-79431-7), November 17, DOI 10.1038/s41467-026-79431-7. Verified authors, clinical sample and results against primary abstract and indexed manuscript Figure 5/Discussion. VIM surgery and MD swelling localization are distinct. No precise nuclear selectivity or visual-attention outcome inferred. Both direct publisher requests encountered identity redirects; indexed primary text supported the included claims. Recheck final versions and full methods on later access.

Triage/follow-ups:
- November 23 TRN electrical-synapse interview is secondary coverage of the already included Vaughn work, not a new experiment. Conference abstracts and the psychosis framework review were not treated as new primary attention evidence.
- Calzoni et al. visual-field SC routing has a published-version lead, DOI 10.1016/j.isci.2026.118240; reconcile with [earlier manuscript](https://pmc.ncbi.nlm.nih.gov/articles/PMC13232276/) and verify online date before integration.
- Follow up [SNr competing-action reviewed preprint](https://elifesciences.org/reviewed-preprints/112772), dated November 5, for methods and the limits of transferring orofacial action results to visual orienting.
- Nuttin version/methods, Kemball-Cook, Phensy, Xu, Caulfield, Banerjee and Vaughn follow-ups remain open. No status upgrades verified for existing accepted manuscripts or eLife 107731; retain current labels.

Implementation: two references, two experiment walkthroughs and two theory milestones; expected 120 references, 56 experiments, 52 milestones / 70 history sources. No new feature or map edge. Working tree clean and origin/main matched 7d274a1 at start. Validation: all three Node/Edge tests passed (17 guides, 56 experiments, 31 pathways, 120 references), covering citations, navigation, archive, keyboard access, local-file loading and 390/768 px overflow. Desktop and 390 px digest previews were visually inspected. git diff --check passed.


## Weekly update — 30 November 2026

Last successful literature search: **2026-11-30**. Window: **2026-11-16 through 2026-11-30**, with one-week overlap and older unresolved leads. Next search starts **2026-11-23**. Targeted searches covered pulvinar/LP, MD, TRN, SC, cortical attention and basal-ganglia interactions; not a systematic review.

- **Calzoni et al.**, [published full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC13785528/), DOI 10.1016/j.isci.2026.118240. Verified authors, tracing methods, findings and limitations. Online **November 13**, December 22 issue; this resolves the prior published-version follow-up. Added once, with the actual publication date.
- **Miao et al.**, [primary record](https://pmc.ncbi.nlm.nih.gov/articles/PMC13779281/), DOI 10.64898/2026.11.10.763754, preprint v1 **November 12**. Record and abstract verified; November 20 secondary indexing is not publication. PMC lacks full text under the selected license. Follow up the original methods, recording state and connection inference before integrating; do not treat sensory physiology as a direct attention test.
- November 23 electrical-synapse interview repeats existing Vaughn coverage. November 24 retrosplenial single-neuron projections are an anatomy follow-up, not currently evidence for a new attention operation. Seizure-network and demyelination studies were outside this focused expansion. A November 23 MD movement-planning news item points to a September preprint; no new-publication claim made.
- Rafeh and Vanhoyland indexed primary manuscripts still carry article-in-press notices; no publication-status upgrade made. Existing Nuttin, Kemball-Cook, Phensy, Xu, Caulfield, Banerjee, Vaughn and SNr reviewed-preprint follow-ups remain open.

### Feature cadence and next work

Feature released **2026-11-30**: **Compare experiments**. Next feature due **2026-12-14**; at most one intervening weekly run without a new feature. The December 7 run should begin a focused next feature: curated comparison starting points organized by scientific question, connecting pairs to theory histories with explicit explanations of what does and does not transfer between experiments. This is a candidate, not a requirement to choose it over a better reader need.

Comparison is linked from reference navigation and every region experiment, with two selectors grouped by region, swapping, direct sources, return links and a shareable route. It reuses regionGuides experiment summaries and paper metadata. New experiments therefore appear automatically; do not maintain a second copy of scientific claims. The comparison is a reading aid, not a ranking or pooled analysis. Route format: #compare/region/paper/region/paper; stable paper IDs survive reordered experiment lists. Small screens stack the two summaries.

Validation: all three Node/Edge checks passed (17 guides, 57 experiments, 31 pathways, 121 references). Extended browser coverage verifies all experiment options, source-summary consistency, selection, swapping by keyboard, sharing/reload, browser Back, same-study guidance, guide entry and return, invalid-route fallback, local-file operation, and 390/768/1440 px overflow. Desktop and phone comparison previews inspected. Existing citation, archive and navigation checks passed. No new map edge or theory milestone; history totals remain 52 / 70. Working tree was clean and origin/main matched ec71af6 at start.
