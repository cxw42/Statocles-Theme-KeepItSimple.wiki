These are my notes on how I converted the theme, for the sake of converting other themes from styleshout.

## Installing

- `cpanm Statocles`
- Install https://github.com/vim-scripts/mojo.vim in Vim

## How Statocles works

### Default layout

`theme/layout/default.html.ep` is the default layout for pages.  [S::App::Basic](https://metacpan.org/source/PREACTION/Statocles-0.093/lib/Statocles/App/Basic.pm#L8) composes `S::App::Role::Store`.  That role [refers to](https://metacpan.org/source/Statocles::App::Role::Store#L69) `layout.html`.  Then, code [here](https://metacpan.org/source/Statocles::Site#L743) converts `layout.html` into `qw(layout default.html)`.

### Theme assets

Any file in a theme that doesn't end in `.ep` will probably be copied as-is into the site's theme directory.  [This](https://metacpan.org/source/PREACTION/Statocles-0.093/lib/Statocles/App/Role/Store.pm#L56) pulls the files, and then [this](https://metacpan.org/source/PREACTION/Statocles-0.093/lib/Statocles/Theme.pm#L247) filters out the `/\.ep$/` files.

## Basics

1. Download, unzip, and commit the initial state
1. Add `.editorconfig`
1. Regularize whitespace: `wtf -i -E lf -x 3 -v readme.txt` (using https://github.com/dlenski/wtf)
1. Copy `robots.txt.ep` and `sitemap.xml.ep` from the Statocles default theme into `site/`.

## Extract the layout

In Statocles, the layout is the wrapper around whatever content a particular page may include.  The three default layouts are:

- `layout/blank.html.ep`: no visible header, footer, or sidebar
- `layout/full-width.html.ep`: No visible sidebar
- `layout/default.html.ep`: Visible header, footer, and sidebar

1. Take a look at the files included with the theme and see which ones to pull from.
1. Diff the pertinent files to find the common header/footer/sidebar.  Vim can diff up to four files at once, and `C-w =` will set all Vim windows to the same width.
1. Extract the parts per the bullets above.
1. Add `<%= content %>` where the main page content should go.  (Or `% content`, which trims trailing whitespace.)

## Extract partials into `site/`

1. Copy the contents of `<head>` into `site/head_common.html.ep`
1. In each layout, replace those contents with `%= include 'site/head_common.html.ep'`
    - Remember that it's `%= include`, not `% include`.

1. Edit `site/head_common.html.ep` alongside the default Statocles theme's `site/default.html.ep`
    - Replace `title`, `meta`, and `link` tags in the theme with the corresponding tag-generation code from the default theme.
1. `layout/default.html.ep`: Move the sidebar code into `site/sidebar.html.ep`, and add `%= include 'site/sidebar.html.ep'`
1. `layout/default.html.ep`: Move the footer code into `site/footer.html.ep`, and add `%= include 'site/footer.html.ep'`.
1. In `layout/full-width.html.ep`, replace the footer code with `%= include 'site/footer.html.ep'`
1. **Edit** In each layout file, make sure the `<h1>` links to `/index.html` rather than `index.html`, since each blog post is its own directory with its own `index.html`.

## Initial test

At this point, I decided to try it.

1. `statocles create test`
1. Copy all of the new theme files into `test/theme`, overwriting whatever is already there
1. `cd test`
1. `statocles build && statocles daemon` - repeat until errors fixed.
    - For some reason, I had to copy `theme/layout/default.html.ep` into `theme/layout.html.ep`.  I'm not sure why.  The error message was `ERROR: Template "layout.html.ep" does not exist in theme directory ".../test/theme", and I got a pointer to this workaround from <http://preaction.me/statocles/pod/Statocles/Help/Upgrading/source.html>.
    - If I only copy the directories, and not the files, into `theme/`, I don't get that error.
    - I had to change the CSS paths from `css/...` to `/theme/css/...`.

And it looks vaguely like it should! :)
TODO continue extracting partials

## Blog

1. Copy from the Statocles default theme into `blog/` `index.atom.ep` and `index.rss.ep`.
1. Figure out which are the blog and blog-post pages.  For Keep It Simple, the blog is `blog.html` and each article is `single.html`.
1. Copy those to `blog/index.html.ep` and `blog/post.html.ep`, respectively.
1. Remove from `blog/post.html.ep` the lines from the top of the file to the line matching the last line before `%= content` in `layout/default.html.ep`.  In my case, that was to and including the `<div id="main">` line.
1. Remove from `blog/post.html.ep` the lines from the line matching the first line after `%= content` in `layout/default.html.ep` to the end.  In my case, that was from `-- main End --` to the end.
1. Do likewise for `blog/index.html.ep`.

Now put in the EP information:

1. Copy the Perl code from the default theme's `post.html.ep` into the appropriate places in the new theme's `post.html.ep`.  This is the content for an individual blog post.
1. Likewise for `blog/index.html.ep`.  This is the content for any listing of multiple blog posts, e.g., the main blog page or a tag-specific page.

## More good stuff

1. Move the `<nav>` element from `layout/default.html.ep` into a partial `site/nav.html.ep`.  Merge in the navbar Perl code from the default theme's `layout/default.html.ep`.
1. Likewise for `layout/fullwidth.html.ep`
1. The `content tags => ...` block defines the tags that are later used by `site/sidebar.html.ep`.  See implementation [here](https://metacpan.org/source/PREACTION/Statocles-0.093/lib/Statocles/Template.pm#L162).  In `blog/post.html.ep`, use `$self->tags` for this post's tags.  In `blog/index.html.ep`, use `$app->tags` for all known tags.

## Caveats

- When using a variable, make sure it has a value first.  For example, in a blog post,

      links:
        crosspost:
          - https://example.com/1
          - https://example.com/2

  sets the `$link->href` fields to the given links, but the `$link->title` fields are `undef`.

## Escaping

- In Statocles, `%=` substitutes literally, and `%==` HTML-escapes.  I can't find this documented in the POD, but it is [here](http://preaction.me/statocles/docs/theme/), in section "Template Values".
- If you need to escape in Perl code, use `_escape()`.  I can't find this documented, but it is [here](https://metacpan.org/source/SRI/Mojolicious-8.18/lib/Mojo/Template.pm#L148) in Mojo::Template.
- In order to check the effect of escaping, you have to View Source.  Looking at an element in the Inspector will show you the de-escaped element, if it was escaped in the first place.

TODO next: footer