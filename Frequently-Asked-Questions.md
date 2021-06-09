## 1. How to download a media using custom options.

The options fields can be used to enter the full options list to be sent to youtube-dl with only one requirement of the format code being the first entry on the list, for example:-

1. If you want to download an audio file with best audio then enter ```bestaudio``` in the option field.
2. If you want to download an audio file with best audio and convert it to mp3 for example then enter ```bestaudio -x --audio-format mp3``` in the option fields.

Please refer to youtube-dl for all of its available options.

## 2. How to add custom commands to preset list.

For easy access, you can add your own custom commands to the preset list by going to ```configure tab``` and then ```preset options``` tab. Options are comma separated and written in a format of: ```$UINAME($FORMAT_CODE $REST_OF_YOUTUBE-DL-OPTIONS)```,for example, if you want to add custom commands from the above FAQ entry, then add the following entries to make them show up in the preset option menu.
```
1. BestAudio(bestaudio)
2. BestAudio-mp3(bestaudio -x --audio-format mp3)
```
This app does not assume its downloading media file from youtube and youtube media files do not get preferential treatment, it works equally to all websites that are supported by youtube-dl.

## 3. How to make downloaded media not have weird text in the file name.

By default, youtube-dl and its forks create files that are in ```title-id.extension``` format and
what you seem to not want is the id part and you can remove it by doing the following:-

1. Go to "Configure" tab.
2. Go to "Engines's Default Options" tab.
3. Select the engine's name you want to change its options.
4. In the default download options' text field, add ```-o %(title)s.%(ext)s```.

Be aware that the id part is useful and removing it may cause problems as discussed [here](https://github.com/ytdl-org/youtube-dl/issues/4331).