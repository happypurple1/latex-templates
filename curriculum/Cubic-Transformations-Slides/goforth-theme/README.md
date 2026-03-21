# Goforth Beamer Theme

A custom LaTeX Beamer theme for Ms. Goforth at Amarillo High School, featuring the Sandies gold and black color scheme with an optional faded watermark background.

## Files Included

| File | Description |
|------|-------------|
| `beamerthemeGoforth.sty` | Main theme file |
| `beamercolorthemeGoforth.sty` | Color definitions (Sandies gold/black) |
| `beamerinnerthemeGoforth.sty` | Inner theme (blocks, lists, etc.) |
| `beamerouterthemeGoforth.sty` | Outer theme (header, footer) |
| `beamerfontthemeGoforth.sty` | Font settings |
| `sample-presentation.tex` | Example presentation |

## Installation

### Option 1: Local Installation (Same Folder)
Simply place all five `.sty` files in the same folder as your `.tex` file along with your `Amarillo-Sandies-large.png` logo.

### Option 2: System-Wide Installation (Recommended)
Install the theme files so they're available for all your presentations:

**Windows (MiKTeX):**
1. Create a folder: `C:\Users\YourName\texmf\tex\latex\goforth\`
2. Copy all `.sty` files to that folder
3. Open MiKTeX Console → Tasks → Refresh file name database

**Mac (MacTeX):**
1. Create the folder: `~/Library/texmf/tex/latex/goforth/`
2. Copy all `.sty` files to that folder
3. Run: `sudo texhash` in Terminal

**Linux (TeX Live):**
1. Create the folder: `~/texmf/tex/latex/goforth/`
2. Copy all `.sty` files to that folder
3. Run: `texhash ~/texmf`

**Overleaf:**
Upload all `.sty` files to your project alongside your `.tex` file.

## Basic Usage

```latex
\documentclass{beamer}
\usetheme{Goforth}

\title{Your Presentation Title}
\subtitle{Unit X: Topic}
\author{Ms. Goforth}
\institute{Amarillo High School}
\date{Algebra 2 \textbullet{} 2026}

\begin{document}

% Title slide with logo
\begin{goforthTitle}
\end{goforthTitle}

% Regular content slides
\begin{frame}{Slide Title}
    Your content here!
\end{frame}

% Closing slide
\begin{goforthClosing}{Go Sandies!}{Once a Sandie, Always a Sandie}
\end{goforthClosing}

\end{document}
```

## Theme Options

### Disable Watermark Globally
```latex
\usetheme[nowatermark]{Goforth}
```

### Customize Watermark
```latex
\usetheme{Goforth}
\setWatermarkOpacity{0.10}  % Default: 0.08 (higher = more visible)
\setWatermarkSize{8cm}      % Default: 6cm
\setWatermarkFile{mylogo.png}
```

### Disable Watermark for One Slide
```latex
{
\nowatermark
\begin{frame}{Clean Slide}
    No watermark on this slide only.
\end{frame}
}
```

### Change the Logo
```latex
\setGoforthLogo[1cm]{different-logo.png}  % [height]{filename}
```

## Custom Environments

### Title Slide
```latex
\begin{goforthTitle}
\end{goforthTitle}
```
Creates a black background title slide with the Sandies logo in a white circle.

### Closing Slide
```latex
\begin{goforthClosing}{Main Text}{Subtitle}
\end{goforthClosing}
```
Creates a black background closing slide with gold and white text.

## Color Names Available

You can use these colors anywhere in your presentation:

| Color Name | Hex Code | Usage |
|------------|----------|-------|
| `SandiesGold` | #CBA24A | Primary accent |
| `SandiesBlack` | #000000 | Headers, backgrounds |
| `SandiesWhite` | #FFFFFF | Text on dark backgrounds |
| `SandiesGoldLight` | #E8D5A3 | Block backgrounds |
| `SandiesGoldDark` | #9A7A38 | Alert accents |
| `SandiesGray` | #4A4A4A | Subtle text |

**Example:**
```latex
\textcolor{SandiesGold}{This text is gold!}
```

## Block Types

```latex
\begin{block}{Definition}
    Standard block - black header, light gold background
\end{block}

\begin{alertblock}{Warning!}
    Alert block - dark gold header
\end{alertblock}

\begin{exampleblock}{Example}
    Example block - gold header
\end{exampleblock}
```

## Tips for Math Teachers

1. **Pause for reveals:** Use `\pause` to reveal content step by step
2. **Align equations:** Use the `align*` environment for multi-step work
3. **Tables for anchor points:** Use `tabular` with `\renewcommand{\arraystretch}{1.4}` for readability
4. **Two columns:** Use `columns` environment for side-by-side comparisons

## Troubleshooting

**"File not found" error for .sty files:**
- Make sure all 5 `.sty` files are in the same directory as your `.tex` file
- Or install them system-wide (see Installation above)

**Logo not appearing:**
- Ensure `Amarillo-Sandies-large.png` is in the same folder as your `.tex` file
- Check the filename matches exactly (case-sensitive on Mac/Linux)

**Watermark not showing:**
- Make sure you didn't use `\usetheme[nowatermark]{Goforth}`
- Check that the logo file exists

## Questions or Issues?

This theme was custom-built for Ms. Goforth's Algebra 2 classes at Amarillo High School.

Go Sandies! 🏈
