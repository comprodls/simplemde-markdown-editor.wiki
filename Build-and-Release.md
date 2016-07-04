# build and release workflow.

To release a new version of simplemde-markdown-editor, one need to follow following guidelines.

- Get the latest version of [**marked**](https://github.com/comprodls/marked).
- Make relevant changes in `src/js/simplemde.js` and also `src/css/simplemde.css` (if needed)
- Run `gulp` to initiate *default task* and build dist files, namely: `simplemde.min.js` and `simplemde.min.css`
- Commit changes in a separate branch and make pull-request against develop/master.
- Merge changes after review.
- Release new tag
