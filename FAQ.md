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