<script lang="ts">
	import type { Snippet } from 'svelte';

	interface Props {
		title?: Snippet;
		// Off, the header scrolls away with the page instead of staying on top.
		floating?: boolean;
		nav?: Snippet;
		children?: Snippet;
		footer?: Snippet;
	}

	let { title, floating = true, nav, children, footer }: Props = $props();
</script>

<header class:still={!floating}>
	<a href="/">
		{@render title?.()}
	</a>
</header>

{@render nav?.()}

<div class="content">{@render children?.()}</div>

{@render footer?.()}

<style>
	header.still {
		position: static;
	}

	.content {
		display: flex;
		flex-direction: column;
		align-items: center;
		align-content: center;
		justify-content: center;
		flex-wrap: wrap;

		padding: 1em;
		gap: 1em;
	}
</style>
