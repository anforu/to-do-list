<script lang="ts">
	import type { Task } from '../types';

	export let task: Task;
	export let onMove: (id: number, category: number) => void = () => {};
	export let onDelete: (id: number) => void;
	export let onToggle: (id: number, completed: boolean) => void;

	function handleDragStart(event: DragEvent) {
		if (!event.dataTransfer || !(event.currentTarget instanceof HTMLElement)) return;
		event.dataTransfer.dropEffect = 'move';
		event.dataTransfer.setData('text/plain', event.currentTarget.id);
	}

	function handleMove(event: Event) {
		if (!(event.currentTarget instanceof HTMLSelectElement)) return;
		const category = Number(event.currentTarget.value);
		if (event.currentTarget.value !== '') onMove(task.id, category);
	}

	function handleToggle(event: Event) {
		if (!(event.currentTarget instanceof HTMLInputElement)) return;
		onToggle(task.id, event.currentTarget.checked);
	}
</script>

<li
	class:categorized-task={task.movedArray !== -1}
	class="task-row"
	id={task.id.toString()}
	draggable={true}
	on:dragstart={handleDragStart}
>
	<input
		id={`task-${task.id}`}
		class="task-checkbox"
		type="checkbox"
		checked={task.completed}
		on:change={handleToggle}
	/>
	<label class:completed={task.completed} for={`task-${task.id}`}>{task.text}</label>
	<select
		class="move-select"
		aria-label={`Move ${task.text} to a category`}
		value={task.movedArray}
		on:change={handleMove}
	>
		<option value="-1">Inbox</option>
		<option value="0">Do</option>
		<option value="1">Eliminate</option>
		<option value="2">Delegate</option>
		<option value="3">Schedule</option>
		<option value="4">Weekend</option>
	</select>
	<button
		class="delete-button"
		type="button"
		aria-label={`Delete ${task.text}`}
		on:click={() => onDelete(task.id)}>Delete</button
	>
</li>

<style>
	.task-row {
		display: flex;
		min-width: 0;
		align-items: center;
		gap: 11px;
		padding: 11px 12px;
		border: 1px solid #3a4b56;
		border-radius: 12px;
		background: #263741;
		transition: border-color 150ms ease, background 150ms ease, transform 150ms ease;
	}

	.task-row[draggable="true"] {
		cursor: grab;
	}

	.task-row[draggable="true"]:active {
		cursor: grabbing;
	}

	.task-row:hover {
		border-color: #526671;
		background: #2a3c47;
	}

	.task-row label {
		flex: 1;
		min-width: 0;
		overflow-wrap: anywhere;
		color: #edf2f5;
		font-size: 14px;
	}

	.task-row label.completed {
		color: #c5d0d7;
		text-decoration: line-through;
	}

	.task-checkbox {
		width: 20px;
		height: 20px;
		flex: 0 0 auto;
		accent-color: #8bd3c7;
		cursor: pointer;
	}

	.move-select {
		max-width: 126px;
		min-height: 40px;
		padding: 0 9px;
		border: 1px solid #445761;
		border-radius: 11px;
		background: #182832;
		color: #edf2f5;
		font: inherit;
		font-size: 14px;
		cursor: pointer;
	}

	.move-select:focus {
		border-color: #8bd3c7;
	}

	.delete-button {
		min-height: 40px;
		padding: 7px 10px;
		border: 0;
		border-radius: 8px;
		background: transparent;
		color: #c4cfd6;
		font: inherit;
		font-size: 14px;
		cursor: pointer;
	}

	.delete-button:hover {
		background: #543333;
		color: #ffb1aa;
	}

	.categorized-task {
		display: grid;
		grid-template-columns: 20px minmax(0, 1fr) auto;
		column-gap: 8px;
		row-gap: 6px;
		padding: 8px;
	}

	.categorized-task label {
		grid-column: 2;
		grid-row: 1;
		font-size: 14px;
	}

	.categorized-task .move-select {
		grid-column: 2;
		grid-row: 2;
		width: 100%;
		max-width: none;
	}

	.categorized-task .delete-button {
		grid-column: 3;
		grid-row: 2;
		padding-right: 5px;
		padding-left: 5px;
	}

	@media (max-width: 520px) {
		.task-row {
			display: grid;
			grid-template-columns: 20px minmax(0, 1fr) auto;
			column-gap: 9px;
			row-gap: 6px;
			padding: 10px;
		}

		.task-row label {
			font-size: 14px;
		}

		.move-select {
			grid-column: 2;
			grid-row: 2;
			width: 100%;
			max-width: none;
			margin: 0;
		}

		.delete-button {
			grid-column: 3;
			grid-row: 2;
			min-height: 40px;
			padding-right: 5px;
			padding-left: 5px;
		}

	}
</style>
