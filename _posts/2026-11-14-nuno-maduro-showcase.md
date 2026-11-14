---
layout: post
title: "Nuno Maduro tried Phast"
date: 2026-11-14
description: Nuno Maduro made a video about Phast. Here it is, and what happened after.
---

A few days after the public beta, Nuno Maduro made a video about Phast. 
Nuno is a Staff Software Engineer @ Laravel and the creator of [Pest](https://github.com/pestphp),
[Pint](https://github.com/laravel/pint), [Pail](https://github.com/laravel/pail),
[Larastan](https://github.com/larastan), [Laravel Zero](https://github.com/laravel-zero),
[OpenAI for PHP](https://github.com/openai-php) and [PHP Insights](https://github.com/phpinsights),
so to me, personally, this was more than _just_ a big surprise (╯°□°)╯︵ ┻━┻
Thank you, Nuno!

<iframe src="https://www.youtube-nocookie.com/embed/PsB_7eUhHQo"
        title="composer in rust is 3x faster (yes really), by Nuno Maduro"
        style="width: 100%; aspect-ratio: 16 / 9; border: 0;"
        loading="lazy" allowfullscreen></iframe>

## What happened next

A lot more people tried Phast that week, and some ran into real bugs and took the time to report them.
That's just amazing! And two are already fixed for the next release:

- `barryvdh/laravel-debugbar` 4.x couldn't be resolved, because it lists itself under `replace` after its rename ([#26](https://github.com/phast-sh/phast/issues/26)).
- The same project sometimes locked and sometimes failed, depending on the order Phast read packages in ([#27](https://github.com/phast-sh/phast/issues/27)).

A few more came in that I'm looking into right now, and planning the best way to approach them:

- Scripts that clean up the AWS SDK or the Google API client crash, because Phast doesn't
  give them everything Composer does ([#21](https://github.com/phast-sh/phast/issues/21)).
- Laravel can't find its base path in tests, because Phast's class loader is missing a method
  Laravel calls.
- A package that requires another one at `self.version` fails to resolve when it comes from
  Packagist ([#22](https://github.com/phast-sh/phast/issues/22)).

Thank you to everyone who tried it and opened an issue. That's exactly what a beta needs.
If you hit something, don't hesitate to [open an issue](https://github.com/phast-sh/phast/issues). It really helps make
Phast more stable with every release.
