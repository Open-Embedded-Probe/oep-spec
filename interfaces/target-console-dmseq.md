# OEP console mechanism dmseq

[日本語](target-console-dmseq.ja.md) - until the OEP v1 freeze the Japanese text is authoritative.

Status: **normative** (v1). For the freeze state and the language and compatibility policy, see [Versions and stability](../docs/versioning.md). This document specifies the framing of the mechanism `dmseq` of `oep.target.console` ([Console](oep-if-console.md) §3).

dmseq gives both directions a 1 bit sequence number and a CRC-8, and distinguishes a frame read again during synchronization from a new frame.
The target only looks at the mailbox and never stops to wait for an answer. It decides whether a host is there from the time since the last answer,
discards what is written while no host is there, and tells of it with D in the next data frame.
The target-side rules of this document are requirements on target firmware that adopts dmseq.
They do not require target firmware or constant polling of all OEP probes/hosts. The limits on target restart and loss of the synchronization state are as below.

## Carrier and ownership

DATA0 and DATA1 of the debug module are used ([Console](oep-if-console.md) §3).

- The target writes a new frame when bit7 is 0, and until the answer comes only writes the same frame again.
  If bit7 is 1 but the word differs from its own, the target writes its frame again immediately, to avoid waiting on each other over an invalid word (target rule 0).
- begin() is the initialization of synchronization, and MAY set DATA0 to 0 regardless of the alternation above. It then puts out frames with SYN.
- The host answers only valid target frames with bit7 = 1. It reads DATA1 before writing DATA0, so that the peer does not get to overwrite a new DATA1 first.

## Target frame (target → host)

    DATA0 byte0  status   bit7 T=1  bit6 D  bit5 S  bit4 A  bit3 SYN  bits2..0 N
    DATA0 byte1..3        payload 0..2
    DATA1 byte0..3        payload 3..6
    CRC-8 right after the payload (byte 1+N). N = 0..6.

- A frame with N <= 2 fits in DATA0; the target does not write DATA1, and the host does not read it.
- The target writes DATA1 (when used) before DATA0.
- **S**: the sequence number of this frame. It flips when acked.
- **A**: the number (H) of the host payload the target last received.
- **SYN**: 1 in all frames from begin() until the first valid answer is received.
- **D**: the target discarded bytes to send after the previous data frame got through (see "Whether a host is there"). It is 1 in the first
  data frame (N > 0) put out after the discard, and back to 0 once that frame got through. It is 0 in an empty frame. A frame put out again keeps
  the value it was put out with.
- **N = 0** is an empty frame (placed when there is nothing to send; it prompts the host to answer and is a chance to receive input). An empty
  frame also has a number and receives an answer.
- **Byte order**: byte k (k = 0 to 3) of DATA0 is bits 8k to 8k+7 of the register (byte0 is the lowest byte). Byte k of DATA1 is bits 8k to 8k+7 of DATA1
  and carries payload byte 3+k. Example: an empty SYN frame with S = 0, A = 1 has byte0 0x98 and CRC 0x32, so DATA0 = 0x00003298.
  A host answer with K = 0, H = 0, M = 0 is DATA0 = 0x0000F300.
- **At begin()** the target MAY write 0 to DATA0, and then puts out an empty frame with SYN set. S and A MAY start from any value.
  The host resynchronizes on SYN (host rule 3).

## Host answer (host → target)

    DATA0 byte0  status   bit7 0  bit6 0  bit5 K  bit4 H  bit3 0  bits2..0 M
    DATA0 byte1..3        payload, followed right after (byte 1+M) by CRC-8. M = 0..2.

- **K**: S of the frame being answered.
- **H**: the number of this payload. It has no meaning when M = 0.

## CRC-8

poly 0x07, init 0xFF, no reflection, no final XOR. It covers byte0 through the end of the payload, 1+N bytes in total (target→host) or 1+M bytes (host→target), and the CRC is placed right after the payload.

Any computation method may be used (it conforms if it gives the same value).
Check values: the 9 ASCII bytes "123456789" → 0xFB. The 1 byte 0x00 → 0xF3.

## Host state

- `synced`: one or more frames were accepted in this synchronization state.
- `last_s`: S of the last accepted frame.
- `last_syn`: the last accepted frame had SYN.
- `h`, `pending`: the number and contents of the host payload not yet known to have arrived.

The synchronization state starts unsynchronized. **A host that reset the target initializes the synchronization state** (discards all of the state above).
This is a state separate from the session_id/lock of the OEP core.
For OEP probes, see [Wires and debug](oep-if-debug.md) §4.6.

## Host rules (on reading a word with bit 7 set to 1)

Order of one poll: read DATA0 and check bit7 and N. If bit7 is 1 and 3 ≤ N ≤ 6, read DATA1 and check the CRC.
The answer is written after that (once answered, the target MAY put out the next frame and overwrite DATA1).

1. If **invalid**, do not answer, and read again at the next poll. Invalid means N > 6 or a CRC mismatch. Look at N before finding the position of the CRC
   (with N = 7, byte 1+N does not exist, and the all-ones word `0xffffffff` that attach can leave behind is exactly N = 7).
   The target puts out the frame again by rule 0.
2. **Duplicate**: if synced and S == `last_s` and (SYN is 0, or `last_syn`), discard the payload and answer as in 5.
   (A SYN frame put out again is also a duplicate, like any other.)
3. **Resynchronization**: if unsynchronized, or SYN is 1 and it is not a duplicate by 2, `last_s` := not S (so that this frame counts as new),
   `h` := not A, discard `pending`, and `synced` := true.
   **After 3, go on to 4 directly** (it is not a separate branch). If the target restarts right after the host accepted a SYN frame
   and happens to use the same S, that one frame is lost. 1 bit cannot tell them apart, so a host that reset the target initializes the synchronization state.
4. **Accept**: if S != `last_s`, pass on the payload, `last_s` := S, `last_syn` := SYN.
5. If there is `pending` and A == `h`, it has arrived: `h` := not `h`, empty `pending`.
   If `pending` is empty, put in the next up to 2 bytes to send (on an OEP probe, from the head of the send queue, [Console](oep-if-console.md) §2). Answer with K = S, H = `h`, M = len(`pending`) and the CRC.

The conditions under which an OEP probe notifies these observations as marks of the stream are defined in [Console §2](oep-if-console.md#2-stream-rules).
A frame with D is also judged as duplicate/accepted like a normal frame, and D is not a reason for resynchronization. If D is 1 in an accepted
frame, the output is broken before its payload (the host treats it as a line break).

**Host requirements.** While the stream (the console's session) is open, the host keeps the interval of answering valid frames well below the
time by which the target decides whether a host is there (100 ms). When it closes the stream, it stops answering at once (once the answers
stop, the target decides in 100 ms that no host is there and discards writes without waiting). What the target discarded while answers broke
off, such as during a long debug operation, shows as D.

## Target rules

**No waiting.** The target only looks at the mailbox and never stops to wait for an answer. It reads DATA0 on every call that writes or reads,
and on a round at an interval it chooses (an interrupt, for example); each time it reads once and decides.

**A frame always placed.** The target always has a frame placed: a data frame when there is something to send, else an empty frame.

On reading DATA0:

0. **If bit 7 is 1 and the word differs from the one it placed** (such as `0xffffffff` left by attach), place the same frame again. A word with
   bit 7 = 1 is the host's turn, so if it is left alone, an unsynchronized host does not answer it as an invalid word, the target reads it as
   "still my frame", and both stop. How often it places it again is the target's choice.

On reading bit 7 = 0:

**A 0 word is not an answer.** When DATA0 reads as 0 (what attach leaves, while the debug module is disabled, and so on), place the same frame
again. 0 is not handled by rule 1. For other words with bit 7 = 0:

1. If invalid (M > 2 or a CRC mismatch; look at M before finding the position of the CRC), or K != S, place the same frame again
   (the host treats it as a duplicate).
   bit3 and bit6 are ignored on the receiving side. However, the CRC is computed over the whole received byte0, including those bits.
2. Otherwise it is an ack: flip S; SYN is 0 from then on. If M > 0, H differs from the last H received, and there is room,
   take the payload and set the last H received := H. If there is no room, do not take it (the host sends it again).
3. Place the next frame: a data frame if there is something to send, else an empty frame.

## Whether a host is there

The target decides whether a host is there from the time since it last received a valid answer (the ack of rule 2).

- **There**: less than 100 ms since the last valid answer.
- **Not known**: after begin(), or after the target itself was away (a sleep, a halt and so on: more than 100 ms without looking at DATA0).
  It lasts until a valid answer is received or 1 s has passed since then.
- **Not there**: 100 ms or more since the last valid answer, or 1 s passed while not known.

Right after a start, or right after the target is back, a host takes time to answer (while a probe brings the wire back, for example). Not
known is there so that what is written meanwhile is not lost.

- What is written **while not known** goes into the send buffer without waiting. What does not fit is discarded (D set). When it becomes not
  there, what is left in the buffer is discarded (D set).
- What is written **while no host is there** is discarded without waiting. After a discard, the next data frame put out has D set.
- What is written **while a host is there** goes into the send buffer. When the buffer is full, the target MAY wait until the host answers and
  makes room (it goes at the host's pace, like a UART's sending). If the host goes away while it waits, it stops waiting and discards the rest
  (D set). The 100 ms of this wait is measured in a way that advances even while interrupts are disabled (so that the wait always ends).

As it never stops to wait for an answer, all a target pays while no host is there is one read of DATA0 per write.

**A host that comes later.** A host that attached later receives from the frame placed when it answers it. Writes from before, while no host
was there, were discarded, which shows as D in the first data frame after them.

- The write-back after abstract commands that use DATA0 / DATA1 is in [Wires and debug](oep-if-debug.md) §4.
