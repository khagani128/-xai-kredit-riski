# GitHub və Zenodo-da dərc etmək (addım-addım)

## 1. GitHub repozitoriyası

1. github.com-da daxil olun → sağ yuxarıda **+ → New repository**.
2. Ad: `xai-kredit-riski`, görünürlük: **Public**. README əlavə etməyin.
3. Yeni repozitoriyada **uploading an existing file** linkinə basın. Zip-i açdığınız `xai-kredit-riski` qovluğunun **içindəki** bütün fayl və qovluqları (`docs`, `js`, `notebook`, `tests`, `README.md` və s.) seçib brauzer pəncərəsinə sürükləyin. Qovluğun özünü yox, içindəkiləri sürükləyin, əks halda Pages `/docs` qovluğunu tapmayacaq.
4. Aşağıda **Commit changes** düyməsini basın.

Qeyd: `.zenodo.json` və `docs/.nojekyll` gizli fayllardır; Windows və macOS onları adətən göstərmir. Onlar yüklənməsə də sayt işləyəcək. Zenodo üçün lazım olsa, GitHub-da **Add file → Create new file** ilə `.zenodo.json` adlı fayl yaradıb məzmununu yapışdırın.

## 2. Veb tətbiqi açmaq (GitHub Pages)

1. Repozitoriyada **Settings → Pages**.
2. **Source:** Deploy from a branch, **Branch:** `main`, qovluq: `/docs` → **Save**.
3. 1–2 dəqiqədən sonra ünvan görünəcək: `https://İSTİFADƏÇİ-ADI.github.io/xai-kredit-riski/`.

## 3. Zenodo DOI

1. zenodo.org-da **Log in → GitHub** ilə daxil olun.
2. Profil menyusundan **GitHub** bölməsinə keçin və `xai-kredit-riski` üçün açarı **On** edin.
3. GitHub-da **Releases → Create a new release**, tag: `v1.1.0` → **Publish release**.
4. Bir neçə dəqiqədən sonra Zenodo-da DOI yaranacaq (`10.5281/zenodo.XXXXXXX`).

## 4. Məqaləni yeniləmək

Repozitoriya, Pages ünvanı və DOI hazır olduqdan sonra məqalənin “Məlumat və kodun əlçatanlığı” bölməsinə bu ünvanları əlavə edin:

- `https://github.com/[istifadəçi-adı]/xai-kredit-riski`
- `https://[istifadəçi-adı].github.io/xai-kredit-riski/`
- `10.5281/zenodo.[nömrə]`

Word-də link əlavə etmək üçün: mətni seçin → sağ klik → **Link**.
