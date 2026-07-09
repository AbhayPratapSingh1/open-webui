<script lang="ts">
	import Dropdown from '$lib/components/common/Dropdown.svelte';
	import ChevronDown from '$lib/components/icons/ChevronDown.svelte';
	import ChevronUp from '$lib/components/icons/ChevronUp.svelte';

	export let title = '';
	export let items: { id: string; label: string; description: string; isNew?: boolean }[] = [];
	export let isSelected: (id: string) => boolean = () => false;
	export let onSelect: (id: string) => void = () => {};
	export let show = false;
	export let reversed = false;
	export let icon: any = null;
	export let selected: any = null;
</script>

<Dropdown bind:show align="start" sideOffset={-38}>
	<button
		type="button"
		class="flex items-center gap-2 px-3 py-2 text-sm rounded-full border border-gray-300 dark:border-gray-600 transition focus:outline-hidden cursor-pointer bg-transparent text-gray-600 dark:text-gray-300 hover:bg-gray-50 dark:hover:bg-gray-800"
	>
		{#if icon}
			<svelte:component this={icon} className="size-4 shrink-0" />
		{/if}
		{title}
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
			{#key selected}
			{#if reversed}
				{#each items as item}
					<button
						type="button"
						class="flex w-full items-center px-3 py-2 text-sm cursor-pointer rounded-xl transition {isSelected(
							item.id
						)
							? 'bg-gray-100 dark:bg-gray-700/50 font-semibold'
							: 'hover:bg-gray-50 dark:hover:bg-gray-800/50'}"
						on:click={() => onSelect(item.id)}
					>
						<div class="flex items-center gap-2 flex-1 min-w-0">
							{#if isSelected(item.id)}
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
								<span class="font-medium text-gray-900 dark:text-gray-100">{item.label}{#if item.isNew}<span class="ml-1.5 text-[10px] text-blue-500 dark:text-red-400">(new)</span>{/if}</span>
								<span class="text-xs text-gray-500 dark:text-gray-400">{item.description}</span>
							</div>
						</div>
					</button>
				{/each}
			<button
				class="flex w-full items-center justify-between gap-2 px-3 py-2 border-t border-gray-100 dark:border-gray-800 cursor-pointer"
				on:click={() => (show = false)}
			>
				<span class="text-sm font-medium text-gray-900 dark:text-gray-100">
					{#if icon}
						<svelte:component this={icon} className="size-3.5 inline-block align-text-bottom mr-1.5" />
					{/if}
					{title}
				</span>
				<ChevronUp className="size-3.5 shrink-0 text-gray-900 dark:text-gray-100" />
			</button>
		{:else}
			<button
				class="flex w-full items-center justify-between gap-2 px-3 py-2 border-b border-gray-100 dark:border-gray-800 cursor-pointer"
				on:click={() => (show = false)}
			>
				<span class="text-sm font-medium text-gray-900 dark:text-gray-100">
					{#if icon}
						<svelte:component this={icon} className="size-3.5 inline-block align-text-bottom mr-1.5" />
					{/if}
					{title}
				</span>
				<ChevronUp className="size-3.5 shrink-0 text-gray-900 dark:text-gray-100" />
			</button>
				{#each items as item}
					<button
						type="button"
						class="flex w-full items-center px-3 py-2 text-sm cursor-pointer rounded-xl transition {isSelected(
							item.id
						)
							? 'bg-gray-100 dark:bg-gray-700/50 font-semibold'
							: 'hover:bg-gray-50 dark:hover:bg-gray-800/50'}"
						on:click={() => onSelect(item.id)}
					>
						<div class="flex items-center gap-2 flex-1 min-w-0">
							{#if isSelected(item.id)}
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
								<span class="font-medium text-gray-900 dark:text-gray-100">{item.label}{#if item.isNew}<span class="ml-1.5 text-[10px] text-blue-500 dark:text-red-400">(new)</span>{/if}</span>
								<span class="text-xs text-gray-500 dark:text-gray-400">{item.description}</span>
							</div>
						</div>
					</button>
				{/each}
			{/if}
			{/key}
		</div>
	</div>
</Dropdown>
