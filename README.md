# EEG Construct–Measure Knowledge Base

A website that shows which EEG signals published papers link to which cognitive topics (memory, attention, hearing, language and more), how strong each link is, and the page to cite.

**Live site:** https://parsabemani.github.io/eeg-knowledge-base/

## What is in it

The content is being built up paper by paper. These counts are updated from the database once a day.

<!-- counts:start (filled in automatically by .github/scripts/refresh-data.js) -->
| Part | Count |
| --- | --- |
| Source papers | 24 |
| EEG signals | 20 (18 ERPs, 2 brain rhythms) |
| Topics | 12, in 8 areas |
| Links between a topic and a signal | 54 |
| Design and reporting guidance items | 13 |
<!-- counts:end -->

Every link names the paper and page it comes from. Claims are paraphrased, never quoted. Each link carries a strength label (causal test, stated by the paper, used to infer, hypothesis, debated) and, where it applies, an evidence label for findings that are not human scalp EEG.

Electrode sites worked out from a region name in a paper are marked "inferred". Details a paper does not give are left blank rather than guessed.

## Pages

- **Home**: search by topic or signal, or start from a topic area. A 2-minute tutorial shows new visitors around.
- **Topics** and **EEG signals**: browse the links in either direction. A topic can have subsections (for example covert visual attention within selective attention); pick one to see only its signals. Each topic has a heat map of where its studies put the electrodes: the colour at each spot shows the share of the topic's links that put an electrode there, so a spot named by twice as many links is twice as strong. Each link's own placement is shown beside it. Each signal has a measurement guide with its electrodes on a head map. The heat map and the head map can be downloaded as images for slides and posters.
- **Links to share**: every guide, topic and paper has its own address (`#guide/…`, `#topic/…`, `#paper/…`), with a Copy link button.
- **Feedback**: signed-in visitors can say whether a guide was useful and what is missing or wrong. Admins see it on the Admin page; the public sees only how many people found a guide useful.
- **EEG basics**: a short primer for students new to EEG.
- **Plan a study** (under More): pick a topic, participants and task type to get ranked signals, a design checklist, and a draft of the EEG methods in which each statement cites its paper and everything else is left in [brackets] to fill in.
- **Source papers**, **Topic–signal map**, **Contribute**, **Data & export**, and **Admin** for admins (under More).

## Sources

<!-- sources:start (filled in automatically by .github/scripts/refresh-data.js) -->
- Aguiar, P. V., Williams, M. R., & Paul, B. T. (2025). Visual cortical responses in age-related hearing loss show evidence for compensatory neuroplasticity. GeroScience, 48(5), 6739–6756. https://doi.org/10.1007/s11357-025-02013-w
- Bakhos, D., Galvin, J., Roux, S., Lescanne, E., & Bruneau, N. (2018). Cortical Processing of Vocal and Nonvocal Sounds in Cochlear-Implanted Children: An Electrophysiological Study. Ear & Hearing, 39(1), 150–160. https://doi.org/10.1097/AUD.0000000000000475
- Baumer, F. M., Pfeifer, K., Fogarty, A., Pena-Solorzano, D., Rolle, C. E., Wallace, J. L., Rotenberg, A., & Fisher, R. S. (2020). Cortical Excitability, Synaptic Plasticity, and Cognition in Benign Epilepsy With Centrotemporal Spikes: A Pilot TMS-EMG-EEG Study. Journal of Clinical Neurophysiology, 37(2), 170–180. https://doi.org/10.1097/WNP.0000000000000662
- Campbell, J., & Sharma, A. (2016). Visual Cross-Modal Re-Organization in Children with Cochlear Implants. PLOS ONE, 11(1), e0147793. https://doi.org/10.1371/journal.pone.0147793
- Cheng, X., Zhong, J., Zhang, J., Cui, C., Jiang, L., Liu, Y.-W., Chen, Y., Cao, Q., Wang, D., Cheng, G., Zong, Y., Shen, M., Xu, C., Lv, J., Wang, H., Zhang, L., Zhu, B., Tang, H., Wang, J., … Shu, Y. (2025). Gene Therapy vs Cochlear Implantation in Restoring Hearing Function and Speech Perception for Individuals With Congenital Deafness. JAMA Neurology, 82(9), 941. https://doi.org/10.1001/jamaneurol.2025.2053
- Chow, R., Baker, S., Mo, S., Bugos, J. A., Alain, C., & Rosenbaum, R. S. (2025). Mismatch negativity predicts age-related declines in memory precision. Neurobiology of Aging, 147, 32–48. https://doi.org/10.1016/j.neurobiolaging.2024.11.012
- Deroche, M. L. D., Wolfe, J., Neumann, S., Manning, J., Hanna, L., Towler, W., Wilson, C., Bien, A. G., Miller, S., Schafer, E., Gemignani, J., Alemi, R., Muthuraman, M., Koirala, N., & Gracco, V. L. (2024). Cross-modal plasticity in children with cochlear implant: converging evidence from EEG and functional near-infrared spectroscopy. Brain Communications, 6(3), fcae175. https://doi.org/10.1093/braincomms/fcae175
- Di Russo, F., Martínez, A., Sereno, M. I., Pitzalis, S., & Hillyard, S. A. (2001). Cortical sources of the early components of the visual evoked potential. Human Brain Mapping, 15(2), 95–111. https://doi.org/10.1002/hbm.10010
- Folstein, J. R., & Van Petten, C. (2007). Influence of cognitive control and mismatch on the N2 component of the ERP: A review. Psychophysiology, 45(1), 152–170. https://doi.org/10.1111/j.1469-8986.2007.00602.x
- Freigang, C., Rübsamen, R., & Richter, N. (2014). Pre-attentive cortical processing of behaviorally perceptible spatial changes in older adults—a mismatch negativity study. Frontiers in Neuroscience, 8, 146. https://doi.org/10.3389/fnins.2014.00146
- Garrido, M. I., Kilner, J. M., Stephan, K. E., & Friston, K. J. (2009). The mismatch negativity: A review of underlying mechanisms. Clinical Neurophysiology, 120(3), 453–463. https://doi.org/10.1016/j.clinph.2008.11.029
- Hillyard, S. A., Vogel, E. K., & Luck, S. J. (1998). Sensory gain control (amplification) as a mechanism of selective attention: electrophysiological and neuroimaging evidence. Philosophical Transactions of the Royal Society of London. Series B: Biological Sciences, 353(1373), 1257–1270. https://doi.org/10.1098/rstb.1998.0281
- Kappenman, E. S., Farrens, J. L., Zhang, W., Stewart, A. X., & Luck, S. J. (2021). ERP CORE: An open resource for human event-related potential research. NeuroImage, 225, 117465. https://doi.org/10.1016/j.neuroimage.2020.117465 Tasks, scripts and data: https://doi.org/10.18115/D5JW4R. Places in the paper are given as sections and tables, which are the same in the published article and the free author manuscript. The recommended settings were validated in neurotypical young adults and may need adjusting for other groups (Sec. 4).
- Kiss, M., Van Velzen, J., & Eimer, M. (2007). The N2pc component and its links to attention shifts and spatially selective visual processing. Psychophysiology, 45(2), 240–249. https://doi.org/10.1111/j.1469-8986.2007.00611.x
- Klimesch, W. (2012). Alpha-band oscillations, attention, and controlled access to stored information. Trends in Cognitive Sciences, 16(12), 606–617. https://doi.org/10.1016/j.tics.2012.10.007
- Kutas, M., & Federmeier, K. D. (2011). Thirty Years and Counting: Finding Meaning in the N400 Component of the Event-Related Brain Potential (ERP). Annual Review of Psychology, 62(1), 621–647. https://doi.org/10.1146/annurev.psych.093008.131123
- Luria, R., Balaban, H., Awh, E., & Vogel, E. K. (2016). The contralateral delay activity as a neural measure of visual working memory. Neuroscience & Biobehavioral Reviews, 62, 100–108. https://doi.org/10.1016/j.neubiorev.2016.01.003
- Matusz, P. J., Key, A. P., Gogliotti, S., Pearson, J., Auld, M. L., Murray, M. M., & Maitre, N. L. (2018). Somatosensory Plasticity in Pediatric Cerebral Palsy following Constraint-Induced Movement Therapy. Neural Plasticity, 2018, 1891978. https://doi.org/10.1155/2018/1891978
- Olvet, D. M., & Hajcak, G. (2008). The error-related negativity (ERN) and psychopathology: Toward an endophenotype. Clinical Psychology Review, 28(8), 1343–1354. https://doi.org/10.1016/j.cpr.2008.07.003
- Polich, J. (2007). Updating P300: An integrative theory of P3a and P3b. Clinical Neurophysiology, 118(10), 2128–2148. https://doi.org/10.1016/j.clinph.2007.04.019
- Polonenko, M. J., Papsin, B. C., & Gordon, K. A. (2019). Cortical plasticity with bimodal hearing in children with asymmetric hearing loss. Hearing Research, 372, 88–98. https://doi.org/10.1016/j.heares.2018.02.003
- Sharma, A., Nash, A. A., & Dorman, M. (2009). Cortical development, plasticity and re-organization in children with cochlear implants. Journal of Communication Disorders, 42(4), 272–279. https://doi.org/10.1016/j.jcomdis.2009.03.003
- Spironelli, C., & Borella, E. (2021). Working Memory Training and Cortical Arousal in Healthy Older Adults: A Resting-State EEG Pilot Study. Frontiers in Aging Neuroscience, 13, 718965. https://doi.org/10.3389/fnagi.2021.718965
- Woodman, G. F. (2010). A brief introduction to the use of event-related potentials in studies of perception and attention. Attention, Perception, & Psychophysics, 72(8), 2031–2046. https://doi.org/10.3758/APP.72.8.2031
<!-- sources:end -->

The papers themselves are not included in this repository.

## Suggesting a link

Use the **Contribute** page on the site.

- **Current setup: sign-in and admin review** (see [SETUP.md](SETUP.md)). Anyone can create an account by signing in with an emailed code; admins can also send invitations. Contributors send a suggestion with its source and a claim type (page numbers are optional); pasting a DOI fills in the citation. When a paper links several EEG signals to the same topic, they are added side by side in one suggestion: admins get one email for all of them (and can accept them all at once), and the contributor gets one email once they have all been reviewed. Electrodes are marked on a head map, either at the fixed 10–20 positions or by free placement: dragged anywhere on the head (for 32- or 64-channel caps, or a spot such as between O1 and PO7), with the coordinates shown while dragging, or added by name or by coordinates. The electrodes each paper used are saved with its link. If they are far from where other studies of the topic put theirs, the form asks the contributor to double-check before sending; sent anyway, they are flagged for the admins and count in the topic's heat map like any others. Admins get an email with Accept and Reject buttons, and accepted links appear on the site immediately; each admin chooses which emails they get under Email preferences on the Admin page, and contributors who are not admins only get an email when their suggestion is accepted or rejected. Only peer-reviewed papers can be added. New links from admins and the owner are reviewed too, by a second admin, since nobody can accept their own link; edits from admins and the owner go on the site straight away. Admins can edit any part of a link (including moving it to another topic, signal or paper) or delete it, from the Admin page or straight from a topic page, with undo; they can also invite people, add other admins and step down from the Admin page. The records live in a Supabase database; `data/kb.json` is the backup the site falls back to if the database cannot be reached, and a daily job keeps it up to date.
- **Earlier setup, now switched off:** suggestions went in as GitHub issues and a GitHub Action ([`.github/workflows/add-contribution.yml`](.github/workflows/add-contribution.yml)) added them to `data/kb.json` without review. It is disabled in **Actions → Add contributions**. It only matters again if sign-in is switched off (by emptying the two Supabase values in `config.js`); in that case, re-enable it there.

### The GitHub automation (only when sign-in is off)

- [`.github/contributions.json`](.github/contributions.json) controls who is accepted without review: `"acceptFrom": "anyone"`, or a list of GitHub usernames such as `["ParsaBemani", "labmember"]`. Suggestions from anyone else are labelled `needs-review` and left open. `"maxPerDay"` limits how many links one person can add in 24 hours (default 10).
- Each addition is its own commit, named "Add contributed link from #N". To remove one, open that commit on GitHub and click **Revert**, or delete its line from `data/kb.json`.
- To re-check an existing issue by hand, open **Actions → Add contributions → Run workflow** and enter the issue number. Leave "Only check it" ticked to see what would be added without changing anything.

## Repository layout

| Path | What it is |
| --- | --- |
| `index.html` | The whole site: one page with its styles and script inline |
| `config.js` | Site settings, including the Supabase URL and public key once sign-in is set up |
| `data/kb.json` | Starter records: `meta`, `sources`, `guidance`, `measures`, `constructs`, `entries` |
| `supabase/setup.sql` | Database, sign-in roles and email approvals; run once in Supabase |
| `SETUP.md` | Step-by-step setup for sign-in, admins and email approvals |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `.github/` | Automation: the daily data refresh, which also updates the counts and sources in this README, and the switched-off GitHub-issue contribution workflow |

Without sign-in, update the site by editing `data/kb.json`. Each entry links one `measureId` to one `constructId` and cites a `sourceId` with `pages`. With sign-in, the database holds the records and `data/kb.json` is a daily copy the site falls back to if the database is unreachable.
