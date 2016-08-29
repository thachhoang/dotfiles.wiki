## Notes
- [How Jekyll works](http://jekyllbootstrap.com/lessons/jekyll-introduction.html): app life-cycle
- GitHub Pages run Jekyll in safe mode (no plugins [except for a few](https://help.github.com/articles/using-jekyll-plugins-with-github-pages/)), which means [jekyll-compass](https://github.com/mscharley/jekyll-compass) is out ([for now](https://github.com/mscharley/jekyll-compass/issues/30)). The workaround is to pre-compile your CSS and commit your static results, as seen on [hop.ie](http://hop.ie/blog/jekyll-github-pages/) ([source](https://github.com/donovanh/donovanh.github.com)).

## Reference
- [Liquid tags and filters](https://github.com/Shopify/liquid/wiki/Liquid-for-Designers)
- [Jekyll tags and filters](http://jekyllrb.com/docs/templates/)
- [Jekyll variables](http://jekyllrb.com/docs/variables/)

## Windows setup

On Windows, your best bet is [the unofficial Windows guide](http://jekyllrb.com/docs/windows/#installation) posted on Jekyll's main site. [PortableJekyll](https://github.com/madhur/PortableJekyll) works, but updates are slower.

Below you can see how I attempted to run Jekyll on Cygwin.
***
You want to [use Jekyll with Pages](https://help.github.com/articles/using-jekyll-with-pages/). You want to test things out on [[Windows/Cygwin|Cygwin]]. You like [a challenge](http://matt.scharley.me/2012/03/10/windows-cygwin-and-jekyll.html).

Install Ruby:

    apt-cyg install ruby

Install bundler:

    apt-cyg install ruby-bundler # instead of 'gem install bundler'

Optional: When you use `gem install`, the gems could end up in [an unusual place](https://www.cygwin.com/ml/cygwin/2014-11/msg00390.html), `~/bin`. You need to move it to `/bin` before you can use it anywhere.

    install ~/bin/<gem-name> /bin

Now to install Jekyll. Set up a Gemfile in your project and run:

    bundle install

If that fails, and it will, make sure you have all the dependencies:
```
apt-cyg install make
apt-cyg install gcc-core
apt-cyg install libcrypt-devel
apt-cyg install libffi-devel
apt-cyg install zlib-devel
apt-cyg install libiconv-devel
apt-cyg install patch
```

**OK NONE OF THIS WORKS SUCH A WASTE OF TIME I WILL START MY LINUX BOX**