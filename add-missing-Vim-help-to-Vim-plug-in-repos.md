```sh
#!/usr/bin/env bash

# description: add missing Vim help to Vim plug-in repo
# usage: add-vim-help.sh repos/*
# needs:
# - md2vim from https://github.com/FooSoft/md2vim
# - hub from https://github.com/github/hub/ to open a Github pull request

for d in "$@"
  do (
    # only enter repo if doc missing
    if   [ -d "$d/doc" ]; then
      continue
    else
      cd "$d" || continue
    fi
    echo "adding Vim help file to $d..."
    mkdir doc
    # add Readme in Markdown if in RST format
    [ -f README.rst ] && pandoc --from rest --to markdown README.rst --output README.md
    file="$d".txt

    # remove vim prefix or suffix from help tags
    file=${file##vim-}
    file=${file%%.vim}
    file=${file%%-vim}

    # convert help file
    md2vim README.md "doc/$file"

    # set as help file
    echo ' vim:tw=78:ts=8:ft=help:norl:' >> "doc/$file"

    # push
    git add --all && git commit -m 'add Vim help' && git push
    # open pull request
    command -v hub >/dev/null 2>&1 && hub pull-request -p -m 'add Vim help'
    echo "... done"
    )
done
```