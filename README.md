# MySpace Memory

**Live site: https://adamjwehunt.github.io/myspace-memory/**

A prompting experiment and a small dementia awareness piece. It opens on Tom's MySpace profile exactly as many of us remember it from 2006. As you scroll, in either direction, the page slowly forgets itself: words smear away, friends blur into strangers, the menu loses its links, and the "Last Login" date slides back toward childhood. Scrolling back never restores what was lost, but a few familiar words, small reminder notes and a smiling face remain. When everything is gone, a short note explains what you just saw and where to find help.

This is mostly a prompting experiment. I asked **Claude Code (Claude Opus 5.5)** to build a website that looks like a classic MySpace page but gradually changes to simulate the viewer developing dementia, from the first small lapses to the late stage, and I wanted to see what it would come up with. I plan to revisit this as models improve, as a kind of informal test of how they handle the same idea.

A family member of mine had dementia, so it's a subject I care about, and I'd like the piece to raise a little awareness along the way.

## Dementia resources

- [Alzheimer's Association 24/7 Helpline](https://www.alz.org/help-support/resources/helpline): **1-800-272-3900**, free, confidential and multilingual
- [National Institute on Aging: Alzheimer's and Dementia](https://www.nia.nih.gov/health/alzheimers-and-dementia) and its [ADEAR Center](https://www.nia.nih.gov/about/alzheimers-and-dementia/about-adear-center): research-based information and free materials
- [CDC Healthy Aging Data Portal](https://www.cdc.gov/healthy-aging-data/data-portal/index.html): national and state statistics
- [Dementia Society of America](https://www.dementiasociety.org/): dementia as an umbrella term for many conditions, not only Alzheimer's
- [Dementia Friendly America](https://dfamerica.org/): community inclusion and reducing stigma
- [Lewy Body Dementia Association](https://lbda.org/)
- [The Association for Frontotemporal Degeneration](https://www.theaftd.org/) and [ALLFTD patient advocacy groups](https://www.allftd.org/patient-advocacy-groups)

## Running it

It is a single static page with no build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 4317
```

## Credits

- Forked from [wittenbrock/toms-myspace-page](https://github.com/wittenbrock/toms-myspace-page), a recreation of Tom's 2006 profile. The page layout, styles and photos come from that project.
- Includes [normalize.css](https://necolas.github.io/normalize.css/) (MIT).
- Fonts: Caveat and IM Fell English from Google Fonts.

## Disclaimer

This is an art and awareness project. It is not medical advice and is not a substitute for professional diagnosis or care. It is not affiliated with or endorsed by MySpace. MySpace and the people pictured belong to their respective owners.
