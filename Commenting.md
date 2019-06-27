Various options for static sites - https://darekkay.com/blog/static-site-comments/

GitHub comments - http://donw.io/post/github-comments/

 - RO (currently)
 - Maybe iframe the post-comment widget from Gitment to permit GitHub account-holders to comment?
   - E.g., https://github.com/azu/github-issue-widget

Gitment - https://imsun.github.io/gitment/

 - RW for users with GitHub accounts
 - Requires that the frontend have OAuth information, which may be a security concern.
 - Does have a "post new comment if logged in" widget.  Could that be iframed into a GitHub comments site?
 - Editor: https://github.com/imsun/gitment/blob/master/src/theme/default.js#L204

Staticman - https://staticman.net/docs/

 - RW; does not require commenters to have particular accounts.  
 - Each comment is saved into a new file
 - Looks like you need a CI job to rebuild the site when a new comment is added.