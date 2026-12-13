# Learnings

Newest first. Fold a rule into the step or brief where it applies once it has held; keep here why it exists.

## Issue 417 (2026-12-13)

- **One reel per topic, always.** The owner asked for the issue reel and got five directions, because the skill still said five per topic and ran the base vs motion-max experiment; he had already asked for one video per story on 411. The skill now builds one reel per topic, six in all, and several directions only when he asks for options. The experiment is closed: every reel follows the high-motion guidance (a camera that keeps moving, solid moving pieces, 3D), with the `motion-max` tag on every direction.
- **`briefs.py` drops everything in a topic except the direction line.** The palette, the "one fact per story" rule and the note that EDF has no logo asset were written under the topic heading in `directions.md` and none of it reached the briefs; it was appended to each rendered brief by hand before the launch.
- **`fetch-images.mjs` has no `--help`.** Any unknown flag runs the full fetch and regenerates `posts.md`, which wiped the hand-fetched Medium picture entries and the cropped shorts.
- **A company site is a poor logo source.** `logos.py --site` on edf.fr returned ten interface icons and no logo; EDF was set in type.

## Issue 416 (2026-12-06)

- **Story reels explain the article on their own.** The owner wants each story reel to stand on its own feet: someone who only watches it understands what was released or found and why it matters, starting with the opening title. Motion stays, but the script carries a complete explanation rather than a string of phrases.
- **The five-room 3D fly-through won the issue reel first time** ("really good", no revision round): one three.js corridor with a room per story, each lit in its brand colour, each logo extruded from its SVG path and clipped into solid pieces that act out the story, whip pans and fog push-throughs between rooms, a crane over the set to the end card. 18 states, 4 transition kinds, 27 s at 124 bpm, 17 minutes of worker time. Use it as the default skeleton for the issue reel.
- **Issue reel opening: back to the 413 shape.** The owner did not like the 414 and 415 openings (a story finding in the title card) and preferred the 413 one: the issue brand plus a hook, fully formed at t=0. Keep adding impressive 3D components and camera moves.
- **Paper stories: the paper itself, highlighted.** For a story whose source is a paper, the owner wants the paper shown as it is, with subtle highlighter-style animations marking the key lines, in the style of this LinkedIn post: https://www.linkedin.com/posts/ashishpatel2604_new-meta-paper-finds-that-for-llm-program-share-7535326163213185024-9RhS/ (not used in 416: no paper story).

## Issue 411 (2026-11-01)

- **Story reels are about the source, not the Institute.** The worker brief told every story reel to end on the "ethical.institute" wordmark, so all four 411 story reels closed on the Institute logo and URL although each one promotes a third-party article. Story end cards now carry the source's own mark and name; only the issue reel (topic 0) carries the Institute logo, the subscriber line and the URL.

## Issue 410 (2026-10-25)

- **Motion-first beats the calm explainer.** The first 30 reels all followed the same structure because SOCIAL.md hardcodes it: 5-7 scenes of 4 s, held headlines, a caption per scene, and "no decorative motion". The owner compared them against motion-design reels on TikTok that change every 1-2 s and asked why ours were so much calmer. A second batch of 12 ran with those rules switched off (1-2 s beats, one claim, decorative layers allowed, camera moves, a style menu of kinetic type, HUD, 3D fly-through, generative and device-in-scene), as six new directions plus six motion-first revisions of the picks. He picked motion-first reels in four of five topics (1g, 2f, 3g, 5f; 4d stayed). The worker brief's Motion-first section is now the default.
- **jsDelivr caps files at 20 MB.** The 410 reels exported at 25-30 MB, and Buffer rejected all three channels with "Video could not be read from its URL". jsDelivr was answering 403 "File size exceeded the configured limit of 20 MB" and cached that answer, so the URL had to be purged after re-encoding the post copies to 16-19 MB.
- **Optional menus at the bottom of a brief get ignored.** The motion references were first appended as an optional "pick 2-3" list under the hard rules, and only 2 of the 6 picks used them visibly. Rules that change the result belong in the body of the brief, stated as overrides.

- **Never play the generated score.** The gallery defaulted to each worker's composed score and the m1/m2 stock variants were only built for picks, so the owner reviewed every reel with generated music and the first issue-reel export defaulted to `score`. The owner's rule is absolute: stock tracks only. The gallery now has no score option, export refuses it, and `stock_music.sh` builds both variants for all 30 reels as they land.
- **A stale gallery server serves the wrong issue.** Last week's gallery server was still bound to 8767, the new one died with "Address already in use", and the browser showed 409's reels. Check the port before starting.
- **The issue reel is the one that earns reach.** From Buffer's metrics: the 409 issue reel got ~56k LinkedIn impressions, about 25x the earlier issue posts, while the story reels sat around the image-post median. Only the photo-finish race held viewers (92% of impressions became views against 27-38% for the rest). Briefs now carry both points; the issue reel keeps the 409 skeleton.
- **Pull the issue reel forward.** The owner wanted to post the issue reel as soon as it existed: export it on its own (`export.py <N> --slug <slug>`) once picked, without waiting for the story reels.
- **Workers read their brief at launch,** so a brief edited while the launcher is running reaches every worker not yet started. That is how the motion-reference techniques reached 20 of 30 reels mid-run.

## Issue 409 (2026-10-18), first run

- **Two formats.** The newsletter's own reel posts as LinkedIn's landscape feed video: 1920x1080. The five story reels stay 1080x1350 (the owner confirmed both after comparing against a real LinkedIn post).
- **The issue reel was missed at first.** The newsletter needs its own reel promoting the issue; it is topic `0-issue` and sits at the top of the gallery.
- **Stock tracks end with the film.** A track 2 s longer than the film made the player hold the last frame while the music faded, which read as a frozen ending. swap_music cuts to the film's exact length with a 2.5 s fade-out, and every end card settles inside that window.
- **Logos come from their SVG path, always.** A hand-drawn Meta infinity looked broken; rendering it from the SVG fixed it.

- **Review the HTML, export once.** The owner reviews the live page; mp4 exports happened every round in the first pass and only cost time. Workers and rounds run `build` only; `export.py` runs at the very end.
- **Frame 0 is the thumbnail.** The first picks opened on generic frames. Every opening must show the brand (real logo) and the topic, fully formed at t=0.
- **Logos as SVG vectors, transformed through their anatomy.** Fading a logo in reads cheap. Particle dissolve-and-reform was used by most workers in the first morph round and rejected as "cheap" and "lazy". What won (Mistral): the mark's own pieces move as solid parts into new roles and back. The Netflix N worked once it was built from its three real ribbons.
- **Resume the same worker for every change.** Each round is a short delta to the session that built the reel; it keeps the context and the style.
- **Stagger worker launches.** Starting 10 headless sessions in the same second triggered a burst of login prompts on the owner's machine. Launch 15 s apart, max 10 running. Explain any launch to the owner before triggering it.
- **Open every review URL in the owner's browser** (`open <url>`), never only print it.
- **Music: stock beats composed for most picks.** The owner downloaded Pixabay tracks and chose stock for four of five reels. Start the track on its first full-energy beat, fade out over the last 3 s, keep the sfx. The music library is the gitignored `.music/` in the main checkout.
- **ffmpeg reads stdin.** In a `while read` loop it swallowed the rest of the job list and the loop stalled silently; every subprocess runs with stdin from /dev/null.
- **The gh account matters.** The active `gh` login can be the work account, which cannot create PRs on EthicalML; use the personal token for this repo.
- **Medium blocks fetches, its RSS feed does not.** The feed carries the full text and the figure URLs (miro.medium.com), fetched at full width.
- Cost per worker was about 17 minutes for the first build and 4-15 minutes per round. Don't quote costs to the owner unless asked.

## Issue 415 (2026-11-29)

- **Issue reel only, straight to render.** The owner asked for just the issue reel and no gallery: one direction (0d, motion-max kinetic type, the 412 winner) with the approved-style caption script appended to the brief by hand, because `briefs.py` does not carry the script lines from `directions.md` into the brief. The worker took 14 minutes; export 18 s.
- **`selections.json` keys are topic numbers** (`{"0": "415-0d", "audio": {"0": "m1"}}`), not topic directory names: `export.py` sorts them with `int()`.
- **`export.py` skips the post copy when `tmp/issue-<N>/posts/0-issue/` does not exist** (it only exists after `fetch-images --apply`), so create it and encode the Buffer copy by hand.
- **The motion-reel venv lost its Playwright Chromium**, which `logos.py` contact sheets and the workers need: `<venv>/bin/python -m playwright install chromium`.
