# themakinaci

Computational engineering and mathematics with an aerospace focus: CFD and FEA, rigid-body dynamics and statistics, formal proofs in Lean 4. Every result is scripted, reproducible and openly licensed.

Havacılık ve uzay odaklı hesaplamalı mühendislik ve matematik: akış ve yapısal analiz, rijit cisim dinamiği ve istatistik, Lean 4 ile biçimsel ispat. Her sonuç betikle üretilir, yeniden üretilebilir ve açık lisanslıdır.

## Öne çıkanlar / Highlights

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/themakinaci/naca63-012-wing-cfd-fea"><img src="https://raw.githubusercontent.com/themakinaci/naca63-012-wing-cfd-fea/main/cfd/gorseller/ince_p_kanat.png" alt="Kanat yüzey basıncı"></a>
<br><b>Kanat: CFD + FEA</b><br>
NACA 63-012, Re = 5×10⁵, α = 5°. Üç mesh ile bağımsızlık (orta–ince farkı CL'de %0.07), basıncın 2 mm alüminyum kabuğa aktarılması, XFLR5 karşılaştırması.<br>
<sub>Ansys Fluent, Ansys Mechanical, XFLR5</sub>
</td>
<td width="33%" valign="top">
<a href="https://github.com/themakinaci/math-physics/tree/main/physics/dynamics/dice-predictability"><img src="https://raw.githubusercontent.com/themakinaci/math-physics/main/physics/dynamics/dice-predictability/output/dice-predictability.png" alt="Bardakta zar"></a>
<br><b>Bardakta zar: öngörülebilirlik</b><br>
Rijit cisim benzetimi: 10⁻⁶'lık durum farkı birkaç çarpmada büyür; şiddetli sallamada son yüz, sallamanın başından şans düzeyinde (1/6) tahmin edilir.<br>
<sub>C (MuJoCo), Python</sub>
</td>
<td width="33%" valign="top">
<a href="https://github.com/themakinaci/math-physics/tree/main/mathematics/calculus/oxford-mat-2013-q3"><img src="https://raw.githubusercontent.com/themakinaci/math-physics/main/mathematics/calculus/oxford-mat-2013-q3/output/oxford-mat-2013-q3.png" alt="Kübik eğrinin altındaki alan"></a>
<br><b>Biçimsel ispat</b><br>
Oxford MAT sorularının ve Cebrail'in Borusu'nun sonuçları Lean 4 ve Mathlib ile ispatlanır; CI her değişiklikte ispatları derler ve eksik adım (sorry) bırakılmadığını denetler.<br>
<sub>Lean 4, Python, Julia</sub>
</td>
</tr>
</table>

## Depolar

| Depo | Konu | Araçlar |
|---|---|---|
| [naca63-012-wing-cfd-fea](https://github.com/themakinaci/naca63-012-wing-cfd-fea) | NACA 63-012 dikdörtgen kanat: 3B akış analizi, mesh bağımsızlığı, basınçla yapısal analiz | Ansys Fluent, Ansys Mechanical, XFLR5 |
| [math-physics](https://github.com/themakinaci/math-physics) | Matematik ve fizik problemlerinin çözümleri, görselleri, animasyonları ve ispatları | Python, Julia, Lean 4, C (MuJoCo) |
| [xyzeksen-site](https://github.com/themakinaci/xyzeksen-site) | XYZ Eksen bağlantı sayfası ([xyzeksen.com](https://xyzeksen.com)) | HTML, CSS |

## Lisans

Bu profil [CC BY 4.0](LICENSE.md) lisanslıdır. Her deponun lisansı kendi klasöründedir: kod MIT, diğer içerik CC BY 4.0; hepsinde koşul atıftır (themakinaci).

---

Documentation is in Turkish with English summaries. Code is MIT, other content CC BY 4.0; attribution to themakinaci is required.
