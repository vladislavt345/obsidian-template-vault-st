# 🧱 Smart Adaptive Columns for Obsidian

A responsive and minimalist CSS snippet for creating a multi-column layout inside Obsidian notes, with full support for `callout` blocks and embedded notes.

## ✨ Features

* 📐 **Flexible multi-column layout** — Elements inside `callout` blocks with the `multi-column` tag are evenly distributed in a row and wrap when space is limited.
* 🧱 **Nested callout block support** — You can insert any embedded notes or blocks inside the columns.
* 🎯 **Removes default styles and effects** — Removes unnecessary padding, shadows, borders, animations, and hover effects used by Obsidian.
* 📊 **Dataview / DataviewJS compatible** — Lists and interactive widgets are displayed correctly without unwanted styling.
* 🌈 **Customizable hover effect** — Optional subtle highlight on active blocks (disabled by default).
* 🧩 **Theme-friendly** — Does not enforce a color scheme and uses your current theme’s CSS variables.

## 🛠 Installation

1. Go to Obsidian Settings → **Appearance** → **CSS Snippets**.
2. Click **Open snippets folder**.
3. Copy the `smart-adaptive-columns.css` file into that folder.
4. Return to Obsidian and enable the snippet from the list.

## 🚀 Usage

Add the following `cssClass` parameter to your note’s YAML frontmatter:

```yaml
cssClass: column_style smart-adaptive-columns
```

Then create your main container:

```
> [!multi-column]
> %% Container for columns %%
> 
> > [!note]
> > ![[MySubnote1]]
> 
> > [!note]
> > ![[MySubnote2]]
```

You can use any type of callout block (`note`, `info`, `tip`, etc.) and insert either embedded notes (`![[NoteName]]`) or DataviewJS widgets inside.

## 📦 Example

```markdown
> [!multi-column]
>
> > [!note]
> > ![[MySubnote1]]
>
> > [!note]
> > ![[MySubnote2]]
>
> > [!note]
> > ![[MySubnote3]]
```

## 🔧 Additional Notes

* Callout block headers and embedded note titles are hidden for a cleaner layout.
* All animations, transitions, and hover popups are disabled for layout stability.
* Hover effects can be enabled manually by uncommenting the last CSS section.

## 📎 Compatibility

✅ Tested with:

* Obsidian Minimal theme
* Obsidian Default theme
* Themes supporting `callout`, `embed`, and `dataview` features.