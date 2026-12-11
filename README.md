# İzah edilə bilən kredit riski sistemi (XAI)

“Süni intellekt modellərində qərarların izaholunması: izaholunan süni intellekt metodlarının maşın öyrənməsi alqoritmlərində tətbiqi və müqayisəli təhlili” məqaləsinin kodu, nəticələri və veb tətbiqi.

**Müəllif:** Xəqani Sadıqov, Azərbaycan Dövlət İqtisad Universiteti (UNEC)

*English summary:* Code and web application accompanying an Azerbaijani-language article on explainable AI for credit risk. Five ML models are compared on the German Credit dataset; XGBoost decisions are explained with SHAP and LIME; explanation stability, fidelity, cost-based thresholds and group fairness are evaluated. The web app computes exact TreeSHAP in the browser.

## Məzmun

| Qovluq / fayl | Təsvir |
|---|---|
| `notebook/XAI_Kredit_Riski_Tetbiq.ipynb` | Bütün hesablamaları təkrarlayan Google Colab notebook-u (nəticələri ilə birlikdə) |
| `docs/index.html`, `docs/model.json` | Veb tətbiq (GitHub Pages ilə açılır) və ixrac olunmuş XGBoost modeli |
| `js/model.js` | XGBoost proqnozu və dəqiq TreeSHAP alqoritminin JavaScript reallaşdırması |
| `tests/test_treeshap.js` | JavaScript TreeSHAP nəticələrinin Python SHAP ilə müqayisəsi |
| `requirements.txt` | Nəticələrin alındığı dəqiq kitabxana versiyaları |
| `CITATION.cff`, `.zenodo.json` | İstinad və Zenodo arxivi üçün metaməlumat |

## Nəticələrin təkrarlanması

1. Notebook-u Google Colab-da açın: **File → Upload notebook**.
2. **Runtime → Run all** seçin (təxminən 5–7 dəqiqə). Lazımi kitabxanalar avtomatik quraşdırılır.
3. Bütün təsadüfi proseslər sabit toxumla (`SEED = 42`) aparılır.

Yoxlanılmış mühit: Python 3.13 və `requirements.txt`-dəki versiyalar (notebook-un ilk xanası da bu versiyaları quraşdırır). Yerli mühitdə: `pip install -r requirements.txt`. Colab-da versiyalar fərqli ola bilər; bu halda qrafiklərin görünüşü və son rəqəmlər cüzi dəyişə bilər.

## TreeSHAP yoxlaması

```bash
node tests/test_treeshap.js
```

Gözlənilən nəticə: 250 test müştərisi üzrə SHAP dəyərlərinin maksimal fərqi təxminən `8.5e-7`.

## Veb tətbiq

Canlı versiya: `https://İSTİFADƏÇİ-ADI.github.io/xai-kredit-riski/` (GitHub Pages aktiv edildikdən sonra).

Model tamamilə istifadəçinin brauzerində işləyir, məlumat serverə göndərilmir. İmkanlar:

- **Qərar və səbəblər:** risk ehtimalı, təsdiq/rədd qərarı və hər amilin SHAP təsiri
- **Qərar həddi:** bankın siyasətini sürüşdürücü ilə dəyişmək (xərc əsaslı optimal hədd 12%)
- **Kontrfaktual təkliflər:** “nə dəyişsə, kredit təsdiq olar?”
- **İkinci rəy:** şəffaf loqistik reqressiyanın qərarı və modellərin razılaşıb-razılaşmaması
- **Amil həssaslığı (ICE):** bir amil dəyişəndə riskin necə dəyişdiyi və təsdiq aralığı
- **İki müştərinin müqayisəsi:** qərar fərqinin SHAP fərqləri ilə amillərə bölünməsi
- **Toplu yoxlama:** CSV faylındakı müştərilərin hamısının qiymətləndirilməsi və nəticənin yüklənməsi
- **Qərar arayışı:** müştəri üçün çap oluna bilən izah (qərar, əsas 3 səbəb, təsdiqə aparan addımlar)

Yerli olaraq açmaq üçün:

```bash
cd docs && python3 -m http.server 8000
```

sonra brauzerdə `http://localhost:8000` ünvanını açın. (`index.html` faylını birbaşa iki kliklə açmaq işləmir, çünki brauzer `model.json` faylını yükləməyə icazə vermir.)

## Məlumat

- German Credit (Statlog): Hofmann, H. (1994). UCI Machine Learning Repository. https://doi.org/10.24432/C5NC77 (notebook-da `scorecardpy` paketi vasitəsilə yüklənir).
- Breast Cancer Wisconsin (Diagnostic): Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). https://doi.org/10.24432/C5DW2B (scikit-learn-ə daxildir).

## Qeyd

Tədris və tədqiqat məqsədli nümayişdir. Real kredit qərarları üçün istifadə olunmamalıdır.

## Lisenziya

Kod MIT lisenziyası ilə yayılır (bax: `LICENSE`).
