---
experiment: GL-07
status: unstable
signal: acid
tags:
  - lab
  - glitch
---

# Glitch Laboratory

A note that exercises every styled element. Hover the internal links, such as [[Signal Log]] and [[Experiment 07|the seventh experiment]], and watch them break up. [This one](https://obsidian.md) is external, so it stays steady. [[Missing Specimen]] doesn't exist yet.

Body text is set in a grotesque, with **bold**, *italic*, ~~struck out~~, ==a highlight== and `inline code`. Select a few words to see the inverted marquee. In the editor the cursor is a wide block that inverts the letter under it.

## System log

The H2 has a red `//` and a broken underline that starts late.

### Return path

The H3 opens with a return arrow.

#### Outlined label

##### Small label

###### Smaller label

---

## Transmission

> Signal received at 03:14. The carrier is clean but the payload repeats every eleven frames. Something is listening back.

- First reading
- Second reading
  - Nested drift
  - Nested drift, again
- Third reading

1. Isolate the channel
2. Strip the noise floor
3. Re-run with the filter off

- [ ] Open task
- [x] Closed task
- [ ] Another open task

## Readings

| Channel | Frequency | Drift | State |
| --- | ---: | ---: | --- |
| ACID | 142.0 MHz | +0.03 | stable |
| RED | 87.5 MHz | -1.20 | corrupt |
| BLUE | 433.9 MHz | +0.00 | locked |
| VOID | 0.0 MHz | n/a | silent |

## Code

```js
// interference.js
const burst = (link) => {
  link.classList.add("glitch");
  setTimeout(() => link.classList.remove("glitch"), 450);
};
```

## Callouts

> [!note]
> A default note callout. It has a heavy left edge and a hard offset shadow.

> [!warning] Unstable
> The warning callout, in amber.

> [!bug]
> Something broke.

> [!tip]- Folded tip
> Hidden until opened.

### Lab callouts

> [!experiment] GL-07
> Something being tried.

> [!signal]
> Something received.

> [!noise]
> Something to ignore, for now.

> [!corrupt]
> Something broken.

> [!patch]
> A fix.

> [!log]
> A record.

> [!override]
> A decision made against the rules.

## Tags

#lab #glitch #signal-lost #archive
