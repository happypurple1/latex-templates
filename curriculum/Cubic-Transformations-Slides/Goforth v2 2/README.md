# Goforth Beamer Theme v2

### *"Old Lady Teaching the Unwilling" Edition*

A fun, approachable LaTeX Beamer theme for Ms. Goforth at Amarillo High School. Keeps the Sandies gold & black school spirit, but trades the institutional vibe for graph paper and personality.

---

## What's Different?

| Old Theme | New Theme |
|-----------|-----------|
| Formal corporate look | Graph paper notebook feel |
| Heavy header/footer | Just "Ms. G" and page number |
| Faded watermark | Clean grid background |
| Standard blocks | Fun callout boxes with icons |
| Serious | Still professional, but *you* |

---

## Quick Start

```latex
\documentclass{beamer}
\usetheme{Goforth}

\title{Your Topic}
\author{Ms. Goforth}
\institute{Amarillo High School}
\date{Algebra 2 \textbullet{} 2026}

\begin{document}

\begin{goforthTitle}
\end{goforthTitle}

\begin{frame}{Let's Learn Math}
    Your content here!
\end{frame}

\begin{goforthClosing}{Go Sandies!}{Once a Sandie, Always a Sandie}
\end{goforthClosing}

\end{document}
```

---

## The Fun Stuff: Callout Boxes

These are the star of the show. Each one has an icon and its own personality:

### 💡 Pro Tip
For helpful hints and shortcuts.
```latex
\begin{protip}
    The center point is always at $(h, k)$ --- find it first!
\end{protip}
```

### ⚠️ Watch Out!
For common mistakes and gotchas.
```latex
\begin{watchout}
    Horizontal transformations work backwards!
\end{watchout}
```

### 🔑 Key Idea
For main concepts and formulas.
```latex
\begin{keyidea}
    $(x, y) \rightarrow \left(\frac{x}{b} + h, ay + k\right)$
\end{keyidea}
```

### 🧠 Remember
For stuff they need to memorize.
```latex
\begin{remember}
    The five anchor points for $y = x^3$ are...
\end{remember}
```

### 💬 Think About It
For reflection questions and discovery.
```latex
\begin{thinkaboutit}
    Why does multiplying by 2 make the graph skinnier?
\end{thinkaboutit}
```

### ✏️ You Try!
For practice problems.
```latex
\begin{youtry}
    Transform $f(x) = 3(x-2)^3 + 1$ using the anchor points.
\end{youtry}
```

### 🏆 Challenge
For extension problems and early finishers.
```latex
\begin{challenge}
    Can you write a function that passes through $(0, 5)$ and $(1, 13)$?
\end{challenge}
```

### Custom Titles
All boxes accept an optional custom title:
```latex
\begin{protip}[Ms. G's Secret]
    This trick will save you so much time...
\end{protip}

\begin{challenge}[Bonus Points]
    Solve this and I'll be impressed.
\end{challenge}
```

---

## The Graph Paper Background

The subtle gold grid gives it that "we're doing math" notebook feel without being distracting.

**Turn it off globally:**
```latex
\usetheme[nographpaper]{Goforth}
```

**Turn it off for one slide:**
```latex
{
\nographpaper
\begin{frame}{Clean Slide}
    No grid here.
\end{frame}
}
```

---

## Frame Subtitles

Add context with the `//` style subtitle:

```latex
\begin{frame}{Example 1 // Transform the Points}
```

This shows up as: **Example 1** // *Transform the Points*

Great for multi-part examples!

---

## Colors Available

Still rocking the Sandies colors:

| Color | Use It |
|-------|--------|
| `SandiesGold` | `\textcolor{SandiesGold}{gold text}` |
| `SandiesBlack` | Main text color |
| `SandiesGoldLight` | Box backgrounds |
| `SandiesGoldDark` | Accents |
| `SandiesGray` | Subtle text |

---

## Installation

### Overleaf
Upload all 5 `.sty` files plus your logo to your project. Done!

### Local (Same Folder)
Put the `.sty` files in the same folder as your `.tex` file.

### System-Wide
See the original README for MiKTeX/MacTeX/TeX Live paths.

---

## Files in This Package

```
goforth-theme-v2/
├── beamerthemeGoforth.sty      ← Main theme + callout boxes
├── beamercolorthemeGoforth.sty ← Sandies colors
├── beamerinnerthemeGoforth.sty ← Bullets and blocks
├── beamerouterthemeGoforth.sty ← Header/footer
├── beamerfontthemeGoforth.sty  ← Font settings
├── sample-presentation.tex     ← See it in action!
├── Amarillo-Sandies-large.png  ← Logo for title slide
└── README.md                   ← You're reading it!
```

---

## Required Packages

The theme needs these (most TeX installations have them):
- `tikz`
- `graphicx`  
- `fontawesome5` (for the icons)
- `tcolorbox`

If you get errors about missing packages, install them via your TeX package manager.

---

## Tips for the Unwilling

1. **Start with a hook.** Put a `\begin{thinkaboutit}` on your second slide.

2. **Break up the monotony.** Alternate between content slides and `\begin{youtry}` practice.

3. **Celebrate the nerds.** Drop a `\begin{challenge}` for your kids who finish early.

4. **Keep it moving.** Use `\pause` to reveal content — teenagers have the attention span of goldfish.

5. **The footer says "Ms. G"** because you're not a corporation, you're their teacher.

---

## Go Sandies! 🏈

*Made with ❤️ for an engineering nerd teaching Algebra 2*
