<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<a href="/docs/a">Page A</a>
<a href="/docs/b">Page B</a>
{@render children?.()}
