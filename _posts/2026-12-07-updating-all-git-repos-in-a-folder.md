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
means that a dirty working tree won't get in the way of the pull (most of the
time, at least - more on this below). Drop `--rebase` if you prefer merges.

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

## When things go wrong

Sooner or later one of the pulls fails, and usually the culprit is some
uncommitted work I forgot about before switching computers. `--autostash`
covers the easy case, where the local changes don't overlap with the incoming
ones. When they do overlap you end up with conflict markers in your working
tree and the original changes still sitting in the stash. Local commits that
conflict with upstream are even more fun, as they leave the repo in the middle
of a rebase.

I don't want a bulk update to make such decisions for me, though. I want it to
update whatever is safe to update and tell me about the rest. That's what
`--ff-only` is for - the pull either fast-forwards, or it refuses and leaves
the repo exactly as it was. All that's left is to collect the repos that got
refused:

```fish
function git-pull-all --description "Pull all Git repos in the current folder"
    set -l failed
    for d in */.git
        set -l repo (path dirname $d)
        echo "== $repo"
        git -C $repo pull --ff-only; or set -a failed $repo
    end
    if set -q failed[1]
        echo
        echo "Needs attention: $failed"
    end
end
```

Repos with conflicting local changes, diverged branches, a detached `HEAD` or
a branch with no upstream all end up in that list, and I can deal with them one
by one. If you'd rather not touch a dirty repo at all, check whether
`git -C $repo status --porcelain` prints anything and skip the repo when it
does.

## Worktrees

In a linked [worktree](https://git-scm.com/docs/git-worktree) `.git` is a
file, not a folder, and `*/.git` matches both. This means that worktrees
living next to the main repo (e.g. `rubocop` and `rubocop-some-fix`) get pulled
as well. It also means the loop does the right thing if you run it inside one
of those "bare repo plus a folder per branch" setups.

Keep in mind that worktrees tend to sit on feature branches that don't have an
upstream yet, so expect to see them in the "needs attention" list. If that
annoys you, limit the loop to real repos - add `test -d $d; or continue` in
Fish, change the `-e` check to `-d` in Bash, or use `*/.git(N/:h)` in Zsh.

Worktrees that live somewhere else (e.g. in a hidden folder inside the repo)
won't be found by the glob. `git worktree list` knows where they are, but at
that point I'd rather update them by hand.

## Existing tools

Of course, I'm not the first person to have this problem, and there are plenty
of tools that go way beyond a shell loop:

- [myrepos](https://myrepos.branchable.com/) (`mr`) - the classic. You
  register your repos once and `mr update` updates them all.
- [gitup](https://github.com/earwig/git-repo-updater) - the closest thing to
  what I'm doing here. `gitup ~/projects` fetches and fast-forwards every repo
  in the folder.
- [gita](https://github.com/nosarthur/gita) - shows the status of all your
  repos side by side and runs Git commands across them (e.g. `gita pull`).
- [mani](https://github.com/alajmo/mani) - you describe your repos in a YAML
  file and run commands or tasks across them.

## What about you?

So far a few lines of shell have been enough for me, but I'm curious how
others approach this. Do you have other interesting ideas for tackling the
problem? Do you use some of the tools above (or something else entirely)? I'd
love to hear about it in the comments!

That's all I have for you today. Keep hacking!
