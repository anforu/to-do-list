<script lang="ts">
	import TaskItem from './TaskItem.svelte';
	import type { Task } from '../types';

	export let title: string;
	export let icon: string;
	export let hint: string;
	export let category: number;
	export let variant: string;
	export let tasks: Task[];
	export let onMove: (id: number, category: number) => void;
	export let onDrop: (event: DragEvent, category: number) => void;
	export let onDragOver: (event: DragEvent) => void;
	export let onDelete: (id: number) => void;
	export let onToggle: (id: number, completed: boolean) => void;
</script>

<section class={`category-card ${variant}`} aria-labelledby={`category-${category}`}>
	<div class="category-heading">
		<span class="category-icon" aria-hidden="true">{icon}</span>
		<h3 id={`category-${category}`}>{title}</h3>
		<span class="category-count">{tasks.length}</span>
	</div>
	<ul
		class="drop-zone"
		role="list"
		on:drop={(event) => onDrop(event, category)}
		on:dragover={onDragOver}
	>
		{#if tasks.length === 0}<li class="drop-hint">{hint}</li>{/if}
		{#each tasks as task (task.id)}
			<TaskItem {task} {onMove} {onDelete} {onToggle} />
		{/each}
	</ul>
</section>

<style>
	.category-card {
		min-width: 0;
		padding: 17px;
		border: 1px solid #344752;
		border-top: 3px solid var(--category-color);
		border-radius: 16px;
		background:
			linear-gradient(150deg, color-mix(in srgb, var(--category-color) 7%, #1c2b36), #192731 72%);
		box-shadow: 0 9px 24px rgb(0 0 0 / 12%);
		transition: border-color 160ms ease, transform 160ms ease;
	}

	.category-card:hover {
		border-color: color-mix(in srgb, var(--category-color) 38%, #344752);
		transform: translateY(-2px);
	}

	.do-card {
		--category-color: #9eafff;
	}

	.eliminate-card {
		--category-color: #ff9a91;
	}

	.delegate-card {
		--category-color: #d3a6ef;
	}

	.schedule-card {
		--category-color: #f2c46d;
	}

	.weekend-card {
		--category-color: #7bd5bf;
	}

	.category-heading {
		display: flex;
		align-items: center;
		justify-content: flex-start;
		gap: 9px;
		margin-bottom: 14px;
	}

	.category-icon {
		display: grid;
		width: 30px;
		height: 30px;
		place-items: center;
		border-radius: 9px;
		background: color-mix(in srgb, var(--category-color) 17%, #182832);
		color: var(--category-color);
		font-size: 17px;
		font-weight: 700;
	}

	h3 {
		flex: 1;
		margin: 0;
		color: #edf2f5;
		font-size: 15px;
		font-weight: 680;
	}

	.category-count {
		display: inline-grid;
		min-width: 27px;
		height: 27px;
		place-items: center;
		padding: 0 8px;
		border-radius: 9px;
		background: #2c3d48;
		color: #d2dce2;
		font-size: 14px;
		font-weight: 700;
	}

	.drop-zone {
		display: grid;
		min-height: 120px;
		align-content: start;
		gap: 8px;
		padding: 9px;
		margin: 0;
		border: 1px dashed #485b66;
		border-radius: 11px;
		background: rgb(12 22 30 / 34%);
		list-style: none;
		transition: border-color 150ms ease, background 150ms ease;
	}

	.drop-zone:hover {
		border-color: var(--category-color);
		background: rgb(27 43 53 / 85%);
	}

	.drop-zone:focus-within {
		outline: 3px solid var(--color-focus);
		outline-offset: 3px;
	}

	.drop-hint {
		align-self: center;
		margin: auto;
		padding: 18px 4px;
		color: #c0cbd2;
		font-size: 14px;
		text-align: center;
	}

	@media (max-width: 520px) {
		.category-card {
			padding: 12px;
			border-radius: 13px;
		}

		.category-heading {
			flex-wrap: wrap;
			gap: 7px;
		}

		.category-icon {
			width: 27px;
			height: 27px;
		}

		h3 {
			font-size: 14px;
		}

		.category-count {
			min-width: 23px;
			height: 23px;
			padding: 0 6px;
			font-size: 14px;
		}

		.drop-zone {
			min-height: 100px;
			padding: 6px;
		}

		.drop-hint {
			font-size: 14px;
		}
	}
</style>
