<script>
	export let showUserMessage = false;
	export let scrollToMessage = () => {};
	export let showMessage = () => {};
	export let userMessages = [];
	export let currentVisibleMessageId = '';

</script>

<div
	role="presentation"
	on:mouseenter={() => {
		showUserMessage = true;
	}}
	on:mouseleave={() => {
		showUserMessage = false;
	}}
	class="fixed right-4 top-1/2 -translate-y-1/2 hidden lg:flex flex-col gap-2 z-50 group"
>   
	{#if showUserMessage}
		<div
			class="absolute right-full -mr-6 top-1/2 -translate-y-1/2
														bg-white dark:bg-gray-850 shadow-lg rounded-xl p-1
														min-w-60 max-w-80 max-h-[60vh] overflow-y-auto"
		>
			{#each userMessages as message}
				<button
					on:click={() => {
						showUserMessage = false;
                        showMessage(message, false);  
						scrollToMessage(message.id);
					}}
					class="p-3 text-sm text-gray-700 dark:text-gray-200
                        border-gray-100 dark:border-gray-800 last:border-0
                        w-full hover:bg-gray-100 dark:hover:bg-gray-800
                        rounded-md
                        {message.id === currentVisibleMessageId ? 'bg-gray-50 dark:bg-gray-800' : ''}"
				>
					<p class="truncate text-left">{message.content}</p>
				</button>
			{/each}
		</div>
	{/if}

	{#each userMessages as message}
		<div
			class="w-4 h-0.5 rounded-full transition-colors duration-150
														{message.id === currentVisibleMessageId
				? 'bg-gray-900 dark:bg-white'
				: 'bg-gray-400 dark:bg-gray-600'}"
		></div>
	{/each}
</div>
