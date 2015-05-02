On Windows, [PortableJekyll](https://github.com/madhur/PortableJekyll) is the answer. There's [an unofficial Windows guide](http://jekyllrb.com/docs/windows/#installation) posted on Jekyll's main site, which I haven't tried.

Below you can see how I attempted to run Jekyll on Cygwin.
***
You want to [use Jekyll with Pages](https://help.github.com/articles/using-jekyll-with-pages/). You want to test things out on [[Windows/Cygwin|Home]]. You like [a challenge](http://matt.scharley.me/2012/03/10/windows-cygwin-and-jekyll.html).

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