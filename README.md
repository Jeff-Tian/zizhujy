# zizhujy

> My homepage made 10 years ago, ugly but cool

## Story

I made a kind of popular website once url is `http://zizhujy.com`, which got 400 UV daily and I earned some money on that. It's super cool as at that time no online function graphing tool can do what it does, even the great [https://desmos.com/calculator](https://desmos.com/calculator) can not compete it on implicit function graphing. 

But later on the [desmos](https://desmos.com/calculator) evolved so fast and can do much much better than it, so I stopped working on it, and lost the domain, too.

So later I stopped my server and moved it to app harbor (http://zizhujy.apphb.com) as it's free hosting for ASP.NET (zizhujy was made based on ASP.NET MVC).

App harbor is great, but the pain is the free plan can't scale, and it's very slow. But actually the main feature of it is totally static in pure JavaScript, so now I mirrored it and host it as a static site.

## How the mirror is built

This repo hosts only configuration. The actual site is mirrored from
<https://zizhujy.fly.dev> by the workflow in
[`.github/workflows/mirror.yml`](.github/workflows/mirror.yml), which uses
`wget -mkxKE -e robots=off --wait=1 --random-wait` and deploys to GitHub Pages
via the official `actions/deploy-pages` action.

It runs on an hourly cron that first compares a fingerprint of the live homepage
with the `source.sha256` published by the previous run, and only crawls when they
differ — the source repo never calls into this one, so no token is involved.
Trigger it manually from the Actions tab to force a refresh (the fingerprint is
ignored then).

GitHub Pages must stay enabled for the `zizhujy.js.org` custom domain: this
repo has to remain **public** (Pages on private repos needs a paid plan), or the
domain silently starts returning GitHub's "Site not found" 404.