# HSK Daily

[![App Store](https://img.shields.io/badge/App%20Store-iOS%20%26%20iPadOS-05615d)](https://apps.apple.com/app/apple-store/id6852448410?pt=128472736&ct=hsk-site-home&mt=8)

Official website (`https://fzelinda.github.io/hsk-daily/`), HSK 3.0 confusing word-pair drills, 11,000 vocabulary lists, support, and privacy policy for **HSK Daily: Learn Chinese** (`App ID: 6852448410`).

The site contains 12 languages, each with a product page, support page and privacy policy. Select a language in the header to keep the current page. Unsupported interface languages default to English. All files work locally and under the GitHub Pages project path.

| Language | Home | Support | Privacy |
| --- | --- | --- | --- |
| English | [Home](index.html) | [Support](support.html) | [Privacy](privacy.html) |
| 简体中文 | [首页](index.zh.html) | [使用帮助](support.zh.html) | [隐私政策](privacy.zh.html) |
| 繁體中文 | [首頁](index.zh-Hant.html) | [使用說明](support.zh-Hant.html) | [隱私權政策](privacy.zh-Hant.html) |
| Tiếng Việt | [Trang chủ](index.vi.html) | [Hỗ trợ](support.vi.html) | [Quyền riêng tư](privacy.vi.html) |
| ไทย | [หน้าหลัก](index.th.html) | [ช่วยเหลือ](support.th.html) | [ความเป็นส่วนตัว](privacy.th.html) |
| 한국어 | [홈](index.ko.html) | [고객 지원](support.ko.html) | [개인정보 처리방침](privacy.ko.html) |
| 日本語 | [ホーム](index.ja.html) | [サポート](support.ja.html) | [プライバシーポリシー](privacy.ja.html) |
| Bahasa Indonesia | [Beranda](index.id.html) | [Dukungan](support.id.html) | [Privasi](privacy.id.html) |
| Русский | [Главная](index.ru.html) | [Поддержка](support.ru.html) | [Конфиденциальность](privacy.ru.html) |
| Español | [Inicio](index.es.html) | [Soporte](support.es.html) | [Privacidad](privacy.es.html) |
| Français | [Accueil](index.fr.html) | [Assistance](support.fr.html) | [Confidentialité](privacy.fr.html) |
| Português | [Início](index.pt.html) | [Suporte](support.pt.html) | [Privacidade](privacy.pt.html) |

## Study resources

- [Confusing Chinese word pairs](compare/index.html) contains 42 comparisons with Chinese and English explanations, Vietnamese and Thai notes, and four self-check questions per pair.
- [HSK 3.0 word lists](hsk-3-0/index.html) groups 11,000 entries by level. Each section of 100 entries contains a sample sentence and its English translation.

See [vocabulary credits](zh-notice.txt) and [exercise credits](finpairs-notice.txt) for authors, modifications and licenses. Preserve the credits and source links in the study page footers.

## Publishing

Publish the entire directory, including the 36 localized pages, 51 study pages, style.css, coast.jpg, fin.png, notices, llms.txt, sitemap.xml and robots.txt. The language selector on localized pages links to the same page in other languages. The two study guides are in English.

In the app source tree, run `python3 Tools/build-site.py` from the GlobalHSK directory to rebuild the guides, notices and crawler files. The 36 localized pages remain hand-edited. Run `python3 Tools/check-site.py` to verify the static output before publishing. Both commands run offline with the Python 3.9+ standard library.

The site uses no analytics, external fonts, executable JavaScript (only static `application/ld+json` structured data and `llms.txt` are included for search indexing), remote images or client-side storage. The privacy pages describe hosting, external links and support email.

Update the contact address on all 24 support and privacy pages when it changes. Keep the membership terms, widget instructions and data retention details aligned with the app. Keep the French dictionary attribution on each homepage.
