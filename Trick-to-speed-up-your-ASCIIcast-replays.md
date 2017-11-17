This idea developed in my head after realizing that the *`"-w"`* (wait) parameter didn't only accept full seconds (integers), but also fractions. <sup>(For some strange reason, for a long time I had been working under the wrong assumption that *`"-w 1"`* was the shortest wait time I could set when recording or re-playing...)</sup>

The gist of it is this:

1. Record your session as usual, calling it for example *"normal.cast"*:

        asciinema rec normal.cast

1. After that, record a new session, for example *"speedy.cast"*, where you call *`"-c"`* with an *`"asciinema play"`* to replay *"normal.cast"* with an added *`"-w 0.1"`* parameter:

        asciinema rec speedy.cast -w 0.1 -c "asciinema play normal.cast"

Voila!, your newly recorded *"speedy.cast"* will replay now super-fast, with a maximum wait time of 0.1 seconds.

---

Of course, since I can apply the *`"-w 0.x"`* parameter already in all my *future recordings*, I can speed up the default replay time for them already. But what about my existing old recordings, which do replay too slowly by default? Well, this trick now allows me to generate "speedy" versions for all of them....