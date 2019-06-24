This will eventually hold notes on how I converted the theme, for the sake of converting other themes from styleshout.

Note: `theme/layout/default.html.ep` is the default layout for pages.  [S::App::Basic](https://metacpan.org/source/PREACTION/Statocles-0.093/lib/Statocles/App/Basic.pm#L8) composes `S::App::Role::Store`.  That role [refers to](https://metacpan.org/source/Statocles::App::Role::Store#L69) `layout.html`.  Then, code [here](https://metacpan.org/source/Statocles::Site#L743) converts `layout.html` into `qw(layout default.html)`.

1. Download, unzip, and commit the initial state
1. Add `.editorconfig`
1. Regularize whitespace: `wtf -i -E lf -x 3 -v readme.txt` (using https://github.com/dlenski/wtf)
