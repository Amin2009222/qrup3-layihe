# Tələbə nəticələrinin təhlili: Qrup 3

Qarabağ Universiteti, Biznes və İqtisadiyyat Fakültəsi
Rəqəmsal Texnologiyalar və Proqramlaşdırma, Payız 2026

**Sual:** İki qrupun (101 və 102) nəticələri necədir və imtahan balını quiz, davamiyyət və layihə balından proqnozlaşdırmaq olarmı?

## Fayllar

| Fayl | Təsvir |
|---|---|
| `Qrup3_layihe.ipynb` | Əsas notebook: idxal, yoxlama, təmizləmə, təhlil, qrafik, hesabat |
| `qrup3_telebeler.csv` | Orijinal verilənlər (dəyişdirilmir) |
| `qrup3_telebeler_temiz.csv` | Təmizlənmiş verilənlər (notebook yaradır) |
| `hesabat.xlsx` | Excel hesabatı (notebook yaradır): Təmiz məlumat, Qrup xülasəsi, Hərf paylanması, Silinən sətirlər, Korrelyasiya |
| `hesabat.txt` | 1 səhifəlik mətn (notebook yaradır, rəqəmlər koddan f-string ilə gəlir) |
| `qrafik1_herf.png`, `qrafik2_qrup.png`, `qrafik3_layihe_imtahan.png`, `qrafik4_heatmap.png` | 4 qrafik (notebook yaradır): hərf, qrup, layihə–imtahan, korrelyasiya heatmap-i |
| `Qrup3_hesabat.pdf` | 1 səhifəlik hesabat (təlimatın 6-cı mərhələsi); ayrıca hazırlanıb |
| `Qrup3_etrafli_hesabat.pdf` | Ətraflı hesabat: layihə, təmizləmə, nəticələr, qrafiklər, məhdudiyyətlər və bütün kodun izahı (nə edir, niyə belə yazılıb); ayrıca hazırlanıb |
| `Qrup3_notebook.pdf` | Notebook-un PDF görünüşü (kod və nəticələr); ayrıca hazırlanıb |
| `requirements.txt` | Lazımi kitabxanalar |

## İşlətmə qaydası

**Google Colab:**
1. colab.research.google.com saytını açın, **File → Upload notebook** seçin və `Qrup3_layihe.ipynb` faylını yükləyin.
2. Sol paneldə qovluq işarəsinə (**Files**) basın, sonra **Upload to session storage** işarəsi ilə `qrup3_telebeler.csv` faylını yükləyin.
   Fayl adı fərqli olsa da (məsələn `qrup3_telebeler_2.csv`) kod onu özü tapır. Fayl yüklənməyibsə, Run all zamanı yükləmə düyməsi çıxacaq.
3. **Runtime → Run all** seçin. Təmiz CSV, Excel, 4 qrafik və `hesabat.txt` avtomatik yaranır.
4. Colab-dakı fayllar müvəqqətidir, sessiya bağlananda silinir. Lazım olan faylı Files panelində sağ düymə → **Download** ilə endirin.

**Colab-da işləmirsə:**
- "Choose files" düyməsi çıxmırsa və ya "Yükləmə düyməsi işləmədi" yazılırsa, brauzer yükləmə pəncərəsini bloklayır. Sol paneldə qovluq işarəsinə basın, **Upload** ilə `qrup3_telebeler.csv` faylını yükləyin və yenidən **Runtime → Run all** basın.
- Notebook-u **File → Upload notebook** ilə açın. Sol paneldəki Files bölməsinə atılan .ipynb faylı notebook kimi açılmır.
- Colab-da fayllar müvəqqətidir: sessiya bağlanandan sonra CSV faylını yenidən yükləyin.

**Öz kompüterinizdə:**
```bash
pip install -r requirements.txt
jupyter notebook Qrup3_layihe.ipynb
```
CSV faylı notebook ilə eyni qovluqda olmalıdır.

## Qeyd: 5-ci mərhələ (model)

Təlimatdakı model mərhələsi müəllimin icazəsi ilə edilmədi. Proqnoz sualına korrelyasiya səviyyəsində cavab verilir. `requirements.txt` faylında `scikit-learn` təlimatdakı siyahıya uyğun saxlanılıb, notebook onu istifadə etmir. `seaborn` heatmap üçün əlavə olunub (Colab-da əvvəlcədən quraşdırılıb).

## Qrup üzvləri

- **Ləman**: idxal və yoxlama, README, requirements
- **Nuray**: təmizləmə
- **Tuqay**: təhlil
- **Amin**: qrafiklər (heatmap daxil)
- **Nərmin**: hesabat (Excel, 1 səhifəlik mətn), məhdudiyyətlər

## Etika

Bu təhlil tələbələr haqqında qərar vermək üçün istifadə edilməməlidir, yalnız tədris məqsədi daşıyır. Verilənlər uydurmadır.
