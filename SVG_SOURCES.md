# SVG generation sources and review status

These are algorithmically generated handwriting simulations, not original handwriting and not a trained personalized handwriting model. The existing user SVG files were preserved. New centerlines use reference stroke geometry with altered slant, scale and pen widths approximating the provided samples.

- Chinese median data: Make Me a Hanzi, https://github.com/skishore/makemeahanzi . graphics.txt derives from Arphic PL KaitiM GB / PL UKai, Arphic Public License. Modified geometry. License in svg_licenses/Arphic-APL.txt.
- Kana stroke paths: KanjiVG, copyright Ulrich Apel and contributors, https://github.com/KanjiVG/kanjivg . CC BY-SA 3.0, https://creativecommons.org/licenses/by-sa/3.0/ . Modified geometry. Adapted KanjiVG SVGs remain CC BY-SA 3.0; license in svg_licenses/KanjiVG-CC-BY-SA.txt.
- Bopomofo: 2017 © Ministry of Education, 國語注音符號手冊-開放部件, CC BY 4.0 https://creativecommons.org/licenses/by/4.0/ . Altered centerline geometry, slant and widths. Source https://language.moe.gov.tw/001/Upload/files/SITE_CONTENT/M0001/deploy/index.html . Selected marks have authored centerlines.
- Six rare traditional characters composed from traditional reference components; review their component placement.

Validation: complete expected filename coverage, nonempty parsed SVG path outlines, paired stroke counts, hard-pen bounds and rough-style overflow. Contact sheets were generated for all new glyphs; only samples were visually inspected. This does not certify every character's stroke order, regional variant or fidelity to the user's handwriting. In particular, Bopomofo, ligatures and rare characters require human review before coursework submission.

Folder names follow InkTrace: 工整 = hard pen; 潦草 = brush simulation. The new files contain no embedded raster, fonts or scripts.
