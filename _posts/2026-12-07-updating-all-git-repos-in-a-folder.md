---
layout: post
title: Updating All Git Repos in a Folder
date: 2026-12-07 10:00 +0200
tags:
- Git
- Bash
- Zsh
- Fish
---

I often switch between two computers, and every time I do I'm greeted by a
bunch of Git repos that are a few days (or weeks) behind. I typically keep
related projects under a single parent folder (e.g. `~/projects` or `~/work`),
so from time to time I find it useful to just sync everything there in one go.
It's simply faster than visiting the repos one by one and discovering that
you've forgotten to pull only after something breaks.

Git doesn't have a built-in command for this, but a simple shell loop gets the
job done. Here's how it looks in the three shells I've used the most over the
years.

<!--more-->

## Bash

```bash
for d in */.git; do
  [ -e "$d" ] || continue
  repo=${d%/.git}
  echo "== $repo"
  git -C "$repo" pull --rebase --autostash
done
```

Globbing for `*/.git` means we only touch the subfolders that are actually Git
repos. The `-e` check is there because Bash leaves a glob that matches nothing
as it is, and you don't want to run `git -C '*'`.

`git -C` saves us from `cd`-ing in and out of each folder, and `--autostash`
means that a dirty working tree won't get in the way of the pull. Drop
`--rebase` if you prefer merges.

## Zsh

Zsh's glob qualifiers make this a bit more compact:

```zsh
for d in */.git(N:h); do
  echo "== $d"
  git -C "$d" pull --rebase --autostash
done
```

`N` makes the glob expand to nothing when there are no matches, and `:h`
("head") strips the trailing `/.git`. Cryptic, but handy.

## Fish

Fish is my current shell, and (as usual) its version is the one I find easiest
to read:

```fish
for d in */.git
    set repo (path dirname $d)
    echo "== $repo"
    git -C $repo pull --rebase --autostash
end
```

No quoting to worry about, and a `for` loop over a glob that matches nothing is
simply a loop that doesn't run. `path` was added in Fish 3.5, so on older
versions you'll need the good old `dirname`.

I've saved this as a function, so I don't have to remember any of it:

```fish
function git-pull-all --description "Pull all Git repos in the current folder"
    for d in */.git
        set repo (path dirname $d)
        echo "== $repo"
        git -C $repo pull --rebase --autostash
    end
end
funcsave git-pull-all
```

## Going faster

The loops above update the repos one at a time, which gets slow when you have
dozens of them. `xargs` can run the pulls in parallel, and this one works the
same in all three shells:

```shell
ls -d */.git | xargs -P 8 -I{} git -C {}/.. pull --rebase --autostash
```

The price you pay is that the output from the different repos gets interleaved,
so it's harder to tell which repo had a problem. I use the plain loop most of
the time and reach for the parallel version only when I'm in a hurry.

And if you just want to see what's new without touching your local branches,
replace the pull with `fetch --all --prune`.

## What about you?

I know there are plenty of dedicated tools for managing a bunch of repos, but
so far a few lines of shell have been enough for me. Do you have other
interesting ideas for tackling this problem? I'd love to hear about them in the
comments!

That's all I have for you today. Keep hacking!
