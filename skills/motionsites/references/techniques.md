# Motion techniques — open-source recipes

All libraries and effects here are open source or CSS-native. MIT-licensed: lottie-web, three.js, Lenis, GSAP (Standard License, free for commercial use since April 30, 2025). Note the GSAP carve-out: the Standard License does not permit using GSAP to build a competing no-code visual animation tool.

## Looping background video

```html
<video class="bg" autoplay muted loop playsinline poster="poster.jpg">
  <source src="bg.mp4" type="video/mp4">
</video>
```

```css
.bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  z-index: -1;
}
```

Rules: muted (autoplay policy), `playsinline` for iOS, poster for load gap, pause when off-screen with IntersectionObserver. Keep the video under ~2MB for above-the-fold use; a poster image carries the design while it loads.

## Glass / blur surfaces

```css
.panel {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.16);
}
```

Fallback: provide a solid background color so content stays readable where `backdrop-filter` is unsupported or expensive. Never put long body text over a heavy blur — keep blur on short surfaces.

## Animated headlines

Reveal once on load, not looping:

```css
.headline span {
  display: inline-block;
  opacity: 0;
  transform: translateY(0.4em);
  animation: rise 0.6s ease-out forwards;
}
.headline span:nth-child(2) { animation-delay: 0.08s; }
.headline span:nth-child(3) { animation-delay: 0.16s; }

@keyframes rise {
  to { opacity: 1; transform: none; }
}

@media (prefers-reduced-motion: reduce) {
  .headline span { opacity: 1; transform: none; animation: none; }
}
```

Split text into lines or words before animating; animating every word of a long sentence causes layout shift. Keep total reveal under ~1s.

## Scroll-linked video

Scrub a video to scroll position with a scroll handler and `requestVideoFrameCallback` where available. Fallbacks: if the browser cannot seek reliably, use a static frame with a slow CSS zoom instead. Reduced motion: static frame, no scrubbing. This is the heaviest technique — one per page.

## Real 3D / WebGL

Use three.js (MIT). One focal object, slow camera drift, no auto-rotation that fights reading. Include a fallback: if WebGL is unavailable or reduced motion is on, render a static image. Check GPU cost — 3D on mobile is where cinematic pages break.

## Parallax and layered depth

```css
@media (prefers-reduced-motion: no-preference) {
  .parallax { will-change: transform; }
  @supports (animation-timeline: view()) {
    .parallax {
      animation: drift linear both;
      animation-timeline: view();
      animation-range: entry 0% exit 100%;
    }
  }
}
@keyframes drift {
  from { transform: translateY(-4%); }
  to   { transform: translateY(4%); }
}
```

Native scroll-driven animation (`animation-timeline: view()`) where supported avoids a scroll listener. Keep translation small — a few percent. Large shifts feel like jitter, not depth.

## Cursor and hover interaction

Subtle scale or translate on hover (100–200ms, ease-out). Do not make the only affordance a cursor effect — every interactive element must work by keyboard and touch. Hide custom cursors on touch devices.

## Horizontal scroll sections

Translate a track on scroll (or use a scroll-snap container for the simpler case). Provide keyboard access and a visible way to reach all content; do not trap the page scroll. On touch, prefer native scroll-snap over JS translation.

## Performance rules

- Prefer CSS transforms and opacity for animation; they can run on the compositor.
- Avoid animating layout properties (width, top, font-size) during scroll.
- One heavy effect per page; cap video and WebGL at one each.
- Set explicit dimensions on media to prevent layout shift.
- Lazy-load below-the-fold media; above-the-fold media gets a poster, not a silent autoplay.