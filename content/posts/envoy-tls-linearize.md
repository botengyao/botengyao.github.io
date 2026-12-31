---
title: "A Copy That Never Stops Copying"
date: 2026-08-14T10:00:00+08:00
draft: false
tags: ["envoy", "performance", "tls", "cpp", "buffers"]
summary: "On large HTTP/1 responses, Envoy's TLS write path can copy every byte it sends. What causes it, the change that fixes it, and what end-to-end tests showed."
---

On large HTTP/1 responses, Envoy's TLS write path can copy 16 KB for every 16 KB it sends, and it keeps doing so until the write buffer empties. This is what causes it and how the fix works.

*Updated December 31 after [end-to-end tests](#end-to-end). The first version said the copying lasts for the life of a connection and affects any HTTP response. It lasts until the write buffer empties, and the fix does not help HTTP/2. The CPU numbers are also lower than the original benchmark suggested.*

| | |
| --- | --- |
| Where | `SslSocket::doWrite` |
| Cost | one 16 KB malloc + 16 KB memcpy + free, per 16 KB sent while the buffer is misaligned |
| Trigger | an HTTP/1 response with small headers in front of a body of several 16 KB slices |
| Fix | write the contiguous front slice as one short TLS record |
| Result | 1 MB responses: bytes copied **96% → 2%**, CPU **about −6%** with an allocator that behaves like tcmalloc |

## The line

```cpp
int rc = SSL_write(rawSsl(), write_buffer.linearize(bytes_to_write), bytes_to_write);
```

`SSL_write()` needs contiguous memory. Envoy's write buffer is a chain of slices. `linearize()` bridges them: if the front slice already holds enough it returns a pointer for free, otherwise it allocates a slice, copies into it, and returns that.

It reads like a fallback for an awkward case. On a large proxied HTTP/1 response it can be the steady state.

## Why it doesn't recover on its own

Two numbers matter, and they are the same number: the most Envoy hands to one `SSL_write()` is **16384** bytes, and `Slice::default_slice_size_` — the size of each slice the read path reserves — is also **16384**.

That is a reservation, not a limit. `reservation.commit()` only commits what was actually read, and other paths size a slice to whatever was written into it, so slices smaller than 16 KB are ordinary. But a body streamed from a fast upstream fills them right up, and that is the shape this section is about.

The short slice at the front is the response headers. `ConnectionImpl::write()` moves the codec's output into the connection buffer wholesale, so a few hundred bytes of headers land as their own slice ahead of the body's full-size ones. Call that size **H**.

Here is what `linearize(16384)` does to that buffer:

**While the slices behind it are full, the leftover is exactly H**, for any H. The copy takes H bytes off the front and leaves H bytes behind on the next slice, so the offset is conserved rather than worn down. The short slice in the "after" state is a *different* H bytes — the tail of slice 2, not the original headers.

Call a buffer in this shape — a short slice of H bytes sitting ahead of full-size ones — a **misaligned chain**. The point is that `linearize()` does not clear it. It reproduces it, so the writes that follow keep allocating and copying 16 KB.

Two things change the picture on real traffic:

- **Partial slices move the offset.** When a read fills only part of a slice, the leftover after the next copy is no longer H. It can grow to several KB. The chain is still misaligned, just by a different amount.
- **An empty buffer resets it.** If the client reads fast enough to drain the buffer, the next batch of body data starts on a slice boundary and needs no copy. The copying persists only while data stays queued, either within one large batch or because the client is slower than the upstream.

<figure>
<svg width="100%" viewBox="0 0 720 320" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:720px">
<title>Why the write buffer does not re-align while data is queued</title>
<desc>Step one: the buffer is a short header slice of H bytes ahead of full 16 KB slices. Step two: linearize copies H plus 16384 minus H into a fresh 16 KB slice and drains that much, which leaves the second slice holding exactly H bytes. Step three: writing and draining the fresh slice returns the buffer to the shape it had in step one, so the next write copies again.</desc>
<rect x="1" y="1" width="718" height="318" rx="10" fill="#ffffff" stroke="#d0d7de"/>
<text x="24" y="30" font-family="system-ui,sans-serif" font-size="11" font-weight="600" fill="#8C1D1D">1 — the write buffer: headers ahead of full-size body slices</text>
<rect x="24" y="40" width="58" height="30" rx="4" fill="#FDF0EF" stroke="#B22B2B"/>
<text x="53" y="60" font-family="system-ui,sans-serif" font-size="11" fill="#8C1D1D" text-anchor="middle">H</text>
<rect x="86" y="40" width="170" height="30" rx="4" fill="#f6f8fa" stroke="#57606a"/>
<text x="171" y="60" font-family="system-ui,sans-serif" font-size="11" fill="#1f2328" text-anchor="middle">16384</text>
<rect x="260" y="40" width="170" height="30" rx="4" fill="#f6f8fa" stroke="#57606a"/>
<text x="345" y="60" font-family="system-ui,sans-serif" font-size="11" fill="#1f2328" text-anchor="middle">16384</text>
<text x="440" y="60" font-family="system-ui,sans-serif" font-size="12" fill="#57606a">…</text>
<text x="464" y="56" font-family="system-ui,sans-serif" font-size="10.5" fill="#8C1D1D">H = the response headers,</text>
<text x="464" y="68" font-family="system-ui,sans-serif" font-size="10.5" fill="#8C1D1D">a few hundred bytes</text>
<line x1="24" y1="88" x2="696" y2="88" stroke="#eaeef2"/>
<text x="24" y="110" font-family="system-ui,sans-serif" font-size="11" font-weight="600" fill="#8C1D1D">2 — linearize(16384) copies H + (16384 − H) into a fresh slice, and drains that much</text>
<rect x="24" y="120" width="170" height="30" rx="4" fill="#FDF0EF" stroke="#B22B2B" stroke-dasharray="4 2"/>
<text x="109" y="140" font-family="system-ui,sans-serif" font-size="11" fill="#8C1D1D" text-anchor="middle">16384 — fresh copy</text>
<rect x="198" y="120" width="58" height="30" rx="4" fill="#FDF0EF" stroke="#B22B2B"/>
<text x="227" y="140" font-family="system-ui,sans-serif" font-size="11" fill="#8C1D1D" text-anchor="middle">H</text>
<rect x="260" y="120" width="170" height="30" rx="4" fill="#f6f8fa" stroke="#57606a"/>
<text x="345" y="140" font-family="system-ui,sans-serif" font-size="11" fill="#1f2328" text-anchor="middle">16384</text>
<text x="440" y="140" font-family="system-ui,sans-serif" font-size="12" fill="#57606a">…</text>
<path d="M227 156 L 227 168" fill="none" stroke="#B22B2B" stroke-width="1.2"/>
<text x="24" y="182" font-family="system-ui,sans-serif" font-size="10.5" font-weight="600" fill="#8C1D1D">slice 2 gave up (16384 − H) and keeps 16384 − (16384 − H) = H bytes</text>
<line x1="24" y1="196" x2="696" y2="196" stroke="#eaeef2"/>
<text x="24" y="218" font-family="system-ui,sans-serif" font-size="11" font-weight="600" fill="#8C1D1D">3 — the 16384 record is written and drained, so the fresh slice is gone</text>
<rect x="24" y="228" width="58" height="30" rx="4" fill="#FDF0EF" stroke="#B22B2B"/>
<text x="53" y="248" font-family="system-ui,sans-serif" font-size="11" fill="#8C1D1D" text-anchor="middle">H</text>
<rect x="86" y="228" width="170" height="30" rx="4" fill="#f6f8fa" stroke="#57606a"/>
<text x="171" y="248" font-family="system-ui,sans-serif" font-size="11" fill="#1f2328" text-anchor="middle">16384</text>
<rect x="260" y="228" width="170" height="30" rx="4" fill="#f6f8fa" stroke="#57606a"/>
<text x="345" y="248" font-family="system-ui,sans-serif" font-size="11" fill="#1f2328" text-anchor="middle">16384</text>
<text x="440" y="248" font-family="system-ui,sans-serif" font-size="12" fill="#57606a">…</text>
<text x="464" y="244" font-family="system-ui,sans-serif" font-size="10.5" font-weight="600" fill="#8C1D1D">identical to step 1 — but this H</text>
<text x="464" y="256" font-family="system-ui,sans-serif" font-size="10.5" font-weight="600" fill="#8C1D1D">is the tail of slice 2</text>
<path d="M668 243 C 702 243 702 55 668 55" fill="none" stroke="#B22B2B" stroke-width="1.6"/>
<path d="M674 61 L 666 54 L 674 48" fill="none" stroke="#B22B2B" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
<text x="640" y="152" font-family="system-ui,sans-serif" font-size="10.5" font-weight="600" fill="#B22B2B" text-anchor="end">repeats</text>
<text x="360" y="298" font-family="system-ui,sans-serif" font-size="11.5" font-weight="600" fill="#8C1D1D" text-anchor="middle">One 16 KB malloc + one 16 KB memcpy + one free, per 16 KB, until the buffer empties.</text>
</svg>
<figcaption><code>linearize()</code> reproduces the exact shape it was called to remove, so the next write faces the same buffer as the last one.</figcaption>
</figure>

## The fix

When a write would have to copy again right after the last one did, write just the contiguous front slice instead. That is one short TLS record. The buffer is then aligned, and the full slices that follow are written without a copy.

<figure>
<svg width="100%" viewBox="0 0 720 300" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:720px">
<title>How one short record escapes the cycle</title>
<desc>Step one: copied last write and about to copy again. Step two: write only the 200-byte front slice as a short record and drain it. Step three: the buffer now starts on a slice boundary, so the full slices that follow are contiguous and free.</desc>
<rect x="1" y="1" width="718" height="298" rx="10" fill="#ffffff" stroke="#d0d7de"/>
<text x="24" y="32" font-family="system-ui,sans-serif" font-size="11" font-weight="600" fill="#8C1D1D">1 — copied last write, about to copy again</text>
<rect x="24" y="42" width="58" height="30" rx="5" fill="#FDF0EF" stroke="#B22B2B"/>
<text x="53" y="62" font-family="system-ui,sans-serif" font-size="11" fill="#8C1D1D" text-anchor="middle">200 B</text>
<rect x="86" y="42" width="185" height="30" rx="5" fill="#f6f8fa" stroke="#57606a"/>
<text x="178" y="62" font-family="system-ui,sans-serif" font-size="11.5" fill="#1f2328" text-anchor="middle">16 KB</text>
<rect x="275" y="42" width="185" height="30" rx="5" fill="#f6f8fa" stroke="#57606a"/>
<text x="367" y="62" font-family="system-ui,sans-serif" font-size="11.5" fill="#1f2328" text-anchor="middle">16 KB</text>
<text x="474" y="62" font-family="system-ui,sans-serif" font-size="12" fill="#57606a">…</text>
<text x="24" y="106" font-family="system-ui,sans-serif" font-size="11" font-weight="600" fill="#085041">2 — write just the front slice: one short record, no copy</text>
<rect x="24" y="116" width="58" height="30" rx="5" fill="#E1F5EE" stroke="#0F6E56" stroke-width="1.6"/>
<text x="53" y="136" font-family="system-ui,sans-serif" font-size="11" font-weight="600" fill="#085041" text-anchor="middle">200 B</text>
<path d="M92 131 L 128 131" fill="none" stroke="#0F6E56" stroke-width="1.6"/>
<path d="M122 126 L 129 131 L 122 136" fill="none" stroke="#0F6E56" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
<text x="138" y="135" font-family="system-ui,sans-serif" font-size="11.5" fill="#085041">written and drained — this consumes the offset</text>
<text x="24" y="182" font-family="system-ui,sans-serif" font-size="11" font-weight="600" fill="#085041">3 — aligned</text>
<rect x="24" y="192" width="185" height="30" rx="5" fill="#E1F5EE" stroke="#0F6E56"/>
<text x="116" y="212" font-family="system-ui,sans-serif" font-size="11.5" fill="#085041" text-anchor="middle">16 KB</text>
<rect x="213" y="192" width="185" height="30" rx="5" fill="#E1F5EE" stroke="#0F6E56"/>
<text x="305" y="212" font-family="system-ui,sans-serif" font-size="11.5" fill="#085041" text-anchor="middle">16 KB</text>
<rect x="402" y="192" width="185" height="30" rx="5" fill="#E1F5EE" stroke="#0F6E56"/>
<text x="494" y="212" font-family="system-ui,sans-serif" font-size="11.5" fill="#085041" text-anchor="middle">16 KB</text>
<text x="600" y="212" font-family="system-ui,sans-serif" font-size="12" fill="#57606a">…</text>
<text x="24" y="256" font-family="system-ui,sans-serif" font-size="11.5" font-weight="600" fill="#085041">The full slices from here on are contiguous: no allocation, no memcpy.</text>
<text x="24" y="278" font-family="system-ui,sans-serif" font-size="11.5" fill="#57606a">The cost isn't avoided — it's paid once instead of on every write.</text>
</svg>
<figcaption>One short record restores alignment until the next partial slice. That is the trade the change makes.</figcaption>
</figure>

### The rule, in three cases

Each write asks for up to 16 KB. What happens depends on the buffer:

| the buffer | what it does |
| --- | --- |
| front slice already holds enough | write it directly — no copy needed |
| front slice is short, **and** the last write had to copy, **and** the slice behind it can cover the next write | write just the front slice: one short record, and the chain is aligned |
| anything else | copy into a new slice, as before |

The first case is not new — `linearize()` already returns that pointer untouched. The third is the old behaviour. Only the middle one is added:

```cpp
if (front_slice.len_ >= bytes_to_write) {
  // Already contiguous — linearize() would return this pointer without copying.
  return {front_slice.mem_, bytes_to_write, false};
}

if (avoid_repeated_linearize && linearized_last_write &&
    nextSliceCoversWrite(write_buffer, bytes_to_write)) {
  // Copied last time, about to copy again, and one short record fixes it.
  return {front_slice.mem_, front_slice.len_, false};
}

return {write_buffer.linearize(bytes_to_write), bytes_to_write, true};
```

All three conditions in the middle case are load-bearing. Dropping either of the last two breaks it in a different way.

### Why "the last write had to copy", and not a size threshold

A natural guard would be "only write the front slice directly if it is large enough to be worth a syscall". It misses the main case. A threshold asks whether the front slice is *big*; the state it needs to act on is usually one where the front slice is *small* — held at H by the full slices behind it, as shown above. The answer is no on most of the writes where the fast path would help.

An upper limit is wrong too. Partial slices can push the leftover to several KB, and one short record fixes that chain just as well.

<figure>
<svg width="100%" viewBox="0 0 720 200" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:720px">
<title>Why a size threshold misses the main case</title>
<desc>A scale of front-slice size from 0 to 16 KB. The fast path opens only above a 4 KB threshold, but with full slices behind it the front slice stays at 200 bytes, far below it, so the guard is not true.</desc>
<rect x="1" y="1" width="718" height="198" rx="10" fill="#ffffff" stroke="#d0d7de"/>
<text x="24" y="32" font-family="system-ui,sans-serif" font-size="13" font-weight="600" fill="#1f2328">Front slice size — where each path applies</text>
<rect x="60" y="60" width="150" height="30" fill="#FDF0EF" stroke="#B22B2B" stroke-width="1"/>
<rect x="210" y="60" width="450" height="30" fill="#E1F5EE" stroke="#0F6E56" stroke-width="1"/>
<text x="135" y="80" font-family="system-ui,sans-serif" font-size="11" fill="#8C1D1D" text-anchor="middle">copy path</text>
<text x="435" y="80" font-family="system-ui,sans-serif" font-size="11" fill="#085041" text-anchor="middle">fast path — write the front slice directly</text>
<line x1="210" y1="52" x2="210" y2="98" stroke="#1f2328" stroke-width="1.5"/>
<text x="210" y="114" font-family="system-ui,sans-serif" font-size="11" font-weight="600" fill="#1f2328" text-anchor="middle">4 KB threshold</text>
<text x="60" y="114" font-family="system-ui,sans-serif" font-size="11" fill="#57606a" text-anchor="middle">0</text>
<text x="660" y="114" font-family="system-ui,sans-serif" font-size="11" fill="#57606a" text-anchor="middle">16 KB</text>
<line x1="67" y1="60" x2="67" y2="150" stroke="#B22B2B" stroke-width="2"/>
<circle cx="67" cy="60" r="4" fill="#B22B2B"/>
<text x="82" y="146" font-family="system-ui,sans-serif" font-size="11.5" font-weight="600" fill="#8C1D1D">front slice with full slices behind it: stays at 200 B</text>
<text x="24" y="180" font-family="system-ui,sans-serif" font-size="11.5" fill="#57606a">The fast path opens at 4 KB. Full slices behind it hold the front slice at H, so the guard is not true.</text>
</svg>
<figcaption>A threshold tests for a large front slice. After response headers the front slice is small, and it stays small.</figcaption>
</figure>

### Why the slice behind it has to be checked

Writing the front slice only re-aligns the buffer if the slice behind it can satisfy the next write on its own:

```cpp
bool nextSliceCoversWrite(Buffer::Instance& write_buffer, uint64_t bytes_to_write) {
  const Buffer::RawSliceVector slices = write_buffer.getRawSlices(/*max_slices=*/2);
  return slices.size() == 2 && slices[1].len_ >= bytes_to_write;
}
```

Without that check, a chain of equal sub-16 KB slices goes wrong — the slice behind the front one is short too, so nothing gets aligned.

How badly depends on what 16384 leaves over. A linearize consumes whole slices until it needs part of one more, and that slice keeps `slice_size − (16384 mod slice_size)` bytes. Pick a size just above an exact divisor of 16 KB and that remainder is almost nothing: 4097 is one byte over 16384/4, so it strands **4 bytes**; 5462 is just over 16384/3 and strands **2**. Those few bytes are all the short record has to write.

These are slice sizes fed to a unit test, not constants in Envoy — a slice holds whatever its producer wrote, so any size occurs. Taking 4097 as the worst case:

<figure>
<svg width="100%" viewBox="0 0 720 322" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:720px">
<title>Why a short record achieves nothing on a chain of equal 4097-byte slices</title>
<desc>A linearize of 16 KB consumes three whole 4097-byte slices plus 4093 bytes of the fourth, leaving that slice holding 4 bytes. The short record then writes only those 4 bytes, but the slice behind it is still 4097 bytes and cannot satisfy the next 16 KB write, so the next write copies again.</desc>
<rect x="1" y="1" width="718" height="320" rx="10" fill="#ffffff" stroke="#d0d7de"/>
<text x="24" y="30" font-family="system-ui,sans-serif" font-size="11" font-weight="600" fill="#8C1D1D">1 — linearize(16 KB) takes 3 whole slices plus 4093 B of the 4th</text>
<rect x="24" y="40" width="96" height="30" rx="4" fill="#FDF0EF" stroke="#B22B2B"/>
<text x="72" y="60" font-family="system-ui,sans-serif" font-size="11" fill="#8C1D1D" text-anchor="middle">4097</text>
<rect x="123" y="40" width="96" height="30" rx="4" fill="#FDF0EF" stroke="#B22B2B"/>
<text x="171" y="60" font-family="system-ui,sans-serif" font-size="11" fill="#8C1D1D" text-anchor="middle">4097</text>
<rect x="222" y="40" width="96" height="30" rx="4" fill="#FDF0EF" stroke="#B22B2B"/>
<text x="270" y="60" font-family="system-ui,sans-serif" font-size="11" fill="#8C1D1D" text-anchor="middle">4097</text>
<rect x="321" y="40" width="89" height="30" fill="#FDF0EF" stroke="#B22B2B"/>
<text x="365" y="60" font-family="system-ui,sans-serif" font-size="10.5" fill="#8C1D1D" text-anchor="middle">4093 of it</text>
<rect x="410" y="40" width="9" height="30" fill="#ffffff" stroke="#B22B2B" stroke-width="1.5"/>
<rect x="422" y="40" width="96" height="30" rx="4" fill="#f6f8fa" stroke="#57606a"/>
<text x="470" y="60" font-family="system-ui,sans-serif" font-size="11" fill="#1f2328" text-anchor="middle">4097</text>
<text x="528" y="60" font-family="system-ui,sans-serif" font-size="12" fill="#57606a">…</text>
<path d="M414 76 L 414 92" fill="none" stroke="#B22B2B" stroke-width="1.2"/>
<text x="420" y="96" font-family="system-ui,sans-serif" font-size="10.5" font-weight="600" fill="#8C1D1D">4 B left over (not to scale)</text>
<line x1="24" y1="110" x2="696" y2="110" stroke="#eaeef2"/>
<text x="24" y="132" font-family="system-ui,sans-serif" font-size="11" font-weight="600" fill="#8C1D1D">2 — the short record writes those 4 bytes, and aligns nothing</text>
<rect x="24" y="142" width="9" height="30" fill="#FDF0EF" stroke="#B22B2B" stroke-width="1.5"/>
<rect x="38" y="142" width="96" height="30" rx="4" fill="#f6f8fa" stroke="#57606a"/>
<text x="86" y="162" font-family="system-ui,sans-serif" font-size="11" fill="#1f2328" text-anchor="middle">4097</text>
<rect x="137" y="142" width="96" height="30" rx="4" fill="#f6f8fa" stroke="#57606a"/>
<text x="185" y="162" font-family="system-ui,sans-serif" font-size="11" fill="#1f2328" text-anchor="middle">4097</text>
<rect x="236" y="142" width="96" height="30" rx="4" fill="#f6f8fa" stroke="#57606a"/>
<text x="284" y="162" font-family="system-ui,sans-serif" font-size="11" fill="#1f2328" text-anchor="middle">4097</text>
<text x="342" y="162" font-family="system-ui,sans-serif" font-size="12" fill="#57606a">…</text>
<path d="M28 178 L 28 192" fill="none" stroke="#B22B2B" stroke-width="1.2"/>
<text x="34" y="196" font-family="system-ui,sans-serif" font-size="10.5" font-weight="600" fill="#8C1D1D">a 4-byte TLS record — one syscall, ~24 B on the wire</text>
<text x="366" y="162" font-family="system-ui,sans-serif" font-size="10.5" fill="#8C1D1D">the slice behind it is 4097 — still short of 16 KB</text>
<line x1="24" y1="226" x2="696" y2="226" stroke="#eaeef2"/>
<text x="24" y="248" font-family="system-ui,sans-serif" font-size="11" font-weight="600" fill="#8C1D1D">3 — so the next write copies again, and the cycle repeats from step 1</text>
<rect x="24" y="258" width="96" height="30" rx="4" fill="#FDF0EF" stroke="#B22B2B"/>
<text x="72" y="278" font-family="system-ui,sans-serif" font-size="11" fill="#8C1D1D" text-anchor="middle">4097</text>
<rect x="123" y="258" width="96" height="30" rx="4" fill="#FDF0EF" stroke="#B22B2B"/>
<text x="171" y="278" font-family="system-ui,sans-serif" font-size="11" fill="#8C1D1D" text-anchor="middle">4097</text>
<rect x="222" y="258" width="96" height="30" rx="4" fill="#FDF0EF" stroke="#B22B2B"/>
<text x="270" y="278" font-family="system-ui,sans-serif" font-size="11" fill="#8C1D1D" text-anchor="middle">4097</text>
<text x="330" y="278" font-family="system-ui,sans-serif" font-size="12" fill="#57606a">…</text>
<text x="400" y="302" font-family="system-ui,sans-serif" font-size="11.5" font-weight="600" fill="#8C1D1D" text-anchor="middle">Bytes copied: unchanged. Records and syscalls: doubled.</text>
</svg>
<figcaption>The short record only helps if the slice behind the front one can cover the next write. Here it never can, so each copy is followed by a near-empty record that aligns nothing.</figcaption>
</figure>

Measured in that test, 64 slices of each size:

| slice size | TLS records, without the check |
| --- | --- |
| 4096 B | 16 → 25 (1.56×) |
| 4097 B | 17 → 32 (1.88×) |
| 5462 B | 22 → 42 (1.90×) |

Nearly double the records and `writev` syscalls, for identical bytes copied. A 2-byte TLS record still costs about 24 bytes on the wire and one full syscall.

4096 is in the table to show the problem is not about awkward remainders: it divides 16 KB exactly, so nothing is stranded, and the short record writes a whole 4096-byte slice instead. The slice behind it is still 4096, so the next write copies anyway. Any chain of equal sub-16 KB slices fails this way; the odd sizes just make it look worse. Real buffers take that shape when a body arrives in many small pieces, such as small HTTP/1 chunks, small HTTP/2 frames or `addBufferFragment` chains.

Large chunked responses are different. Envoy writes one chunk header per batch of body data, not per slice, so full slices still follow it and the fix works.

HTTP/2 is the case it cannot fix. Every DATA payload gets its own 9-byte frame header slice, so the buffer is `[9][16384][9][16384]…`. The slice behind the front one is usually another 9-byte header, the check fails, and nearly every write still copies.

The check also means a write that drains the whole buffer is never split in two, since it can only pass when data remains behind the front slice.

## When a write doesn't go through

If the socket is full, `SSL_write()` writes nothing and returns `SSL_ERROR_WANT_WRITE`. Envoy sends the same write again when the socket is ready.

A retry must not re-run the decision above. By then the buffer has already been linearized, so the code would see a contiguous front slice, conclude that no copy was needed, and clear `linearized_last_write`. When the retry lands and drains, the short remainder is back at the front with no history behind it — and it copies again. On a congested connection that repeats on every write, and the change never takes effect at all.

So the pending write is stored and replayed unchanged: same pointer, same length, and the same record of whether it came from a copy. BoringSSL requires the identical pointer in any case, since Envoy does not set `SSL_MODE_ACCEPT_MOVING_WRITE_BUFFER`.

One ordering detail: that pending write is cleared *before* `write_buffer.drain()`, not after. `drain()` can run callbacks that re-enter `doWrite()`, and a nested call must not find a write still pending that has already been sent.

## Results

### Microbenchmark

This benchmark feeds a misaligned chain straight to `SSL_write()`, with no HTTP or proxying around it. Eight alternating paired runs — baseline, fixed, baseline, fixed — so machine interference lands on both arms:

<figure>
<svg width="100%" viewBox="0 0 720 290" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:720px">
<title>Per-pair CPU change, misaligned buffer versus aligned control</title>
<desc>On the misaligned buffer all eight paired runs are faster, ranging from 8.2 to 12.6 percent, with a median of 10.3 percent. On the aligned control the eight pairs scatter above and below zero with a median of 0.2 percent, showing no consistent effect.</desc>
<rect x="1" y="1" width="718" height="288" rx="10" fill="#ffffff" stroke="#d0d7de"/>
<text x="50" y="28" font-family="system-ui,sans-serif" font-size="12" font-weight="600" fill="#085041">Misaligned buffer</text>
<text x="386" y="28" font-family="system-ui,sans-serif" font-size="12" font-weight="600" fill="#57606a">Aligned buffer (control)</text>
<line x1="44" y1="130" x2="690" y2="130" stroke="#eaeef2"/>
<line x1="44" y1="170" x2="690" y2="170" stroke="#eaeef2"/>
<text x="36" y="94" font-family="system-ui,sans-serif" font-size="10" fill="#57606a" text-anchor="end">0%</text>
<text x="36" y="134" font-family="system-ui,sans-serif" font-size="10" fill="#57606a" text-anchor="end">−5</text>
<text x="36" y="174" font-family="system-ui,sans-serif" font-size="10" fill="#57606a" text-anchor="end">−10</text>
<text x="14" y="212" font-family="system-ui,sans-serif" font-size="10" fill="#57606a">faster ↓</text>
<rect x="50" y="90" width="22" height="71.2" rx="3" fill="#0F6E56"/>
<rect x="86" y="90" width="22" height="80" rx="3" fill="#0F6E56"/>
<rect x="122" y="90" width="22" height="98.4" rx="3" fill="#0F6E56"/>
<rect x="158" y="90" width="22" height="92.8" rx="3" fill="#0F6E56"/>
<rect x="194" y="90" width="22" height="100.8" rx="3" fill="#0F6E56"/>
<rect x="230" y="90" width="22" height="84" rx="3" fill="#0F6E56"/>
<rect x="266" y="90" width="22" height="65.6" rx="3" fill="#0F6E56"/>
<rect x="302" y="90" width="22" height="72" rx="3" fill="#0F6E56"/>
<text x="205" y="205" font-family="system-ui,sans-serif" font-size="10" font-weight="600" fill="#085041" text-anchor="middle">−12.6</text>
<line x1="44" y1="172.4" x2="344" y2="172.4" stroke="#085041" stroke-width="1.2" stroke-dasharray="4 3"/>
<line x1="367" y1="20" x2="367" y2="222" stroke="#eaeef2"/>
<rect x="386" y="90" width="22" height="28" rx="3" fill="#0F6E56"/>
<rect x="422" y="89" width="22" height="2" fill="#8c959f"/>
<rect x="458" y="86.8" width="22" height="3.2" rx="3" fill="#B22B2B"/>
<rect x="494" y="77.2" width="22" height="12.8" rx="3" fill="#B22B2B"/>
<rect x="530" y="67.6" width="22" height="22.4" rx="3" fill="#B22B2B"/>
<rect x="566" y="90" width="22" height="21.6" rx="3" fill="#0F6E56"/>
<rect x="602" y="83.6" width="22" height="6.4" rx="3" fill="#B22B2B"/>
<rect x="638" y="90" width="22" height="6.4" rx="3" fill="#0F6E56"/>
<line x1="380" y1="88.4" x2="690" y2="88.4" stroke="#57606a" stroke-width="1.2" stroke-dasharray="4 3"/>
<line x1="44" y1="90" x2="690" y2="90" stroke="#57606a" stroke-width="1.2"/>
<text x="50" y="248" font-family="system-ui,sans-serif" font-size="11.5" font-weight="600" fill="#085041">median −10.3%  ·  8 of 8 pairs faster</text>
<text x="50" y="266" font-family="system-ui,sans-serif" font-size="11" fill="#57606a">one direction, every time</text>
<text x="386" y="248" font-family="system-ui,sans-serif" font-size="11.5" font-weight="600" fill="#57606a">median +0.2%  ·  3 faster, 4 slower, 1 flat</text>
<text x="386" y="266" font-family="system-ui,sans-serif" font-size="11" fill="#57606a">no consistent direction — as intended</text>
<text x="50" y="284" font-family="system-ui,sans-serif" font-size="10" fill="#8c959f">dashed line = median</text>
</svg>
<figcaption>Each bar is one baseline-versus-fixed pair. The control panel is the point: where the buffer is not misaligned, the change does nothing.</figcaption>
</figure>

| buffer | median | spread |
| --- | --- | --- |
| misaligned | **−10.3%** | 8 of 8 pairs faster, −8.2% to −12.6% |
| aligned (control) | +0.2% | signs mixed — no regression |

The copy counter is deterministic: **10 copies per iteration → 1**. The timing is not the number to expect in production. It is from macOS, whose allocator makes freeing a 16 KB block expensive, and the end-to-end runs below show how much that matters.

### End to end

I then ran an optimized Envoy as a TLS proxy over real sockets on loopback, with the fix off and on. The first question was whether it is safe. Response and upload bodies were compared byte for byte over HTTP/1, HTTP/2 and plain TCP proxying, on TLS 1.2 and 1.3, with slow readers that force retries and clients that disconnect mid-response. There was no corruption and no crash.

The second was how much copying it removes. This is the share of bytes sent that went through a copy:

| traffic | fix off | fix on |
| --- | --- | --- |
| HTTP/1, 64 KB | 99.6% | 24.9% |
| HTTP/1, 256 KB | 99.6% | 6.3% |
| HTTP/1, 1 MB | 96.4% | 1.7% |
| HTTP/1 chunked, 100 MB | 100% | 7.8% |
| HTTP/1, 20 MB, clients slower than the upstream | 96.9% | 0.2% |
| HTTP/1, 100 MB, fast clients | 1.0% | 0.0% |
| HTTP/1, 1 MB, 32 KB connection buffer limit | 3.1% | 1.6% |
| HTTP/2, 100 MB | 99.9% | 99.7% |

The fast 100 MB download barely copies even without the fix, because the client keeps emptying the buffer. A small `per_connection_buffer_limit_bytes` has a similar effect on the 1 MB response: little data is ever queued, so there is little to save.

The third was CPU. These are medians of paired runs in randomized order, in cycles per byte, for the whole Envoy process. I ran them with the macOS allocator, and again with a small shim that keeps freed 16 KB blocks for reuse, as tcmalloc does:

| traffic | macOS allocator | tcmalloc-like shim |
| --- | --- | --- |
| HTTP/1, 64 KB | −2.7% (within noise) | no clear change |
| HTTP/1, 256 KB | −9.2% | −3.2% |
| HTTP/1, 1 MB | −14.2% | −6.0% |
| HTTP/1 chunked, 100 MB | −15.1% | −5.2% |
| HTTP/1, 20 MB, slow clients | −20.6% | −6.8% (6 noisy pairs) |
| HTTP/2, 100 MB | no change | no change |

More than half of the macOS gain comes from the allocator, which hands each freed 16 KB block back to the kernel. The right-hand column is closer to what a tcmalloc build should see.

The fix also has a cost. A 64 KB response takes about 20% more TLS records, with no clear CPU gain in return.

All of this is macOS over loopback, and the shim is not tcmalloc itself. I have not measured Linux yet, where syscalls cost a different amount.

## Rollout

Guarded by `envoy.reloadable_features.tls_avoid_repeated_linearize`, default on. The flag is read when a TLS connection is created, so disabling it applies to new connections rather than to connections already open.
