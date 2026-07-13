<script lang="ts">
	import Dropdown from '$lib/components/common/Dropdown.svelte';
	import ChevronDown from '$lib/components/icons/ChevronDown.svelte';
	import ChevronUp from '$lib/components/icons/ChevronUp.svelte';
	import CheckSolid from '$lib/components/icons/CheckSolid.svelte';

	export let buttonLabel = '';
	export let items: { id: string; label: string; description: string; isNew?: boolean }[] = [];
	export let isSelected: (id: string) => boolean = () => false;
	export let onSelect: (id: string) => void = () => {};
	export let isOpen = false;
	export let reversed = false;
	export let icon: any = null;
	export let selectedValue: any = null;
</script>

<Dropdown bind:show={isOpen} align="start" sideOffset={-38}>
	<button
		type="button"
		class="flex items-center gap-2 px-3 py-2 text-sm rounded-full border border-gray-300 dark:border-gray-600 transition focus:outline-hidden cursor-pointer bg-transparent text-gray-600 dark:text-gray-300 hover:bg-gray-50 dark:hover:bg-gray-800"
	>
		{#if icon}
			<svelte:component this={icon} className="size-4 shrink-0" />
		{/if}
		{buttonLabel}
		{#if isOpen}
			<ChevronUp className="size-3.5 shrink-0" />
		{:else}
			<ChevronDown className="size-3.5 shrink-0" />
		{/if}
	</button>

	<div slot="content">
		<div
			class=" w-80 max-h-60 overflow-y-auto rounded-2xl px-2 py-2 space-y-1 border border-gray-100 dark:border-gray-800 bg-white dark:bg-gray-850 dark:text-white shadow-lg"
		>
			{#key selectedValue}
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
								<CheckSolid className="size-4 shrink-0 text-gray-900 dark:text-white" />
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
				on:click={() => (isOpen = false)}
			>
				<span class="text-sm font-medium text-gray-900 dark:text-gray-100">
					{#if icon}
						<svelte:component this={icon} className="size-3.5 inline-block align-text-bottom mr-1.5" />
					{/if}
					{buttonLabel}
				</span>
				<ChevronUp className="size-3.5 shrink-0 text-gray-900 dark:text-gray-100" />
			</button>
		{:else}
			<button
				class="flex w-full items-center justify-between gap-2 px-3 py-2 border-b border-gray-100 dark:border-gray-800 cursor-pointer"
				on:click={() => (isOpen = false)}
			>
				<span class="text-sm font-medium text-gray-900 dark:text-gray-100">
					{#if icon}
						<svelte:component this={icon} className="size-3.5 inline-block align-text-bottom mr-1.5" />
					{/if}
					{buttonLabel}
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
								<CheckSolid className="size-4 shrink-0 text-gray-900 dark:text-white" />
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
