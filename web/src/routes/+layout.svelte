<script lang="ts">
	import '../app.css';

	let { children } = $props();
</script>

<svelte:head>
	<title>brevia</title>
</svelte:head>

<div class="min-h-screen">
	<header class="site-header">
		<div class="mx-auto max-w-6xl px-4">
			<a href="/" class="site-title">brevia</a>
		</div>
	</header>
	<main class="mx-auto max-w-6xl px-4 py-8">
		{@render children()}
	</main>
</div>

<style>
	.site-header {
		border-bottom: 1px solid var(--lav-color-border);
		padding-top: 1rem;
		padding-bottom: 1rem;
	}

	.site-title {
		color: var(--lav-color-text);
		font-size: var(--font-size-20);
		font-weight: bold;
		text-decoration: none;
	}

	.site-title:hover {
		text-decoration: underline;
	}
</style>
