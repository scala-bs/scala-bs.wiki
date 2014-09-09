How do I write a new post on our website?

## Overview

Our website is [hosted on github][repo] using [github pages][pages] with the static website generator [Jekyll][jekyll]. It is set up by just pushing the modified jekyll sources into the [website repository][repo]. Github will then generate the static website in the background and make it available. This might take up to 10 minutes.

Posts are organized in the [posts folder][posts] of the jekyll sources and are included in the website during website generation. They are written in [Markdown][md] using [kramdown syntax][kd]. To write a new post, a new Markdown file has to be created in the [posts folder][posts].


## Writing a new post

Writing a new post involves the following steps:

1.  Do one of the following:
    1. Go to the [\_posts folder][posts] and create a new file.
    2. Clone the github repository and create a new file in your local \_posts folder.
2.  Name the file according to the following scheme: YEAR-MONTH-DAY-POST-TITLE.md (e.g. _2014-08-14-First-Meeting.md_).
3.  Write a **file header** containing a subset of the following keys at the top of the file:

    **General keys:**
    +   pos: Position of the post. Determines an ordering over all posts. _(mandatory)_
    +   title: Title of the post (e.g. _Twitter_). If specified, overrides the title from the filename. _(optional)_
    +   subtitle: A subtitle for the post (e.g. _Follow us_ for _Twitter_). _(optional)_
    +   tags: Determines where the post will show on the page. Can be any combination of _meeting_, _col1_, _col2_, and _col3_. _(optional)_

    **Link posts:** _(choose either these keys or the keys from **regular posts**)_
    +   link: The url used in the link (e.g. _https://twitter.com/scalabs_). _(mandatory)_

    **Regular posts:** _(choose either these keys or the keys from **link posts**)_
    +   a: The id of a post. Must start with a letter and can contains only letters, numbers, and the minus sign (e.g. _meeting1-en_). _(mandatory)_
    +   de: If there is a separate post that is a direct German translation of this post, provide its __a__ key here (e.g. _meeting1-de_). _(optional)_
    +   en: If there is a separate post that is a direct English translation of this post, provide its __a__ key here (e.g. _meeting1-en_). _(optional)_
    
    **Meeting posts:** _(meeting posts are **regular posts** that address meetings)_
    +   pos: Must be greater than 30. _(mandatory)_
    +   subtitle: Should be set to the date the meeting will happen (e.g. _AUGUST, 14th 2014_). If the key is not used in the header, defaults to the date as provided in the filename (e.g. having a file named _2014-08-14-First-Meeting.md_ will produce _AUGUST, 14th 2014_ as a subtitle). _(optional)_
    +   tags: Must include _meeting_. _(mandatory)_

    **Static pages:** _(static pages are **regular posts** that do not address meetings, e.g. **About us**)_
    +   pos: Must be between 0 and 29. _(mandatory)_

    **Pages in the footer:** _(**Static pages** or **link posts** that are linked in the footer)_
    +   pos: Must be between 0 and 9 for the left column, between 10 and 19 for the middle column, and between 20 and 29 for the right column. _(mandatory)_
    +   tags: Must be _col1_ for the left column, _col2_ for the middle column, and _col3_ for the right column. _(mandatory)_

    _Example file headers_:
    
    ```
    ---
    title: About us
    pos: 10
    a: about-us-en
    de: about-us-de
    subtitle: Scala Enthusiasts BS
    tags: col2
    ---
    ```

    ```
    ---
    pos: 31
    a: meeting1-en
    de: meeting1-de
    tags: meeting
    ---
    ```

    ```
    ---
    pos: 1
    link: https://twitter.com/scalabs
    subtitle: Follow us
    tags: col1
    ---
    ```

4.  Write the post body using [kramdown syntax][kd]. For an example, check out [the post for our first meeting][firstpost].
5.  Do one of the following:
    1.  If you were using the browser: Save the new file.
    2.  If you were working on a local copy: Commit and push the new file.
6.  The post should be online within 10 minutes.



[repo]: https://github.com/scala-bs/scala-bs.github.io
[pages]: https://pages.github.com
[jekyll]: http://jekyllrb.com
[posts]: https://github.com/scala-bs/scala-bs.github.io/tree/master/_posts
[md]: http://daringfireball.net/projects/markdown/
[kd]: http://kramdown.gettalong.org/syntax.html
[firstpost]: https://raw.githubusercontent.com/scala-bs/scala-bs.github.io/master/_posts/2014-08-14-First-Meeting.md