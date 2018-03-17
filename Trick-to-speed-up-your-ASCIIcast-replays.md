This idea developed in my head after realizing that the *`"-i"`* (idle time out) parameter didn't only accept full seconds (integers), but also fractions. <sup>(For some strange reason, for a long time I had been working under the wrong assumption that *`"-i 1"`* was the shortest wait time I could set when recording or re-playing...)</sup>

The gist of it is this:

1. Record your session as usual, calling it for example *"normal.cast"*:

        asciinema rec normal.cast

2. After that, record a new session, for example *"speedy.cast"*, where you call *`"-c"`* with an *`"asciinema play"`* to replay *"normal.cast"* with an added *`"-i 0.1"`* parameter:

        asciinema rec speedy.cast -i 0.1 -c "asciinema play normal.cast"

Voila!, your newly recorded *"speedy.cast"* will replay now super-fast, with a maximum wait time of 0.1 seconds.

**NOTE** for versions of asciinema < v2.0.0, replace `-i` option with `-w`. See this [commit](https://github.com/asciinema/asciinema/commit/ac58f27a2e758bf4cd3c5eb3d11a343b27b95dbc).

**Second idea**

Of course, since I can apply the *`"-i 0.x"`* parameter already in all my *future recordings* (using `asciinema rec -i 0.x`), I can speed up the default replay time for them already. But what about my existing old recordings, which do replay too slowly by default? Well, this trick now allows me to generate "speedy" versions for all of them....

**Third idea**

It turns out that the time limit is specified in `*.cast` file. Note the `idle_time_limit` below. I modified it and voila!

```sh
> head -n 1 /tmp/tmpdrefg8kn-ascii.cast                                                                                     
{"version": 2, "width": 160, "height": 44, "timestamp": 1521245232, "idle_time_limit": 0.2, "env": {"SHELL": "/bin/zsh", "TERM": "rxvt"}} 
```