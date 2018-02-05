We use Icomoon.io to handle project's icons. It allows us to embed icons from multiples libraries while only including what we need, thus reducing the bundle size by ~100ko.

Here is the full procedure to see or add new icons:

1. Go on https://icomoon.io/app/#/projects
2. Import project => `config/icomoon_icons.json`
3. Search and add your icons
4. Go to Generate Font and add unicode alternatives to the characters you've added (you can use http://emojipedia.org) to avoid printing a silly ▯ while font is loading
5. Download the font
6. Run `./rel/icomoon_bundle_extractor.sh ~/Downloads/icomoon.zip`
7. Enjoy being a really successful and talented person 