# Logical Error Audit — Annotation Components

## Summary

| Severity | Count |
|----------|-------|
| 🔴 Bug (will produce wrong behavior) | 4 |
| 🟡 Latent / Edge-case issue | 4 |
| ⚪ Minor / Style | 2 |

---

## 🔴 Bugs

### 1. Freehand `handleMouseMove` builds points from stale closure state
**File**: [AnnotationOverlay.tsx](file:///C:/Users/alass/Downloads/Code_Building/submittal-factory/src/components/PreviewWindow/AnnotationOverlay.tsx#L170-L172)

```tsx
} else if (tool === 'freehand' && activeDrawing) {
    const pts = [...(activeDrawing.points || []), p];          // ← reads activeDrawing from render closure
    setActiveDrawing(prev => prev ? { ...prev, points: pts } : null);  // ← but uses functional update
}
```

`pts` is built from the **closure-captured** `activeDrawing.points`, not `prev.points`. On fast mouse moves, React batches state updates, so `activeDrawing` can be many frames behind. The functional updater receives the *latest* state as `prev`, but `pts` was already computed from the stale snapshot. This **drops intermediate points**, causing jagged/missing segments in freehand strokes.

**Fix**: Build `pts` inside the updater:
```tsx
setActiveDrawing(prev =>
    prev ? { ...prev, points: [...(prev.points || []), p] } : null
);
```

---

### 2. `observePageNode` callback has a stale `observerRef` due to `[]` deps
**File**: [PdfViewer.tsx](file:///C:/Users/alass/Downloads/Code_Building/submittal-factory/src/components/PreviewWindow/PdfViewer.tsx#L587-L591)

```tsx
const observePageNode = React.useCallback((node: HTMLDivElement | null) => {
    if (node && observerRef.current) {
        observerRef.current.observe(node);
    }
}, []);   // ← empty deps
```

The `IntersectionObserver` is recreated in the effect on L553 every time `[numPages, item.id, isActive, onPageChange]` changes. But `observePageNode` is memoized with `[]`, so it captures the **initial** `observerRef` closure — which is fine since it reads `.current` at call time. However, the real problem is the interaction: when the observer effect re-runs and creates a new `IntersectionObserver`, `observePageNode` doesn't change (empty deps), so `LazyPage` won't re-render, and the ref callback won't re-fire. **Pages rendered before the observer re-creates will never be re-observed.** This means page tracking breaks after `item.id` or `isActive` changes if pages were already mounted.

---

### 3. Highlight annotations ignore their stored color — always rendered yellow
**File**: [AnnotationOverlay.tsx](file:///C:/Users/alass/Downloads/Code_Building/submittal-factory/src/components/PreviewWindow/AnnotationOverlay.tsx#L388-L403)

```tsx
{annotations.filter(a => a.type === 'highlight' && a.points).map(ann => (
    <polyline
        ...
        stroke="#ffe600"    // ← hardcoded yellow
```

And when creating the highlight (L192–200), no `color` property is stored. Meanwhile the `AnnotationInspector` hides the color picker when `isHighlight` is true (L115), so there's no way to pick a color *and* the annotation never stores one.

This is an **intentional design choice or a bug**, depending on intent. If highlights should be customizable (the inspector has a `fontColor` prop used for border colors of other shapes), then this is a bug — the highlight should store and render its `color`. If yellow-only is intentional, this is fine but the inspector's "close for highlight" branch is implicitly coupled to this assumption.

> [!IMPORTANT]
> If you ever add highlight color support to the inspector, the overlay will ignore it because the color is hardcoded on both the creation path and the render path.

---

### 4. Annotation page number is 1-indexed but `annotationsByPage` grouping creates a mismatch risk
**File**: [PdfViewer.tsx](file:///C:/Users/alass/Downloads/Code_Building/submittal-factory/src/components/PreviewWindow/PdfViewer.tsx#L447-L454) and [AnnotationOverlay.tsx](file:///C:/Users/alass/Downloads/Code_Building/submittal-factory/src/components/PreviewWindow/AnnotationOverlay.tsx#L197)

Annotations are created with `page: pageIndex + 1` (where `pageIndex` is 0-based), and grouped by `ann.page` in PdfViewer. The `LazyPage` passes `annotationsByPage[i + 1]` — this is **correct right now**. However, `AnnotationOverlay` receives a `pageIndex` (0-based) prop and uses `pageIndex + 1` to set the page number on new annotations. The naming inconsistency (`pageIndex` is 0-based but annotation `page` is 1-based) is a latent bug waiting to happen in any refactor.

---

## 🟡 Latent / Edge-case Issues

### 5. `contentEditable` text annotations lose React-managed content on re-render
**File**: [AnnotationOverlay.tsx](file:///C:/Users/alass/Downloads/Code_Building/submittal-factory/src/components/PreviewWindow/AnnotationOverlay.tsx#L545-L553)

```tsx
contentEditable={tool !== 'eraser'}
suppressContentEditableWarning
onBlur={(e) => onUpdate({ ...ann, content: e.currentTarget.innerText })}
>
    {ann.content}
</div>
```

The content is only saved `onBlur`. If the parent re-renders while the user is typing (e.g., another annotation is added, or state changes trigger), React will replace the DOM children with `{ann.content}` (the stale value), **erasing the user's in-progress edits**. `suppressContentEditableWarning` hides this from the console but doesn't fix the underlying problem.

---

### 6. `handleMouseUp` uses `activeDrawing` from closure for freehand but points are stale
**File**: [AnnotationOverlay.tsx](file:///C:/Users/alass/Downloads/Code_Building/submittal-factory/src/components/PreviewWindow/AnnotationOverlay.tsx#L231-L246)

Same stale-closure problem as Bug #1. When `handleMouseUp` fires, `activeDrawing` is the snapshot from the last render. If React batched the final `setActiveDrawing` from `handleMouseMove` and hasn't re-rendered yet, `activeDrawing.points` in `handleMouseUp` will be **missing the last few points**.

---

### 7. Arrow minimum-distance threshold is missing
**File**: [AnnotationOverlay.tsx](file:///C:/Users/alass/Downloads/Code_Building/submittal-factory/src/components/PreviewWindow/AnnotationOverlay.tsx#L265-L276)

For rectangles/circles, there's a `> 0.5` minimum drag threshold (L249). Arrows have no such guard. A click-without-drag creates an arrow annotation with `start === end`, which renders as a zero-length line with just an arrowhead dot. This is likely unintended.

---

### 8. `handleKeyDown` Shift+Arrow selection accumulates but never contracts
**File**: [PdfViewer.tsx](file:///C:/Users/alass/Downloads/Code_Building/submittal-factory/src/components/PreviewWindow/PdfViewer.tsx#L325-L338)

```tsx
if (e.shiftKey && lastClickedPage !== null) {
    const start = Math.min(lastClickedPage, next);
    const end = Math.max(lastClickedPage, next);
    for (let p = start; p <= end; p++) {
        nextSet.add(p);
    }
}
```

This only **adds** pages. If the user shift-navigates down then shifts back up, the pages from the previous extent remain selected. Standard Shift+Arrow selection (like in file explorers) replaces the range; this one accumulates. This is different from how `handleThumbnailClick` with Shift works — that one also accumulates, so it's at least consistent, but it doesn't match typical OS selection behavior.

---

## ⚪ Minor

### 9. `fillOpacity` when fill is off: `fillOpacity={ann.isFilled ? ... : 1}`
**File**: [AnnotationOverlay.tsx](file:///C:/Users/alass/Downloads/Code_Building/submittal-factory/src/components/PreviewWindow/AnnotationOverlay.tsx#L430)

When `isFilled` is false, `fill` is `'none'` but `fillOpacity` is set to `1`. Setting opacity on `fill="none"` is harmless but semantically misleading.

### 10. `LazyThumbnailPage` re-renders on every `isVisible` toggle even when `cachedImage` exists
**File**: [PdfViewer.tsx](file:///C:/Users/alass/Downloads/Code_Building/submittal-factory/src/components/PreviewWindow/PdfViewer.tsx#L28-L38)

The `IntersectionObserver` is skipped if `cachedImage` exists (L29), but `setIsVisible` still triggers renders when the component first mounts with `isVisible = false`. Since the `cachedImage` branch doesn't use `isVisible`, this is just a wasted render — harmless but unnecessary.
