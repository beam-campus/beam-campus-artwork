# Font licences

The style guide has pointed at this file since it was written; it did not exist.

Every face shipped by this repository is listed here with its licence and where
it came from. A face with no row is not cleared for use.

| Face | Licence | Upstream | File |
|------|---------|----------|------|
| Fira Mono (Regular, Medium) | SIL Open Font License 1.1 | `github.com/mozilla/Fira` | `FiraMono-OFL.txt` |

## Hanken Grotesk is missing from this table on purpose

It is shipped by `beam-campus-net` in `apps/beam_campus_web/priv/static/fonts/`
and was never recorded here, so this repository cannot say what licence it is
under or where it came from. It is almost certainly the OFL release, and
"almost certainly" is not a licence record.

**Owed:** confirm the source and version, copy the licence file in beside the
font in the consuming repo, and add its row above.

## What the OFL requires of us

Both obligations bite on a website, and neither is satisfied by a `.woff2` alone
sitting in a static directory:

1. **The copyright notice and licence travel with the font.** Serving a webfont
   is redistribution, so the licence file ships with it.
2. **The Reserved Font Name is not reused.** A modified or subset build must not
   be called Fira Mono. Subsetting for the web is permitted; naming the result
   after the original is not.
