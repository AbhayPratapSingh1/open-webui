<script lang="ts">
	import Dropdown from '$lib/components/common/Dropdown.svelte';

	export let reversed = false;

	let showReportDropDown = false;

	const reportOptions = [
		{
			heading: 'Summary',
			description: 'Brief overview of the key points',
			type: 'summary'
		},
		{
			heading: 'Detailed',
			description: 'In-depth analysis with full context',
			type: 'detailed'
		},
		{
			heading: 'Executive',
			description: 'High-level report for stakeholders',
			type: 'executive'
		}
	];

	let selectedReportOption = reportOptions[0].type;
</script>

<Dropdown bind:show={showReportDropDown} align="start" sideOffset={-38}>
	<button
		type="button"
		class="flex items-center gap-2 px-3 py-1.5 text-sm rounded-full transition focus:outline-hidden cursor-pointer bg-transparent text-gray-600 dark:text-gray-300 hover:bg-gray-50 dark:hover:bg-gray-800"
	>
		Report Type
	</button>

	<div slot="content">
		<div
			class="min-w-56 max-w-72 rounded-2xl px-1 py-1 border border-gray-100 dark:border-gray-800 bg-white dark:bg-gray-850 dark:text-white shadow-lg"
		>
			{#if reversed}
				{#each reportOptions as option}
					<button
						type="button"
						class="flex w-full items-center px-3 py-2 text-sm cursor-pointer rounded-xl transition {selectedReportOption ===
						option.type
							? 'bg-gray-100 dark:bg-gray-700/50 font-semibold'
							: 'hover:bg-gray-50 dark:hover:bg-gray-800/50'}"
						on:click={() => {
							selectedReportOption = option.type;
							showReportDropDown = false;
						}}
					>
						<div class="flex items-center gap-2 flex-1 min-w-0">
							{#if selectedReportOption === option.type}
								<div class="size-1.5 rounded-full bg-gray-900 dark:bg-white shrink-0" />
							{/if}
							<div class="flex flex-col text-left min-w-0">
								<span class="font-medium text-gray-900 dark:text-gray-100">{option.heading}</span>
								<span class="text-xs text-gray-500 dark:text-gray-400">{option.description}</span>
							</div>
						</div>
					</button>
				{/each}
				<div
					class="flex items-center justify-between px-3 py-2 border-t border-gray-100 dark:border-gray-800 cursor-pointer"
					on:click={() => (showReportDropDown = false)}
				>
					<span class="text-sm font-medium text-gray-900 dark:text-gray-100">Report Type</span>
				</div>
			{:else}
				<div
					class="flex items-center justify-between px-3 py-2 border-b border-gray-100 dark:border-gray-800 cursor-pointer"
					on:click={() => (showReportDropDown = false)}
				>
					<span class="text-sm font-medium text-gray-900 dark:text-gray-100">Report Type</span>
				</div>
				{#each reportOptions as option}
					<button
						type="button"
						class="flex w-full items-center px-3 py-2 text-sm cursor-pointer rounded-xl transition {selectedReportOption ===
						option.type
							? 'bg-gray-100 dark:bg-gray-700/50 font-semibold'
							: 'hover:bg-gray-50 dark:hover:bg-gray-800/50'}"
						on:click={() => {
							selectedReportOption = option.type;
							showReportDropDown = false;
						}}
					>
						<div class="flex items-center gap-2 flex-1 min-w-0">
							{#if selectedReportOption === option.type}
								<div class="size-1.5 rounded-full bg-gray-900 dark:bg-white shrink-0" />
							{/if}
							<div class="flex flex-col text-left min-w-0">
								<span class="font-medium text-gray-900 dark:text-gray-100">{option.heading}</span>
								<span class="text-xs text-gray-500 dark:text-gray-400">{option.description}</span>
							</div>
						</div>
					</button>
				{/each}
			{/if}
		</div>
	</div>
</Dropdown>
