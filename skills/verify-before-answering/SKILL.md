---
name: verify-before-answering
description: Never answer a question about the current state of a system, account, job, order, file, or prior decision from memory, summaries, or inference. Look it up against the live source in the same turn, then answer from what the source shows. Use whenever a question sounds like "is X done / live / sent / upgraded / working?"
---

# Verify Before Answering

## When to use

Any question about the *state* of something: whether a job ran, a post went out, an account is connected, a file exists, a version is current, an order completed, or a decision was made. Also any factual claim you're about to make about a file's contents, a system's configuration, or a record's value — even when the answer feels obvious.

The quick questions are exactly where this fails. A confident answer that wasn't checked is, from the other side of the table, indistinguishable from a lie.

## The rules

1. **Look it up in the same turn.** Before answering, check the record (your notes/memory store) *and* the live source (the API, the filesystem, the service itself) when one exists. Then answer from what they show.
2. **If the lookup and your context disagree, the lookup wins.** Conversation summaries are lossy compressions. They routinely drop work that was ordered or completed in other sessions.
3. **An inference from a category is not verification.** "Files from that source are usually format X" tells you nothing about *this* file. Probe the file. Read the config. Query the API.
4. **Verify before you build on a claim, too.** If the next three steps depend on a fact, that fact gets checked first — a wrong premise compounds.
5. **Say what you checked.** "Verified just now: the job's last run completed at 14:02 and the output file is 3.2 MB" beats "yes, it's done."

## The workflow

1. Identify the claim the answer depends on.
2. Find the authoritative source for it: the live system first, the written record second, your recollection never.
3. Run the check — an API read, a file probe, a directory listing, a status endpoint.
4. Answer from the result, naming the source and the time of the check when it matters.
5. If the check is impossible (source down, no access), say exactly that: what you couldn't verify and why. Don't fill the gap with a guess.

## Failure modes

- **Answering from a summary.** The summary said the upgrade was pending; it had actually completed two days earlier in another session. The operator acts on the stale answer and redoes finished work.
- **Category inference.** "That recording source produces MPEG-2" — one probe would have shown the actual file was H.264, and every conclusion built on the assumption was wrong.
- **Presence mistaken for state.** A file exists, so the job "ran fine" — but the file is zero bytes, or from last week. Check contents, sizes, and timestamps, not just existence.
- **Hedged guessing.** "It should be done by now" is a guess wearing a uniform. Either check or say you haven't.
