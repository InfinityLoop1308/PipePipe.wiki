# Troubleshooting

## Crash without any bug report

Please download [LogFox](https://f-droid.org/en/packages/com.f0x1d.logfox/), keep it running and retry. You will get a error report so that you can raise an issue with that.

# Errors

## java.lang.OutOfMemoryError

### OOM-1

<details>
<summary>Pattern</summary>
<code>Failed to allocate a .* okio\.RealBufferedSource\.read\(RealBufferedSource\.kt:39\).*okhttp3\.internal\.http2\.Http2Stream\$FramingSource\.receive\$okhttp\(Http2Stream\.kt:445\)</code>
</details>

Memory leak caused by some bad designed legacy code. See https://github.com/TeamNewPipe/NewPipe/issues/10496.
Rewriting such codes, especially the feed fetcher, is a big work and not planned at this time. It is recommended not to depend on the feeds.

## java.lang.RuntimeException

### RE-1

<details>
<summary>Pattern</summary>
<code>Dummy</code>
</details>

For debugging purpose. Ignore it.

## java.lang.IllegalArgumentException

### IAE-1

<details>
<summary>Pattern</summary>
<code>Comparison method violates its general contract!</code>
</details>

In 3.4.0 'Old First' is set as the default sorting method for bookmarked playlists but there are some bugs. The apk has been updated to a bug free version so please redownload it.

## com.google.android.exoplayer2.ExoPlaybackException

### EXO-1

<details>
<summary>Pattern</summary>
<code>MediaCodecVideoRenderer error</code>
</details>

See [this](https://github.com/InfinityLoop1308/PipePipe/issues/211#issuecomment-1925313728).