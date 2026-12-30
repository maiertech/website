<script lang="ts">
	import { cn, type WithElementRef } from '#lib/utils/index.js';
	import type { HTMLAttributes } from 'svelte/elements';

	let {
		ref = $bindable(null),
		class: className,
		children,
		...restProps
	}: WithElementRef<HTMLAttributes<HTMLDivElement>> = $props();
</script>

<div
	bind:this={ref}
	data-slot="card"
	class={cn(
		'flex flex-col gap-4 rounded-xl border border-border bg-card py-5 text-card-foreground shadow-xs',
		className
	)}
	{...restProps}
>
	{@render children?.()}
</div>
