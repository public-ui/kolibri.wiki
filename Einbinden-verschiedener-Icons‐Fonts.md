Die CSS-Definitionen für Icon-Fonts müssen im jeweiligen Theme in der KolIcon-Komponente hinterlegt werden.

Das sieht, wie folgt aus:


```css
/* TODO */
```

Wichtig ist, dass man in der Rahmenseite (`index.html`) die Fonts auch einbindet.

In React kann es dann einfach, wie gewohnt verwendet werden.

```tsx
<div class="grid gap-6">
	<KolDetails _open _label="Description">
		In KoliBri you can use any icon font you want. You should know that you need to insert your preferred icon font CSS file into the HTML page (header,
		link). Also, you need to insert this icon font CSS information into KoliBri Icon Style. In the following examples, we have integrated the font files
		into the designer.
	</KolDetails>
	<strong>Codicon</strong>
	<div class="flex gap-2">
		<KolIcon _label="codicon house" _icons="codicon codicon-home" />
		<KolIcon _label="codicon arrow right" _icons="codicon codicon-arrow-right" />
		<KolIcon class="text-red" _label="codicon arrow right in red" _icons="codicon codicon-arrow-right" />
	</div>
	<strong>Font-Awesome (v6)</strong>
	<div class="flex gap-2">
		<KolIcon _label="font-awesome house" _icons="fa-solid fa-home" />
		<KolIcon _label="font-awesome arrow right" _icons="fa-solid fa-arrow-right" />
		<KolIcon class="text-red" _label="font-awesome arrow right in red" _icons="fa-solid fa-arrow-right" />
	</div>
	<strong>Icofont</strong>
	<div class="flex gap-2">
		<KolIcon _label="icofont house" _icons="icofont-home" />
		<KolIcon _label="icofont arrow right" _icons="icofont-arrow-right" />
		<KolIcon class="text-red" _label="icofont arrow right in red" _icons="icofont-arrow-right" />
	</div>
	<strong>Material Icons</strong>
	<div class="flex gap-2">
		<KolIcon _label="material icons house" _icons="material-icons home" />
		<KolIcon _label="material icons arrow right" _icons="material-icons east" />
		<KolIcon class="text-red" _label="material icons arrow right in red" _icons="material-icons east" />
	</div>
	<strong>Material Symbols</strong>
	<div class="flex gap-2">
		<KolIcon _label="material symbols house" _icons="material-symbols-outlined home" />
		<KolIcon _label="material symbols arrow right" _icons="material-symbols-outlined arrow_right_alt" />
		<KolIcon class="text-red" _label="material symbols arrow right in red" _icons="material-symbols-outlined arrow_right_alt" />
	</div>
	<strong>Tabler</strong>
	<div class="flex gap-2">
		<KolIcon _label="tabler" _icons="ti ti-home-2" />
		<KolIcon _label="tabler arrow right" _icons="ti ti-arrow-right" />
		<KolIcon class="text-red" _label="tabler arrow right in red" _icons="ti ti-arrow-right" />
	</div>
</div>
```