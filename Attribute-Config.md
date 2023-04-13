### Language validation

The entered 3-letter country codes are validated with a packaged list. It also allows `OFF` for subtitles, to disable full subtitles and
only set forced tracks.

List of country codes can be found [here](https://github.com/RatzzFatzz/MKVAudioSubtitleChanger/blob/master/language-codes).

### Multiple configurations

You can enter as many configurations as you want. Keep in mind that the order of the entered configurations matters.

For this example `java -jar mkvaudiosubtitlechanger.jar -l "\\remote-server\files" -a eng:ger eng:OFF ger:OFF`, the files would be checked
in following order:

1. Audio: English, Subs: German
2. Audio: English, Subs: ignored
3. Audio: German, Subs: ignored

Forced subtitle tracks will be recognized and set nonetheless of the above order.
