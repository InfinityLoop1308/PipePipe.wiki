# Settings

This part includes some explanation and tips of settings.

## Video and audio

### Default format
Video: WebM has higher resolution than MPEG-4 and use more data. 3GP is not used in YouTube now.

Audio: WebM has higher quality than M4A and use more data.

Note that these settings only apply to YouTube.

### Exoplayer Settings

You don't need to modify these settings if you don't encounter playing issues.

Playback load interval size: Lower value may speed up initial loading but may cause more frequently buffering during watching.

The other 3 settings: If you are encountering a MediaCodecError (see Troubleshooting for more info), turn on some/all of them may help. 

Please note that your phone may not be able to decode the corresponding video stream at all. In such cases, enabling these settings will not be of any help—the only solution is to download the video and use an application with built-in decoding capabilities, such as VLC, to play it. This issue often occurs when accessing BiliBili because they use newer encoding formats, but if your device is relatively old, you may still encounter this issue when accessing YouTube.

### Player

Use external video player: Not recommended. Now most platform provide video and audio seperately, making it impossible to be streamed in VLC directly. If you really need, download the stream first.

## Appearance

Player notification: this setting only have effect before Android 11

List view mode: Grid is not recommended. It need more time to load and may cause memory related issues.

## Content

Default content language
- If the stream has multiple audio tracks, PipePipe will try to select your default language. If not found, the origin track will be used.
- If the stream has caption, PipePipe will add a auto-translate option to the selection menu based on your default language. *Sometimes the caption can't be translated.

Default content country: Your trending and recommendation bases on your content country.