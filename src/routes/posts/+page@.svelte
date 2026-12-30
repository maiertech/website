<script lang="ts">
	import { ArrowUpRight, Search, X } from '@lucide/svelte';
	import { Badge, badgeVariants } from '#lib/components/ui/badge/index.js';
	import { Button } from '#lib/components/ui/button/index.js';
	import {
		Card,
		CardDescription,
		CardFooter,
		CardHeader,
		CardTitle
	} from '#lib/components/ui/card/index.js';
	import { Input } from '#lib/components/ui/input/index.js';
	import { cn } from '#lib/utils/index.js';
	import type { PageProps } from './$types';

	let { data }: PageProps = $props();

	let searchQuery = $state('');
	let selectedTagId = $state<string | null>(null);

	const dateFormatter = new Intl.DateTimeFormat('en-US', {
		dateStyle: 'medium',
		timeZone: 'UTC'
	});

	function formatDate(isoDate: string): string {
		return dateFormatter.format(new Date(isoDate));
	}

	const availableTags = $derived.by(() => {
		const tagCounts: Record<string, { id: string; label: string; count: number }> =
			Object.create(null);

		for (const post of data.posts) {
			if (!post.tags) continue;
			const seenInPost: Record<string, true> = Object.create(null);
			for (const tag of post.tags) {
				if (seenInPost[tag.id]) continue;
				seenInPost[tag.id] = true;
				const existing = tagCounts[tag.id];
				if (existing) {
					existing.count += 1;
				} else {
					tagCounts[tag.id] = { id: tag.id, label: tag.label, count: 1 };
				}
			}
		}

		return Object.values(tagCounts).toSorted(
			(a, b) => b.count - a.count || a.label.localeCompare(b.label)
		);
	});

	const normalizedQuery = $derived(searchQuery.trim().toLowerCase());
	const hasActiveFilters = $derived(normalizedQuery.length > 0 || selectedTagId !== null);

	const filteredPosts = $derived.by(() => {
		return data.posts.filter((post) => {
			if (selectedTagId !== null) {
				const hasTag = post.tags?.some((tag) => tag.id === selectedTagId) ?? false;
				if (!hasTag) return false;
			}

			if (normalizedQuery.length > 0) {
				const inTitle = post.title.toLowerCase().includes(normalizedQuery);
				const inDescription = post.description.toLowerCase().includes(normalizedQuery);
				const inTags =
					post.tags?.some(
						(tag) =>
							tag.label.toLowerCase().includes(normalizedQuery) ||
							tag.id.toLowerCase().includes(normalizedQuery)
					) ?? false;
				if (!inTitle && !inDescription && !inTags) return false;
			}

			return true;
		});
	});

	function toggleTag(tagId: string) {
		selectedTagId = selectedTagId === tagId ? null : tagId;
	}

	function resetFilters() {
		searchQuery = '';
		selectedTagId = null;
	}
</script>

<section data-shadcn class="flex flex-col gap-8">
	<header class="flex flex-col gap-3">
		<div class="flex flex-wrap items-baseline gap-3">
			<h1 class="font-sans text-3xl font-bold tracking-tight text-foreground sm:text-4xl">
				{data.seo.title}
			</h1>
			<Badge variant="secondary" class="tabular-nums">
				{#if hasActiveFilters}
					{filteredPosts.length} of {data.posts.length} posts
				{:else}
					{data.posts.length} posts
				{/if}
			</Badge>
		</div>
		<p class="max-w-2xl text-base text-muted-foreground">
			{data.seo.description}
		</p>
	</header>

	<div class="flex flex-col gap-4">
		<div class="relative max-w-md">
			<Search
				class="pointer-events-none absolute top-1/2 left-3 size-4 -translate-y-1/2 text-muted-foreground"
				aria-hidden="true"
			/>
			<Input
				type="text"
				bind:value={searchQuery}
				placeholder="Search posts by title, summary, or tag..."
				aria-label="Search posts"
				class="pr-9 pl-9"
			/>
			{#if searchQuery.length > 0}
				<Button
					variant="ghost"
					size="icon"
					onclick={() => (searchQuery = '')}
					aria-label="Clear search"
					class="absolute top-1/2 right-1 -translate-y-1/2"
				>
					<X class="size-4" />
				</Button>
			{/if}
		</div>

		{#if availableTags.length > 0}
			<div class="flex flex-wrap items-center gap-2" role="group" aria-label="Filter posts by tag">
				<Button
					variant={selectedTagId === null ? 'default' : 'outline'}
					size="sm"
					aria-pressed={selectedTagId === null}
					onclick={() => (selectedTagId = null)}
				>
					All
				</Button>
				{#each availableTags as tag (tag.id)}
					<Button
						variant={selectedTagId === tag.id ? 'default' : 'outline'}
						size="sm"
						aria-pressed={selectedTagId === tag.id}
						onclick={() => toggleTag(tag.id)}
					>
						<span>{tag.label}</span>
						<span class="tabular-nums opacity-70">{tag.count}</span>
					</Button>
				{/each}
			</div>
		{/if}
	</div>

	{#if filteredPosts.length > 0}
		<div class="grid grid-cols-1 gap-5 md:grid-cols-2">
			{#each filteredPosts as post (post.path)}
				<article class="h-full">
					<Card
						class="group relative isolate h-full justify-between transition-[border-color,box-shadow,transform] duration-200 focus-within:ring-2 focus-within:ring-ring/50 hover:-translate-y-0.5 hover:border-primary/40 hover:shadow-md"
					>
						<CardHeader>
							<div class="flex items-center justify-between gap-2">
								<time
									datetime={post.publishedDate}
									class="font-sans text-xs font-medium tracking-wide text-muted-foreground tabular-nums"
								>
									{formatDate(post.publishedDate)}
								</time>
								<ArrowUpRight
									class="size-4 shrink-0 text-muted-foreground transition-transform duration-200 group-hover:translate-x-0.5 group-hover:-translate-y-0.5 group-hover:text-primary"
									aria-hidden="true"
								/>
							</div>

							<CardTitle>
								<a
									href={post.path}
									class="text-card-foreground no-underline transition-colors group-hover:text-primary after:absolute after:inset-0 focus-visible:outline-none"
								>
									{post.title}
								</a>
							</CardTitle>

							<CardDescription class="line-clamp-3">
								{post.description}
							</CardDescription>
						</CardHeader>

						{#if post.tags && post.tags.length > 0}
							<CardFooter>
								<div class="relative z-10 flex flex-wrap gap-1.5">
									{#each post.tags as tag (tag.id)}
										<button
											type="button"
											onclick={() => toggleTag(tag.id)}
											aria-pressed={selectedTagId === tag.id}
											class={cn(
												badgeVariants({
													variant: selectedTagId === tag.id ? 'default' : 'secondary'
												}),
												'cursor-pointer hover:bg-primary hover:text-primary-foreground'
											)}
										>
											{tag.label}
										</button>
									{/each}
								</div>
							</CardFooter>
						{/if}
					</Card>
				</article>
			{/each}
		</div>
	{:else if hasActiveFilters}
		<Card class="items-center py-12 text-center">
			<CardHeader class="items-center">
				<CardTitle class="text-lg">No matching posts</CardTitle>
				<CardDescription>
					No posts matched your current search or tag filter. Try clearing the filters to browse all
					{data.posts.length} posts.
				</CardDescription>
			</CardHeader>
			<CardFooter>
				<Button variant="outline" onclick={resetFilters}>Reset filters</Button>
			</CardFooter>
		</Card>
	{:else}
		<Card class="items-center py-12 text-center">
			<CardHeader class="items-center">
				<CardTitle class="text-lg">No posts yet</CardTitle>
				<CardDescription>There are no published posts to display right now.</CardDescription>
			</CardHeader>
		</Card>
	{/if}
</section>
