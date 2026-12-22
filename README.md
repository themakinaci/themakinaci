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
<a href="https://github.com/themakinaci/math-physics/tree/main/physics/astrophysics/ipho-2024-q3"><img src="https://raw.githubusercontent.com/themakinaci/math-physics/main/physics/astrophysics/ipho-2024-q3/output/ipho-2024-q3.png" alt="Kara dul pulsarı"></a>
<br><b>Kara dul pulsarı: yörünge ve kararlılık</b><br>
IPhO 2024 Teori 3: ikili sistemin dinamiği ve yıldızın kararlılığı. Lean 4 ispatlarını CI her değişiklikte derler ve eksik adım (sorry) bırakılmadığını denetler.<br>
<sub>Python, Lean 4</sub>
</td>
</tr>
</table>

## Çalışmalar

### Dinamik ve kararlılık

| Çalışma | Konu | Araçlar |
|---|---|---|
| [Nükleer reaktör tasarımı](https://github.com/themakinaci/math-physics/tree/main/physics/nuclear/ipho-2015-q3) | Reaktör fiziği, en küçük hacim, nötronun yavaşlatılması | Python, Lean 4 |
| [Nokta reaktör kinetiği](https://github.com/themakinaci/math-physics/tree/main/physics/nuclear/point-kinetics) | Gecikmiş nötronlar, kararlılık, ters problem | Python, Lean 4 |
| [Bardakta zar](https://github.com/themakinaci/math-physics/tree/main/physics/dynamics/dice-predictability) | Rijit cisim dinamiği, başlangıç koşuluna duyarlılık | C (MuJoCo), Python |
| [Kara dul pulsarı](https://github.com/themakinaci/math-physics/tree/main/physics/astrophysics/ipho-2024-q3) | Yörünge dinamiği, yıldız kararlılığı | Python, Lean 4 |

### Mühendislik analizleri

| Çalışma | Konu | Araçlar |
|---|---|---|
| [NACA 63-012 kanat](https://github.com/themakinaci/naca63-012-wing-cfd-fea) | 3B akış analizi, mesh bağımsızlığı, basınçla yapısal analiz | Ansys Fluent, Ansys Mechanical, XFLR5 |
| [Yakıt çubuğu](https://github.com/themakinaci/fuel-rod-thermal-stress-fea) | Sıcaklık ve ısıl gerilme, yakıt peletinin çatladığı güç, elle çözümle doğrulama | Ansys Mechanical, Python |

### Seçme problemler

| Çalışma | Konu | Araçlar |
|---|---|---|
| [Cebrail'in Borusu](https://github.com/themakinaci/math-physics/tree/main/mathematics/calculus/gabriels-horn) | Analiz | Python, Julia, Lean 4 |
| [Oxford MAT soruları](https://github.com/themakinaci/math-physics#üniversite-giriş-sınavlarından) | Kombinatorik, analiz, mantık | Python, Lean 4 |
| [Johnson teoremi](https://github.com/themakinaci/math-physics/tree/main/mathematics/geometry/johnson-theorem) | Geometri | Python |
| [Barnsley eğreltiotu](https://github.com/themakinaci/math-physics/tree/main/mathematics/fractals/barnsley-fern) | Fraktallar | Python |
| [Vogel modeli](https://github.com/themakinaci/math-physics/tree/main/mathematics/phyllotaxis/vogel-model) | Fillotaksi | Python |

Matematik ve fizik çalışmalarının tamamı [math-physics](https://github.com/themakinaci/math-physics) deposundadır. XYZ Eksen bağlantı sayfası: [xyzeksen.com](https://xyzeksen.com), kaynağı [xyzeksen-site](https://github.com/themakinaci/xyzeksen-site).

## Lisans

Bu profil [CC BY 4.0](LICENSE.md) lisanslıdır. Her deponun lisansı kendi klasöründedir: kod MIT, diğer içerik CC BY 4.0; hepsinde koşul atıftır (themakinaci).

---

Documentation is in Turkish with English summaries. Code is MIT, other content CC BY 4.0; attribution to themakinaci is required.
