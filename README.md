# A/L ICT 2026 — අනාවැකි ආකෘති පත්‍රය &amp; පුහුණු පිටු

GitHub Pages මත පළකරන සම්පූර්ණ static site එකක් (build step එකක් නැත — HTML/JS/CSS පමණි).

## පිටු සිතියම

| පිටුව | ගොනුව | අන්තර්ගතය |
|---|---|---|
| 🏠 Hub | `index.html` | පිටු දෙකටම සබැඳි, GitHub Pages මූලික පිටුව (`/AL-ICT/`) |
| 📄 ආකෘති පත්‍රය + සටහන් | `docs/index.html` | Paper I MCQ 50, Paper II A/B රචනා + පිළිතුරු/ලකුණු මාර්ගෝපදේශ, ලකුණු දීමේ සාරාංශය, මාස්ටර් පොයින්ට්ස්, කෙටි සටහන්, flip card game (417), උපාය මාර්ග |
| 💻 Programming MCQ | `docs/programming-mcq.html` | HTML/CSS/Python/SQL/PHP/JS/IoT ප්‍රශ්න 200, හරි/වැරදි පරීක්ෂාව, පැහැදිලි කිරීම්, answer key |

`AL-ICT-2026-Model-Paper-Sinhala.html` යනු `docs/index.html` වෙත යොමු කරන redirect එකකි
(පිටුව දෙවරක් පිටපත් කිරීමෙන් සබැඳි බිඳ වැටුණි — මූලාශ්‍රය එකක් පවත්වා ගනිමු).

## සබැඳි නීතිය (404 වළක්වා ගැනීමට)

* Pages build source: branch එකේ **මූලය** (`/`). එබැවින් `docs/index.html` හි සබැඳි ලියන්නේ
  `docs/`-ට සාපේක්ෂව (`programming-mcq.html`), `index.html` (hub) හි ලියන්නේ මූලයට සාපේක්ෂව (`docs/...`).
* නව පිටුවක් එක් කළොත්: `docs/` තුළ තබා, hub එකේ හා අනෙක් පිටුවේ සබැඳිය යාවත්කාලීන කරන්න.

## MCQ පිටුවේ විශේෂාංග

* ප්‍රශ්න 200ම 4-option; නිවැරදි පිළිතුරේ **ස්ථානය seeded shuffle** එකකින් අහඹු වේ (පිළිතුර සෑම විටම (1) වීම වළක්වයි).
  Answer key එකත් එම model එකෙන්ම ගොඩනඟන නිසා පත්‍රිකාව හා key එක කිසි විටෙක නොගැළපෙන අවස්ථාවක් නැත.
* කාණ්ඩ පෙරහන් කිරීම (`#html`, `#css`, `#py`, `#sql`, `#php`, `#js`, `#iot`, `#pred` hash deep-links), පෙළ සෙවීම,
  “වැරදි ප්‍රශ්න පමණයි” නැවත-පුහුණුව, 🔀 විකල්ප මාරු (නැවත උත්සාහයක්), ප්‍රගතිය `localStorage` හි සුරැකීම, මුද්‍රණය (print) සඳහා සකස් CSS.
* `RAW` පේළි ආකෘතිය: `[කාණ්ඩය, ප්‍රශ්නය, විකල්ප 4, පිළිතුරු දර්ශකය (0-3), පැහැදිලි කිරීම, (අවශ්‍යනම් code)]`.
  පැහැදිලි කිරීම්වල `inline code` ලිවිය හැක — එය `<code>` බවට පත් වේ.

## ස්ථානීයව බලන්න

```bash
python3 -m http.server 8000
# http://localhost:8000/           -> hub
# http://localhost:8000/docs/index.html
# http://localhost:8000/docs/programming-mcq.html
```
