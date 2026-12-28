# themakinaci

Fizik, daha çok nükleer fizik meraklısı amatör bir ayı. Akış, ısı ve gerilme analizi, dinamik ve Lean 4 ile biçimsel ispat. Her sonuç betikle üretilir ve açık lisanslıdır.

An amateur bear with a taste for physics, mostly nuclear. Flow, heat and stress analysis, dynamics, and formal proofs in Lean 4. Every result is scripted and openly licensed.

## Öne çıkanlar / Highlights

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/themakinaci/reusable-rocket-dynamics"><img src="https://raw.githubusercontent.com/themakinaci/reusable-rocket-dynamics/main/tower-catch/output/tower-catch.png" alt="Starship üst kademesinin kule kollarıyla yakalanması"></a>
<br><b>Kule kollarıyla yakalama: iniş dinamiği</b><br>
Starship Flight 16 görüntü kaydından ölçüm: iki motorlu frende kuvvet/ağırlık 1.28, motorlar kapandıktan sonra kollarda en büyük 1.23. En az yakıtlı inişin ispatı ve üç sayısal model.<br>
<sub>Python, Lean 4</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/themakinaci/fuel-rod-thermal-stress-fea"><img src="https://raw.githubusercontent.com/themakinaci/fuel-rod-thermal-stress-fea/main/gorsel/ansys_3b_sicaklik.png" alt="Yakıt çubuğunda sıcaklık"></a>
<br><b>Yakıt çubuğu: sıcaklık ve ısıl gerilme</b><br>
20 kW/m'de pelet merkezi 934 °C, yüzeyi 486 °C. Pelet 5.5–6.7 kW/m'de çatlamaya başlar. Ansys sonuçları elle çözümle ve 3B modelle karşılaştırıldı.<br>
<sub>Ansys Mechanical, Python</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/themakinaci/naca63-012-wing-cfd-fea"><img src="https://raw.githubusercontent.com/themakinaci/naca63-012-wing-cfd-fea/main/cfd/gorseller/ince_p_kanat.png" alt="Kanat yüzey basıncı"></a>
<br><b>Kanat: CFD + FEA</b><br>
NACA 63-012, Re = 5×10⁵, α = 5°. Üç mesh ile bağımsızlık (orta–ince farkı CL'de %0.07), basıncın 2 mm alüminyum kabuğa aktarılması, XFLR5 karşılaştırması.<br>
<sub>Ansys Fluent, Ansys Mechanical, XFLR5</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/themakinaci/math-physics/tree/main/physics/dynamics/dice-predictability"><img src="https://raw.githubusercontent.com/themakinaci/math-physics/main/physics/dynamics/dice-predictability/output/dice-predictability.png" alt="Bardakta zar"></a>
<br><b>Bardakta zar: öngörülebilirlik</b><br>
Rijit cisim benzetimi: 10⁻⁶'lık durum farkı birkaç çarpmada büyür; şiddetli sallamada son yüz, sallamanın başından şans düzeyinde (1/6) tahmin edilir.<br>
<sub>C (MuJoCo), Python</sub>
</td>
</tr>
</table>

## Çalışmalar

### Roket dinamiği

| Çalışma | Konu | Araçlar |
|---|---|---|
| [Kule kollarıyla yakalama](https://github.com/themakinaci/reusable-rocket-dynamics/tree/main/tower-catch) | Starship üst kademesinin iniş dinamiği: en az yakıtlı iniş, görüntü analiziyle ölçüm, kol yükü | Python, Lean 4 |
| [Düşey iniş: gecikme ve geri besleme](https://github.com/themakinaci/reusable-rocket-dynamics/tree/main/vertical-landing) | Geç ateşlemenin bedeli, geri beslemenin düzeltebildiği en büyük gecikme | Simulink, Python |
| [Motorun tepki süresi ve rastgele inişler](https://github.com/themakinaci/reusable-rocket-dynamics/tree/main/engine-response) | Tepki süresi, azalan kütle, en düşük itki; örnek hata dağılımlarıyla iniş başarısı | Simulink, MATLAB, Python |
| [İnişte motor arızası ve yörünge izleme](https://github.com/themakinaci/reusable-rocket-dynamics/tree/main/engine-failure) | Tek motor sönerse gereken itki payı, yedek motorun süresi; yatay sapma, rastgele inişler | Simulink, MATLAB, Python |
| [Gövde etrafında akış](https://github.com/themakinaci/reusable-rocket-dynamics/tree/main/body-aerodynamics) | Silindirden gemi ölçeğine sürükleme; bağımsız çözücü ve yayımlanmış değerlerle karşılaştırma | Ansys Fluent, C, Python |

### Dinamik ve kararlılık

| Çalışma | Konu | Araçlar |
|---|---|---|
| [Nükleer reaktör tasarımı](https://github.com/themakinaci/math-physics/tree/main/physics/nuclear/ipho-2015-q3) | Reaktör fiziği, en küçük hacim, nötronun yavaşlatılması | Python, Lean 4 |
| [Nokta reaktör kinetiği](https://github.com/themakinaci/math-physics/tree/main/physics/nuclear/point-kinetics) | Gecikmiş nötronlar, kararlılık, ters problem | Python, Lean 4 |
| [Sıcaklık geri beslemesi](https://github.com/themakinaci/math-physics/tree/main/physics/nuclear/temperature-feedback) | Doppler etkisi, reaktör gücünün dengesi, kararlılık ve salınım | Python, Lean 4 |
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

Matematik ve fizik problemleri [math-physics](https://github.com/themakinaci/math-physics), roket dinamiği çalışmaları [reusable-rocket-dynamics](https://github.com/themakinaci/reusable-rocket-dynamics) deposundadır. XYZ Eksen bağlantı sayfası: [xyzeksen.com](https://xyzeksen.com), kaynağı [xyzeksen-site](https://github.com/themakinaci/xyzeksen-site).

## Lisans

Bu profil [CC BY 4.0](LICENSE.md) lisanslıdır. Her deponun lisansı kendi klasöründedir: kod MIT, diğer içerik CC BY 4.0; hepsinde koşul atıftır (themakinaci).

---

Documentation is in Turkish with English summaries. Code is MIT, other content CC BY 4.0; attribution to themakinaci is required.
