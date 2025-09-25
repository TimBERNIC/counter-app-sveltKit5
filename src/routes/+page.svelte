<script lang="ts">
	import Counter from './components/Counter.svelte';

	let count = $state<number>(0);
	let isInitialMount = $state<boolean>(true);
	let isLoaded = $state<boolean>(false);

	$effect(() => {
		if (isInitialMount) {
			isLoaded = false;
			const saved = localStorage.getItem('counter-value');
			if (saved) {
				count = parseInt(saved);
			}
			isLoaded = true;
			isInitialMount = false;
		} else {
			if (typeof window !== 'undefined') {
				localStorage.setItem('counter-value', count.toString());
			}
		}
	});
</script>

<main>
	<div class="page-header">
		<h1>SvelteKit 5 Counter App</h1>
		<p>Découvrez les runes $state, $derived et $effect</p>
	</div>

	{#if isLoaded}
		<Counter bind:count />
	{:else}
		<p class="loading">Loading...</p>
	{/if}

	<div class="shared-info">
		<p>Valeur partagée : <strong>{count}</strong></p>
	</div>
</main>

<style>
	:global(body) {
		margin: 0;
		padding: 0;
		background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
		min-height: 100vh;
		font-family:
			'Inter',
			-apple-system,
			BlinkMacSystemFont,
			'Segoe UI',
			Roboto,
			sans-serif;
	}

	main {
		min-height: 100vh;
		padding: 2rem 1rem;
	}

	.page-header {
		text-align: center;
		margin-bottom: 2rem;
		color: white;
	}

	.page-header h1 {
		font-size: 2.5rem;
		font-weight: 800;
		margin: 0 0 1rem 0;
		text-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
		background: linear-gradient(135deg, #ffffff, #e2e8f0);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.page-header p {
		font-size: 1.1rem;
		opacity: 0.9;
		margin: 0;
		font-weight: 300;
	}

	.shared-info {
		text-align: center;
		margin-top: 2rem;
		color: white;
		font-size: 1.1rem;
		opacity: 0.8;
	}

	.shared-info strong {
		color: #4ade80;
		font-weight: 700;
	}

	.loading {
		text-align: center;
		color: white;
		font-size: 1.1rem;
		opacity: 0.8;
	}

	/* Responsive */
	@media (max-width: 768px) {
		.page-header h1 {
			font-size: 2rem;
		}

		.page-header p {
			font-size: 1rem;
		}

		main {
			padding: 1rem;
		}
	}
</style>
