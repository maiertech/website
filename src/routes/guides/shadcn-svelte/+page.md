---
title: shadcn-svelte
description: Understanding the basics of shadcn-svelte.
---

## Theming

Theming in shadcn-svelte has three layers. Tokens define the colors and border radius. The style
defines how components use them. The icon library defines which icons components show.

### Layer 1: Tokens

Tokens are named values that components read, such as colors and the border radius.

Colors come in pairs: a background color and the text color that goes on top of it. Examples are
`background` and `foreground`, or `primary` and `primary-foreground`. In addition to `background`
and `foreground`, you must define these pairs: `card`, `popover`, `secondary`, `muted`, `accent`,
`sidebar`, `sidebar-primary`, and `sidebar-accent`.

Some colors don't come in pairs, such as `destructive`. The `radius` token sets the border radius,
and all other radii are derived from it.

### Layer 2: Style

A style decides how components look, for example their spacing, shape, and borders. You choose one
style from a set of predefined styles.

The style is built into the components that the CLI copies into your project. To change the style
later, you copy the components into your project again.

### Layer 3: Icons

You choose the icon library that your components use.

### Recording your choices

When you run `shadcn-svelte init`, the CLI asks you a few questions. Your answers are saved in
`components.json`, which the CLI reads whenever you add a component. Here is an example:

```json
{
	"$schema": "https://shadcn-svelte.com/schema.json",
	"tailwind": {
		"css": "src/app.css",
		"baseColor": "neutral"
	},
	"aliases": {
		"components": "#lib/components",
		"utils": "#lib/utils",
		"ui": "#lib/components/ui",
		"hooks": "#lib/hooks",
		"lib": "#lib"
	},
	"typescript": true,
	"registry": "https://shadcn-svelte.com/registry",
	"style": "vega",
	"iconLibrary": "lucide",
	"menuColor": "default-translucent",
	"menuAccent": "bold"
}
```

The file records your choices for layers 1 to 3. Some of them, such as the base color, can't be
changed after init.

### Preset

A preset is a set of choices made on https://www.shadcn-svelte.com/create and encoded into a code,
e.g. `b3XnzlhzSM`. You can initialize a shadcn-svelte using a preset:

```bash
shadcn-svelte init --preset b3XnzlhzSM
```
