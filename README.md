# Font Steganography

A Bobby Allen typographic data-art project. Meaning comes from the exact encoded message, not randomized visual imitation.

## Baseline (December 26, 2026)
- Original supplied file: `Font Steganography Bug Fix(1).html` (10,700 bytes), headed **Font Steganography Encoder v4**. Preserve its original bytes before changes.
- The existing UI describes seven binary channels: font, font size, color, bold, underline, italic and letter case. Only A–Z carrier letters consume one 7-bit ASCII secret character; spacing, punctuation and digits pass through. The secret repeats when carrier capacity exceeds its length. The visible controls include encoder output, copy HTML and print/save PDF.
- This is the baseline behavior described by the existing program, not yet independently tested.

## Next milestones
1. [Complete] Import and hash the original HTML without changes.
2. Specify bit order, supported characters, capacity, repeat/length rules and decoder key.
3. Test all supported ASCII values, whitespace and punctuation, then implement or verify the inverse decoder.
4. Verify exact round trips from generated HTML, followed by PDF export and physical print/scan or photograph as a separate research challenge. Report errors; do not invent recovered data.
5. Preserve bugs, fixes and examples in Git history; keep unverified results clearly labeled.

Related work: [Bits on Bits](https://github.com/bobbyevanslee-alt/Bits-on-Bits).


## Current status
The archived v4 encoder uses seven binary font/style channels. Exact round-trip decoding is the next milestone; the original encoder has not yet been independently round-trip tested.

## Contributing
Created by Bobby Allen of Bob’s Weekend Wonders, with ChatGPT assistance. Contributions from developers, researchers and makers are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md). Please use a feature branch or fork and submit a pull request for review; do not overwrite the historical original.

## License and attribution
The software source code in this repository (Font Steganography Bug Fix(1).html) is licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). The license does not cover Bobby Allen’s separately owned books, artwork, patterns, logos, trademarks, brand identity or other non-code works. Third-party assets and fonts retain their own applicable licenses. This is an independent project, not affiliated with or endorsed by the Apache Software Foundation.
