# Font licences

The style guide has pointed at this file since it was written; it did not exist.

Every face shipped by this repository is listed here with its licence and where
it came from. A face with no row is not cleared for use.

| Face | Version | Licence | Upstream | File |
|------|---------|---------|----------|------|
| Hanken Grotesk (variable, 100–900) | 3.013 | SIL Open Font License 1.1 | `github.com/marcologous/hanken-grotesk` | `HankenGrotesk-OFL.txt` |
| Fira Mono (Regular, Medium) | — | SIL Open Font License 1.1 | `github.com/mozilla/Fira` | `FiraMono-OFL.txt` |

## How Hanken Grotesk was identified, since nobody had written it down

It arrived in `beam-campus-net`'s **first commit** as part of the initial
scaffold, with no note saying what it was or why. This repository could
therefore not say what licence the site was serving under, and "almost
certainly the OFL release" is not a licence record.

The font answered for itself. Its own `name` table carries the designer
(Alfredo Marco Pradil, Hanken Design Co.), the version, the licence and the
upstream URL, and the copyright line in the upstream `OFL.txt` matches the one
compiled into the binary exactly — so the licence file above is the right one
for the exact file being served, rather than a plausible one found by search.

⚠ **The site had been redistributing it for months with no licence file.**
Serving a webfont is redistribution and the OFL requires the notice travel with
it. Fixed in both repositories.

## What the OFL requires of us

Both obligations bite on a website, and neither is satisfied by a `.woff2` alone
sitting in a static directory:

1. **The copyright notice and licence travel with the font.** Serving a webfont
   is redistribution, so the licence file ships with it.
2. **The Reserved Font Name is not reused.** A modified or subset build must not
   be called Fira Mono. Subsetting for the web is permitted; naming the result
   after the original is not.
