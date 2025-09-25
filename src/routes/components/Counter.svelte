<script lang="ts">
	let { count = $bindable(0), saveValue = $bindable(() => {}) } = $props();

	const add = () => {
		count++;
	};

	const subtract = () => {
		count--;
		if (count < 0) {
			count = 0;
		}
	};
	const reset = () => {
		count = 0;
	};

	let isAtTwenty = $derived(count === 20);
	let isMultipleOfFive = $derived(count % 5 === 0 && count > 0);
	let isEven = $derived(count % 2 === 0);
	let isUnderZero = $derived(count < 0);
	let isAtZero = $derived(count === 0);

	let infoText = $derived(
		isAtZero
			? 'Ready to count!'
			: isAtTwenty
				? 'Maximum reached!'
				: isUnderZero
					? 'Ready to count!'
					: isAtZero
						? 'Ready to count!'
						: isMultipleOfFive
							? 'Multiple of 5! 🎉'
							: isEven
								? 'Even number'
								: 'Odd number'
	);
</script>

<div class="counter-container">
	<div class="counter-card">
		<h2 class="counter-title">Counter App</h2>

		<div class="counter-display">
			<span class="counter-value" class:positive={count > 0} class:zero={count === 0}>
				{count}
			</span>
		</div>

		<div class="counter-controls">
			{#if count < 20 && count >= 0}
				<button class="btn btn-add" onclick={add} aria-label="Increment">
					<span>+</span>
				</button>
			{:else}
				<div class="disabled"></div>
			{/if}

			{#if count > 0}
				<button class="btn btn-subtract" onclick={subtract} aria-label="Decrement">
					<span>−</span>
				</button>
			{:else}
				<div class="disabled"></div>
			{/if}

			<button class="btn btn-reset" onclick={reset} aria-label="Reset"> Reset </button>
		</div>

		<div class="counter-info">
			<p class="info-text">{infoText}</p>
		</div>
	</div>
</div>

<style>
	.counter-container {
		display: flex;
		justify-content: center;
		align-items: center;
		min-height: 60vh;
		padding: 1rem;
	}

	.counter-card {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		border-radius: 20px;
		padding: 2.5rem;
		box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
		text-align: center;
		max-width: 400px;
		width: 100%;
		backdrop-filter: blur(10px);
		border: 1px solid rgba(255, 255, 255, 0.2);
	}

	.counter-title {
		color: white;
		font-size: 1.8rem;
		font-weight: 700;
		margin: 0 0 2rem 0;
		text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
	}

	.counter-display {
		background: rgba(255, 255, 255, 0.15);
		border-radius: 15px;
		padding: 1.5rem;
		margin-bottom: 2rem;
		backdrop-filter: blur(10px);
		border: 1px solid rgba(255, 255, 255, 0.2);
	}

	.counter-value {
		font-size: 3.5rem;
		font-weight: 800;
		color: white;
		text-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
		transition: all 0.3s ease;
		display: block;
	}

	.counter-value.positive {
		color: #4ade80;
		transform: scale(1.05);
	}

	.counter-value.zero {
		color: #e2e8f0;
	}

	.counter-controls {
		display: flex;
		gap: 1rem;
		justify-content: center;
		flex-wrap: wrap;
		margin-bottom: 1.5rem;
	}

	.btn {
		background: rgba(255, 255, 255, 0.2);
		border: 1px solid rgba(255, 255, 255, 0.3);
		border-radius: 12px;
		padding: 0.75rem 1.5rem;
		font-size: 1.1rem;
		font-weight: 600;
		color: white;
		cursor: pointer;
		transition: all 0.3s ease;
		backdrop-filter: blur(10px);
		min-width: 80px;
		width: 80px;
		box-sizing: border-box;
	}
	.disabled {
		border: 1px solid transparent;
		border-radius: 12px;
		padding: 0.75rem 1.5rem;
		font-size: 1.1rem;
		font-weight: 600;
		min-width: 80px;
		width: 80px;
		background: transparent;
		/* Invisible mais garde la place */
		opacity: 0;
		pointer-events: none;
		box-sizing: border-box;
	}
	.btn:hover {
		transform: translateY(-2px);
		box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
		background: rgba(255, 255, 255, 0.3);
	}

	.btn:active {
		transform: translateY(0);
	}

	.btn-add {
		background: linear-gradient(135deg, #4ade80, #22c55e);
		border: none;
	}

	.btn-add:hover {
		background: linear-gradient(135deg, #22c55e, #16a34a);
	}

	.btn-subtract {
		background: linear-gradient(135deg, #f87171, #ef4444);
		border: none;
	}

	.btn-subtract:hover {
		background: linear-gradient(135deg, #ef4444, #dc2626);
	}

	.btn-reset {
		background: linear-gradient(135deg, #6b7280, #4b5563);
		border: none;
		display: flex;
		justify-content: center;
		align-items: center;
	}

	.btn-reset:hover {
		background: linear-gradient(135deg, #4b5563, #374151);
	}

	.counter-info {
		min-height: 1.5rem;
	}

	.info-text {
		color: rgba(255, 255, 255, 0.9);
		font-size: 0.9rem;
		font-weight: 500;
		margin: 0;
		opacity: 0;
		animation: fadeIn 0.5s ease forwards;
	}

	@keyframes fadeIn {
		to {
			opacity: 1;
		}
	}

	/* Responsive */
	@media (max-width: 480px) {
		.counter-card {
			padding: 2rem 1.5rem;
			margin: 1rem;
		}

		.counter-title {
			font-size: 1.5rem;
		}

		.counter-value {
			font-size: 2.8rem;
		}

		.counter-controls {
			gap: 0.75rem;
		}

		.btn {
			padding: 0.6rem 1.2rem;
			font-size: 1rem;
			min-width: 70px;
			width: 70px;
		}

		.disabled {
			padding: 0.6rem 1.2rem;
			min-width: 70px;
			width: 70px;
		}
	}

	@media (max-width: 320px) {
		.counter-controls {
			flex-direction: column;
			align-items: center;
		}

		.btn {
			width: 100%;
			max-width: 200px;
		}

		.disabled {
			width: 100%;
			max-width: 200px;
		}
	}
</style>
