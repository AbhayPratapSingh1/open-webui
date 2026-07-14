<script lang="ts">
	import Dropdown from '$lib/components/common/Dropdown.svelte';
	import ChevronDown from '$lib/components/icons/ChevronDown.svelte';
	import ChevronUp from '$lib/components/icons/ChevronUp.svelte';

	export let reversed = false;
	export let options = [];
	export let selected = '';

	export let show = false;
</script>

<Dropdown bind:show align="start" sideOffset={-38}>
	<button
		type="button"
		class="flex items-center gap-2 px-3 py-2 text-sm rounded-full border border-gray-300 dark:border-gray-600 transition focus:outline-hidden cursor-pointer bg-transparent text-gray-600 dark:text-gray-300 hover:bg-gray-50 dark:hover:bg-gray-800"
	>
		Report Type
		{#if show}
			<ChevronUp className="size-3.5 shrink-0" />
		{:else}
			<ChevronDown className="size-3.5 shrink-0" />
		{/if}
	</button>

	<div slot="content">
		<div
			class="w-80 rounded-2xl px-2 py-2 space-y-1 border border-gray-100 dark:border-gray-800 bg-white dark:bg-gray-850 dark:text-white shadow-lg"
		>
			{#if reversed}
				{#each options as option}
					<button
						type="button"
						class="flex w-full items-center px-3 py-2 text-sm cursor-pointer rounded-xl transition {selected ===
						option.id
							? 'border border-blue-200 dark:border-red-500 bg-blue-50 dark:bg-red-900/20 text-blue-600 dark:text-red-400 font-semibold'
							: 'hover:bg-gray-50 dark:hover:bg-gray-800/50'}"
						on:click={() => {
							selected = option.id;
							show = false;
						}}
					>
						<div class="flex items-center gap-2 flex-1 min-w-0">
							{#if selected === option.id}
								<svg
									class="size-4 shrink-0 text-gray-900 dark:text-white"
									viewBox="0 0 20 20"
									fill="currentColor"
								>
									<path
										fill-rule="evenodd"
										d="M16.704 4.153a.75.75 0 01.143 1.052l-8 10.5a.75.75 0 01-1.127.075l-4.5-4.5a.75.75 0 011.06-1.06l3.894 3.893 7.48-9.817a.75.75 0 011.05-.143z"
										clip-rule="evenodd"
									/>
								</svg>
							{:else}
								<div class="size-4 shrink-0" />
							{/if}
							<div class="flex flex-col text-left min-w-0">
								<span class="font-medium text-gray-900 dark:text-gray-100">{option.label}</span>
								<span class="text-xs text-gray-500 dark:text-gray-400">{option.description}</span>
							</div>
						</div>
					</button>
				{/each}
			<div
				class="flex items-center justify-between px-3 py-2 border-t border-gray-100 dark:border-gray-800 cursor-pointer"
				on:click={() => (show = false)}
			>
				<span class="text-sm font-medium text-gray-900 dark:text-gray-100">Report Type</span>
				<ChevronUp className="size-3.5 shrink-0 text-gray-900 dark:text-gray-100" />
			</div>
		{:else}
			<div
				class="flex items-center justify-between px-3 py-2 border-b border-gray-100 dark:border-gray-800 cursor-pointer"
				on:click={() => (show = false)}
			>
				<span class="text-sm font-medium text-gray-900 dark:text-gray-100">Report Type</span>
				<ChevronUp className="size-3.5 shrink-0 text-gray-900 dark:text-gray-100" />
			</div>
				{#each options as option}
					<button
						type="button"
						class="flex w-full items-center px-3 py-2 text-sm cursor-pointer rounded-xl transition {selected ===
						option.id
							? 'border border-blue-200 dark:border-red-500 bg-blue-50 dark:bg-red-900/20 text-blue-600 dark:text-red-400 font-semibold'
							: 'hover:bg-gray-50 dark:hover:bg-gray-800/50'}"
						on:click={() => {
							selected = option.id;
							show = false;
						}}
					>
						<div class="flex items-center gap-2 flex-1 min-w-0">
							{#if selected === option.id}
								<svg
									class="size-4 shrink-0 text-gray-900 dark:text-white"
									viewBox="0 0 20 20"
									fill="currentColor"
								>
									<path
										fill-rule="evenodd"
										d="M16.704 4.153a.75.75 0 01.143 1.052l-8 10.5a.75.75 0 01-1.127.075l-4.5-4.5a.75.75 0 011.06-1.06l3.894 3.893 7.48-9.817a.75.75 0 011.05-.143z"
										clip-rule="evenodd"
									/>
								</svg>
							{:else}
								<div class="size-4 shrink-0" />
							{/if}
							<div class="flex flex-col text-left min-w-0">
								<span class="font-medium text-gray-900 dark:text-gray-100">{option.label}</span>
								<span class="text-xs text-gray-500 dark:text-gray-400">{option.description}</span>
							</div>
						</div>
					</button>
				{/each}
			{/if}
		</div>
	</div>
</Dropdown>
