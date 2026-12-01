# Mobile-safe IncPad layout

Start with a viewport meta tag and adapt these classes to the artifact. The outer document must fit a phone; only the rail/table/code wrapper may scroll sideways. A clipped `body` conceals lost content, so it is not a substitute for a responsive layout.

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
<main class="pad-page">
  <nav class="pad-scroll pad-tabs" aria-label="Sections">
    <ul><li><a href="#overview">Overview</a></li><li><a href="#details">Details</a></li></ul>
  </nav>
  <div class="pad-grid">
    <section id="overview">Overview</section>
    <section id="details">Details</section>
  </div>
  <div class="pad-scroll" role="region" aria-label="Comparison table" tabindex="0">
    <table class="pad-wide-table"><tr><th>Option</th><th>Tradeoff</th></tr><tr><td>A</td><td>Example</td></tr></table>
  </div>
  <pre class="pad-code"><code>Long code wraps here instead of widening the page.</code></pre>
</main>
```

```css
*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; overflow-wrap: anywhere; }
.pad-page { width: min(100%, 1080px); min-width: 0; margin-inline: auto; padding: 24px 16px; }
.pad-page > *, .pad-grid > *, .pad-flex > * { min-width: 0; }
.pad-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; }
.pad-flex { display: flex; flex-wrap: wrap; }
img, video, canvas, iframe, .mermaid svg { max-width: 100%; height: auto; }
a, code, .pad-grid > *, .pad-flex > * { overflow-wrap: anywhere; }
.pad-scroll { max-width: 100%; min-width: 0; overflow-x: auto; overscroll-behavior-x: contain; }
.pad-tabs ul { display: flex; gap: 8px; width: max-content; min-width: 100%; margin: 0; padding: 0; list-style: none; }
.pad-tabs li { flex: none; }
.pad-wide-table { width: max-content; min-width: 100%; border-collapse: collapse; }
.pad-code { max-width: 100%; white-space: pre-wrap; overflow-wrap: anywhere; }
/* If indentation must remain exact, wrap a white-space: pre block in .pad-scroll instead. */
@media (max-width: 640px) { .pad-grid { grid-template-columns: minmax(0, 1fr); } }
```

Use the same `.pad-scroll` wrapper around an intentionally wide Mermaid diagram; if legibility requires its natural size, set that diagram's SVG `max-width: none` *inside the wrapper only*. A short field/value table may instead use `width: 100%`, fixed column widths, and `overflow-wrap: anywhere` in cells. For full tables, keep the scrollable region keyboard-focusable and labeled as above. The [schema card](blocks.md#schema-cards-for-data-design) and [section nav](blocks.md#active-section-navigation) examples use the same bounded-layout principles.

## Card rows on phones: carousel or stack

Never keep card columns side by side on a phone, not even two; squeezed columns break headings mid-word and leave two or three words per line. Below 640px, every multi-column card row becomes either:

- **Stack** (default for 2-column rows and dense data cards): one full-width card per row. Always stack two-card rows, data or schema cards with key/value tables, cards a reader must compare line by line or read in order, and anything that must stay visible without swiping, such as decisions and risks.
- **Carousel** (only for rows of 3+ light peer cards, such as Assumptions / Constraints / Dependencies or option cards): one card per swipe, about 85% wide so the next card peeks in, snapping into place, with a live "1 of 3" count. It bleeds to the screen edge while the first card aligns with the content gutter.

```html
<div class="pad-cards" data-carousel role="region" aria-label="Assumptions, constraints, and dependencies" tabindex="0">
  <section class="pad-card" id="assumptions"><h3>Assumptions</h3><ul><li>One bedtime fits every night.</li></ul></section>
  <section class="pad-card" id="constraints"><h3>Constraints</h3><ul><li>Only a pre-booked alarm rings.</li></ul></section>
  <section class="pad-card" id="dependencies"><h3>Dependencies</h3><ul><li>No new permissions.</li></ul></section>
</div>
<p class="pad-cards-count" aria-live="polite" hidden></p>
```

```css
.pad-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 220px), 1fr)); gap: 16px; }
.pad-card { min-width: 0; overflow-wrap: break-word; hyphens: auto; }
.pad-cards-count { margin: 8px 0 0; text-align: center; font-size: 13px; color: #626b7a; }
@media (max-width: 640px) {
  /* Carousel: bleed past the 16px page gutter, align the first card with it, peek the next. */
  .pad-cards[data-carousel] {
    display: flex; gap: 12px; margin-inline: -16px; padding: 0 16px 4px;
    overflow-x: auto; overscroll-behavior-x: contain; scroll-snap-type: x mandatory;
    scroll-padding-inline: 16px; scrollbar-width: none;
  }
  .pad-cards[data-carousel]::-webkit-scrollbar { display: none; }
  .pad-cards[data-carousel] > .pad-card { flex: 0 0 85%; scroll-snap-align: start; }
  /* Stack: rows without data-carousel fall back to one full-width column. */
  .pad-cards:not([data-carousel]) { grid-template-columns: minmax(0, 1fr); }
}
```

```js
document.querySelectorAll('[data-carousel]').forEach((rail) => {
  const count = rail.nextElementSibling;
  const cards = [...rail.children];
  if (!count?.classList.contains('pad-cards-count') || cards.length < 2) return;
  const update = () => {
    count.hidden = rail.scrollWidth <= rail.clientWidth; // desktop grid: no count
    const left = rail.getBoundingClientRect().left;
    const index = cards.reduce((best, card, i) =>
      Math.abs(card.getBoundingClientRect().left - left) <
      Math.abs(cards[best].getBoundingClientRect().left - left) ? i : best, 0);
    count.textContent = `${index + 1} of ${cards.length} - swipe for more`;
  };
  rail.addEventListener('scroll', () => requestAnimationFrame(update), { passive: true });
  window.addEventListener('resize', update);
  update();
});
```

Drop `data-carousel` to get the stack. Keep each card's heading short enough to fit at 85% of 360px; the overflow check below treats the rail as a bounded scroller, so carousel cards past the edge are expected.

## Pre-publish overflow check

At a 390px browser viewport, open the artifact itself (inside the IncPad iframe or its direct artifact URL), wait for fonts, media, and Mermaid, then evaluate this in that document. Repeat at 360px if the layout is dense and after each revision. It reports elements beyond the viewport, excluding children intentionally contained by a bounded horizontal scroller. Investigate the first ancestor in each result, not every table cell or tab link. The decisive assertion is `pageWidth <= viewport`.

```js
(() => {
  const viewport = document.documentElement.clientWidth;
  const boundedScroller = (element) => {
    for (let parent = element.parentElement; parent; parent = parent.parentElement) {
      const rect = parent.getBoundingClientRect();
      if (rect.left >= -1 && rect.right <= viewport + 1 &&
          /^(auto|scroll)$/.test(getComputedStyle(parent).overflowX) &&
          parent.scrollWidth > parent.clientWidth) return true;
    }
    return false;
  };
  return {
    viewport,
    pageWidth: document.documentElement.scrollWidth,
    offenders: [...document.body.querySelectorAll('*')]
      .filter((element) => {
        const rect = element.getBoundingClientRect();
        return (rect.left < -1 || rect.right > viewport + 1) && !boundedScroller(element);
      })
      .slice(0, 20)
      .map((element) => ({
        tag: element.tagName.toLowerCase(),
        id: element.id,
        className: typeof element.className === 'string' ? element.className : '',
        right: Math.round(element.getBoundingClientRect().right),
      })),
  };
})()
```

If `pageWidth` exceeds `viewport`, fix the authored source before publishing. If only viewer-injected controls overflow, report that separately; author CSS cannot correct an app-owned control. This browser check is deliberately part of authoring rather than the `inc-build` CLI: the CLI has no browser dependency and static HTML inspection cannot measure loaded fonts, images, or Mermaid geometry.
