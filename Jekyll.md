You want to [use Jekyll with Pages](https://help.github.com/articles/using-jekyll-with-pages/). You want to test things out on [[Windows/Cygwin|Home]]. You like a challenge.

Install Ruby:

    apt-cyg install rubygems

Installing gems are simple:

    gem install bundler

Except the gems end up in [an unusual place](https://www.cygwin.com/ml/cygwin/2014-11/msg00390.html), `~/bin`. You need to move it to `/bin` before you can use it anywhere.

    install ~/bin/bundle /bin