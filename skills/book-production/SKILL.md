---
name: book-production
description: End-to-end pipeline for producing a nonfiction book as a complete digital package — primary-source research, a full-length manuscript, PDF + EPUB editions, a loudness-normalized audiobook, a free-code launch offer, and a store listing that only goes live when the whole package is verified. Use when creating a book or ebook product from scratch.
---

# Book Production

## When to use

Producing a nonfiction book (or substantial ebook) intended for sale as a digital product — especially on a fast turnaround, where the temptation is to list it the moment the manuscript exists.

## The rules

1. **Research from primary sources only.** Vendor announcements, official records, court and government documents, the subject's own statements. Secondary roundups are for finding the primaries, not for citing. Every load-bearing fact in the manuscript traces to a source you actually read.
2. **Full length, real book.** Target 40+ finished pages. A pamphlet with a book's price tag is a refund and a reputation problem.
3. **Facts are checked, not vibes.** Names, dates, numbers, and quotes are verified against the source before they're written down. Anything you cannot verify gets cut or clearly framed as reported-but-unconfirmed — never presented as fact.
4. **The package is three formats minimum.** PDF (print-faithful), EPUB (reflowable, for e-readers), and an audiobook MP3. All three are part of the product from the start, not stretch goals. (See `whole-package-shipping` — the listing waits for all of them.)
5. **Audio is mastered to spec.** Narration rendered section by section, then normalized to **−14 LUFS integrated, true peak ≤ −1 dBTP**, MP3 at 128 kbps. Measure the finished file; don't trust the render settings.
6. **The launch offer is a free code, not a free link.** A 100%-off coupon, capped (100 uses, 1 per customer, short expiry window), claimed through the store checkout — so every claim captures a customer email. (See `free-code-giveaways`.)
7. **Test the claim yourself.** After listing, place a guest order with the code and confirm every file downloads. Your own test order is labeled as a test in your records — never counted or reported as a customer sale.

## The workflow

1. **Research pass.** Gather primary sources; keep a source list with the specific facts each one supports. Note what you *couldn't* verify — it stays out.
2. **Manuscript.** Write in the author's voice, structured for the format (front matter, chapters, closing apparatus where it fits). Include the rights/disclaimer page appropriate to the genre (e.g., an unauthorized-biography disclaimer where relevant).
3. **Editions.** Build the PDF (fixed layout, correct trim size) and EPUB (validated, working table of contents) from the same manuscript source. Design a cover — original artwork or typography only, no third-party photos you don't have rights to.
4. **Audiobook.** Prepare the text for speech (spell out anything a TTS engine will mangle — brand names, URLs, abbreviations — in spoken form), render section by section, concatenate, master to −14 LUFS / ≤ −1 dBTP, encode, and verify the loudness measurement on the final MP3.
5. **Assemble the package.** Confirm every file exists, opens, and measures to spec. Upload to your file store and your shop's media library.
6. **List.** Create the product with all formats attached as downloads. Create the free code (100% off, this product only, use caps, expiry).
7. **Prove it.** Guest-claim the product with the code; download every file from the order. Only now is the book "live."
8. **Record the build.** A build-notes file with source list, file locations, product ID, code terms, and the test-order number — so any future question about this book is answered by looking, not remembering (see `verify-before-answering`).

## Failure modes

- **Listed before the audio existed.** The manuscript was done, so the product went live; the audiobook then hit a production snag and the "complete edition" sold incomplete for hours.
- **Roundup research.** Facts copied from secondary summaries included a wrong date and an inflated figure that every roundup had copied from each other. Primary sources would have caught both.
- **Unmeasured audio.** The render "used the loudness preset" but the final file measured 3 dB hot with clipped peaks — because nobody measured the output.
- **The free link.** The launch used a direct download link instead of a checkout code: dozens of downloads, zero emails captured, no customer list.
