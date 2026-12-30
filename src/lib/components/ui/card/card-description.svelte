<script lang="ts">
	import { cn, type WithElementRef } from '#lib/utils/index.js';
	import type { HTMLAttributes } from 'svelte/elements';

	let {
		ref = $bindable(null),
		class: className,
		children,
		...restProps
	}: WithElementRef<HTMLAttributes<HTMLParagraphElement>> = $props();
</script>

<p
	bind:this={ref}
	data-slot="card-description"
	class={cn('text-sm leading-relaxed text-muted-foreground', className)}
	{...restProps}
>
	{@render children?.()}
</p>
