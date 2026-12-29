<script lang="ts">
	import { onMount } from 'svelte';
	import CategoryColumn from '#lib/components/CategoryColumn.svelte';
	import AboutProject from '#lib/components/AboutProject.svelte';
	import ContactSection from '#lib/components/ContactSection.svelte';
	import SiteFooter from '#lib/components/SiteFooter.svelte';
	import TaskItem from '#lib/components/TaskItem.svelte';
	import type { Task } from '../lib/types';

	const pageTitle = 'To-do List | Anyelo Fonseca Rubi';
	const storageKey = 'todo-app-tasks';

	let currentToDo = '';
	let tasks: Task[] = [];
	let hasLoadedTasks = false;
	let storageError = '';
	let inboxTasks: Task[] = [];
	let pendingCount = 0;
	let importantDroppedTask: Task[] = [];
	let eliminateDroppedTask: Task[] = [];
	let delegateDroppedTask: Task[] = [];
	let scheduleDroppedTask: Task[] = [];
	let weekendDroppedTask: Task[] = [];

	$: inboxTasks = tasks.filter((task) => task.movedArray === -1);
	$: pendingCount = tasks.filter((task) => !task.completed).length;
	$: importantDroppedTask = tasks.filter((task) => task.movedArray === 0);
	$: eliminateDroppedTask = tasks.filter((task) => task.movedArray === 1);
	$: delegateDroppedTask = tasks.filter((task) => task.movedArray === 2);
	$: scheduleDroppedTask = tasks.filter((task) => task.movedArray === 3);
	$: weekendDroppedTask = tasks.filter((task) => task.movedArray === 4);

	onMount(() => {
		try {
			const savedTasks = localStorage.getItem(storageKey);
			if (savedTasks) {
				const parsedTasks: unknown = JSON.parse(savedTasks);
				if (isTaskList(parsedTasks)) {
					tasks = parsedTasks;
				} else {
					storageError = 'Saved tasks could not be read. New changes may replace that saved data.';
				}
			}
		} catch (error) {
			console.error('Unable to load saved tasks.', error);
			storageError = 'Saved tasks could not be loaded from this browser.';
		}
		hasLoadedTasks = true;
	});

	$: if (hasLoadedTasks) {
		try {
			localStorage.setItem(storageKey, JSON.stringify(tasks));
		} catch (error) {
			console.error('Unable to save tasks.', error);
			storageError = 'Changes could not be saved in this browser.';
		}
	}

	function isTaskList(value: unknown): value is Task[] {
		return (
			Array.isArray(value) &&
			value.every(
				(task) =>
					typeof task === 'object' &&
					task !== null &&
					'id' in task &&
					typeof task.id === 'number' &&
					Number.isInteger(task.id) &&
					'text' in task &&
					typeof task.text === 'string' &&
					'completed' in task &&
					typeof task.completed === 'boolean' &&
					'movedArray' in task &&
					typeof task.movedArray === 'number' &&
					Number.isInteger(task.movedArray) &&
					task.movedArray >= -1 &&
					task.movedArray <= 4
			)
		);
	}

	function addTask(event: SubmitEvent) {
		event.preventDefault();
		const text = currentToDo.trim();
		if (!text) return;

		tasks = [
			...tasks,
			{
				id: tasks.reduce((maxId, task) => Math.max(maxId, task.id), -1) + 1,
				text,
				completed: false,
				movedArray: -1
			}
		];
		currentToDo = '';
	}

	function removeTask(id: number) {
		tasks = tasks.filter((task) => task.id !== id);
	}

	function toggleTask(id: number, completed: boolean) {
		tasks = tasks.map((task) => (task.id === id ? { ...task, completed } : task));
	}

	function handleDragOver(event: DragEvent) {
		event.preventDefault();
	}

	function handleDrop(event: DragEvent, category: number) {
		event.preventDefault();
		const taskId = event.dataTransfer?.getData('text/plain');
		if (!taskId) return;
		const id = Number(taskId);
		if (!Number.isInteger(id)) return;
		moveTaskToCategory(id, category);
	}

	function moveTaskToCategory(id: number, category: number) {
		if (!Number.isInteger(category) || category < -1 || category > 4) return;
		tasks = tasks.map((task) => (task.id === id ? { ...task, movedArray: category } : task));
	}
</script>

<svelte:head>
	<title>{pageTitle}</title>
	<meta
		name="description"
		content="A responsive to-do planner to organize tasks, set priorities, and plan your day."
	/>
</svelte:head>

<main class="page-shell">
	<header class="page-header">
		<div>
			<p class="eyebrow">YOUR PERSONAL PLANNER</p>
			<h1>To-do list</h1>
			<p class="subtitle">Make space for what matters. One task at a time.</p>
		</div>
		<div class="task-summary" aria-live="polite">
			<span class="summary-number">{pendingCount}</span>
			<span class="summary-label">open</span>
		</div>
	</header>
	{#if storageError}
		<p class="storage-error" role="status">{storageError}</p>
	{/if}

	<section
		class="inbox panel"
		aria-labelledby="inbox-title"
		on:drop={(event) => handleDrop(event, -1)}
		on:dragover={handleDragOver}
	>
		<div class="section-heading">
			<div>
				<p class="eyebrow">INBOX</p>
				<h2 id="inbox-title">Your tasks</h2>
			</div>
			<span class="count-badge">{inboxTasks.length}</span>
		</div>
		<form class="add-form" on:submit={addTask}>
			<label class="sr-only" for="new-task">Add a new task</label>
			<input
				id="new-task"
				class="task-input"
				type="text"
				placeholder="What needs to get done?"
				bind:value={currentToDo}
			/>
			<button class="add-button" type="submit"><span aria-hidden="true">+</span> Add task</button>
		</form>

		{#if inboxTasks.length > 0}
			<ul class="task-list">
				{#each inboxTasks as task (task.id)}
					<TaskItem
						{task}
						onMove={moveTaskToCategory}
						onDelete={removeTask}
						onToggle={toggleTask}
					/>
				{/each}
			</ul>
		{:else}
			<div class="empty-state">
				<span class="empty-icon" aria-hidden="true">✓</span>
				<p>All caught up</p>
				<span>Add a task above to get started.</span>
			</div>
		{/if}
	</section>

	<section class="board-section" aria-labelledby="board-title">
		<div class="section-heading board-heading">
			<div>
				<p class="eyebrow">PLAN YOUR DAY</p>
				<h2 id="board-title">Priority board</h2>
			</div>
			<p class="board-hint">Drag a task here or use its menu.</p>
		</div>

		<div class="category-grid">
			<CategoryColumn
				title="Do"
				icon="↗"
				hint="High-impact tasks go here"
				category={0}
				variant="do-card"
				tasks={importantDroppedTask}
				onMove={moveTaskToCategory}
				onDrop={handleDrop}
				onDragOver={handleDragOver}
				onDelete={removeTask}
				onToggle={toggleTask}
			/>
			<CategoryColumn
				title="Eliminate"
				icon="−"
				hint="Let go of what can wait"
				category={1}
				variant="eliminate-card"
				tasks={eliminateDroppedTask}
				onMove={moveTaskToCategory}
				onDrop={handleDrop}
				onDragOver={handleDragOver}
				onDelete={removeTask}
				onToggle={toggleTask}
			/>
			<CategoryColumn
				title="Delegate"
				icon="⇄"
				hint="Someone else can help"
				category={2}
				variant="delegate-card"
				tasks={delegateDroppedTask}
				onMove={moveTaskToCategory}
				onDrop={handleDrop}
				onDragOver={handleDragOver}
				onDelete={removeTask}
				onToggle={toggleTask}
			/>
			<CategoryColumn
				title="Schedule"
				icon="◷"
				hint="Give it a time and place"
				category={3}
				variant="schedule-card"
				tasks={scheduleDroppedTask}
				onMove={moveTaskToCategory}
				onDrop={handleDrop}
				onDragOver={handleDragOver}
				onDelete={removeTask}
				onToggle={toggleTask}
			/>
			<CategoryColumn
				title="Weekend"
				icon="☼"
				hint="Save it for a slower day"
				category={4}
				variant="weekend-card"
				tasks={weekendDroppedTask}
				onMove={moveTaskToCategory}
				onDrop={handleDrop}
				onDragOver={handleDragOver}
				onDelete={removeTask}
				onToggle={toggleTask}
			/>
		</div>
	</section>

	<AboutProject />
	<ContactSection />
	<SiteFooter />
</main>

<style>
	.page-shell {
		width: min(100% - 48px, 1180px);
		margin: 0 auto;
		padding: 56px 0 72px;
	}

	.page-header,
	.section-heading {
		display: flex;
		align-items: center;
		justify-content: space-between;
	}

	.page-header {
		margin-bottom: 32px;
	}

	.eyebrow {
		margin: 0 0 8px;
		color: var(--color-accent);
		font-size: 12px;
		font-weight: 750;
		letter-spacing: 0.13em;
	}

	h1,
	h2,
	p {
		margin-top: 0;
	}

	h1 {
		margin-bottom: 8px;
		font-size: clamp(32px, 5vw, 46px);
		font-weight: 760;
		letter-spacing: -0.045em;
		line-height: 1.08;
	}

	.subtitle,
	.board-hint {
		margin-bottom: 0;
		color: var(--color-text-muted);
		font-size: 15px;
	}

	.task-summary {
		display: grid;
		min-width: 92px;
		padding: 12px 18px;
		border: 1px solid var(--color-border);
		border-radius: 16px;
		background: var(--color-surface-raised);
		box-shadow: 0 10px 24px rgb(0 0 0 / 14%);
		text-align: center;
	}

	.summary-number {
		font-size: 23px;
		font-weight: 750;
		line-height: 1.1;
	}

	.summary-label {
		margin-top: 4px;
		color: var(--color-text-muted);
		font-size: 14px;
	}

	.panel {
		padding: 24px;
		border: 1px solid var(--color-border);
		border-radius: 20px;
		background: linear-gradient(145deg, #1d2c37, #192731);
		box-shadow: 0 18px 48px rgb(0 0 0 / 18%);
	}

	.section-heading {
		margin-bottom: 20px;
	}

	.section-heading .eyebrow {
		margin-bottom: 5px;
	}

	h2 {
		margin-bottom: 0;
		font-size: 21px;
		font-weight: 720;
		letter-spacing: -0.025em;
	}

	.count-badge {
		display: inline-grid;
		min-width: 27px;
		height: 27px;
		place-items: center;
		padding: 0 8px;
		border-radius: 9px;
		background: #2b3c48;
		color: var(--color-text-muted);
		font-size: 14px;
		font-weight: 700;
	}

	.add-form {
		display: flex;
		gap: 10px;
		margin-bottom: 16px;
	}

	.task-input {
		min-width: 0;
		flex: 1;
		height: 46px;
		padding: 0 14px;
		border: 1px solid var(--color-border);
		border-radius: 11px;
		background: var(--color-surface-inset);
		color: var(--color-text);
		font: inherit;
		font-size: 14px;
	}

	.task-input::placeholder {
		color: var(--color-text-subtle);
	}

	.task-input:focus {
		border-color: var(--color-accent);
	}

	.add-button {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		gap: 7px;
		min-height: 46px;
		padding: 0 17px;
		border: 0;
		border-radius: 11px;
		background: var(--color-accent);
		color: #102129;
		font: inherit;
		font-size: 14px;
		font-weight: 650;
		cursor: pointer;
		transition: background 150ms ease, transform 150ms ease;
	}

	.add-button:hover {
		background: var(--color-accent-strong);
	}

	.add-button:active {
		transform: translateY(1px);
	}

	.add-button span {
		font-size: 20px;
		font-weight: 400;
		line-height: 0.8;
	}

	.task-list {
		display: grid;
		gap: 8px;
		margin: 0;
		padding: 0;
		list-style: none;
	}

	.empty-state {
		display: grid;
		justify-items: center;
		padding: 28px 12px 20px;
		color: var(--color-text-muted);
		text-align: center;
	}

	.empty-icon {
		display: grid;
		width: 40px;
		height: 40px;
		margin-bottom: 12px;
		place-items: center;
		border-radius: 50%;
		background: #2b484d;
		color: var(--color-accent-strong);
		font-size: 20px;
	}

	.empty-state p {
		margin-bottom: 4px;
		color: var(--color-text);
		font-size: 15px;
		font-weight: 650;
	}

	.empty-state span:last-child {
		font-size: 14px;
	}

	.storage-error {
		margin: -14px 0 20px;
		padding: 12px 14px;
		border: 1px solid #8a5955;
		border-radius: 10px;
		background: #3b292c;
		color: #ffd2cc;
		font-size: 14px;
		line-height: 1.5;
	}

	.board-section {
		margin-top: 38px;
	}

	.board-heading {
		margin-bottom: 16px;
	}

	.category-grid {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		gap: 14px;
	}

	:global(h1),
	:global(h2),
	:global(h3) {
		color: var(--color-text);
	}

	.sr-only {
		position: absolute;
		width: 1px;
		height: 1px;
		overflow: hidden;
		clip: rect(0, 0, 0, 0);
		white-space: nowrap;
		clip-path: inset(50%);
	}

	@media (max-width: 900px) {
		.page-shell {
			width: min(100% - 32px, 620px);
			padding: 36px 0 48px;
		}

		.category-grid {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}

		.board-heading {
			align-items: flex-end;
			gap: 12px;
		}

		.board-hint {
			max-width: 190px;
			font-size: 14px;
			text-align: right;
		}
	}

	@media (min-width: 1100px) {
		.category-grid {
			grid-template-columns: repeat(5, minmax(0, 1fr));
		}
	}

	@media (max-width: 560px) {
		.page-shell {
			width: min(100% - 28px, 440px);
			padding-top: 28px;
		}

		.category-grid {
			grid-template-columns: minmax(0, 1fr);
		}

		.page-header {
			align-items: flex-start;
			margin-bottom: 24px;
		}

		.subtitle {
			max-width: 255px;
			font-size: 14px;
			line-height: 1.5;
		}

		.task-summary {
			min-width: 68px;
			padding: 9px 11px;
			border-radius: 13px;
		}

		.panel {
			padding: 17px;
			border-radius: 16px;
		}

		.add-form {
			gap: 8px;
		}

		.task-input {
			padding: 0 11px;
			font-size: 14px;
		}

		.add-button {
			width: 46px;
			min-width: 46px;
			padding: 0;
			font-size: 0;
		}

		.add-button span {
			font-size: 24px;
		}

		.board-section {
			margin-top: 30px;
		}

		.category-grid {
			gap: 10px;
		}

		.board-heading {
			display: block;
		}

		.board-hint {
			margin-top: 7px;
			text-align: left;
		}
	}
</style>
