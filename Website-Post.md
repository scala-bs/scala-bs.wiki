How do I write a new post on our website?

## Overview

Our website is [hosted on github][repo] using [github pages][pages] with the static website generator [Jekyll][jekyll]. It is set up by just pushing the modified jekyll sources into the [website repository][repo]. Github will then generate the static website in the background and make it available. This might take up to 10 minutes.

Posts are organized in the [posts folder][posts] of the jekyll sources and are included in the website during website generation. They are written in [Markdown][md] using [kramdown syntax][kd]. To write a new post, a new Markdown file has to be created in the [posts folder][posts].


## Writing a new post

Writing a new post involves the following steps:

1.  Do one of the following:
    1. Go to the [posts folder][posts] and create a new file.
    2. Clone the github repository and create a new file.
2.  Name the file according to the following scheme: YEAR-MONTH-DAY-POST-TITLE.md (e.g. 2014-08-14-First-Meeting.md).
3.  Write a file **header** containing a subset of the following keys:

    General keys:
    *   pos: Position of the post. Determines an ordering over all posts. _(mandatory)_
    *   title: Title of the post. If specified, overrides the title from the filename. _(optional)_




[repo]: https://github.com/scala-bs/scala-bs.github.io
[pages]: https://pages.github.com
[jekyll]: http://jekyllrb.com
[posts]: https://github.com/scala-bs/scala-bs.github.io/tree/master/_posts
[md]: http://daringfireball.net/projects/markdown/
[kd]: http://kramdown.gettalong.org/syntax.html