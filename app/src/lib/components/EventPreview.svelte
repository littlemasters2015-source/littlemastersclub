<script>
	import DateTimeRange from '$lib/components/DateTimeRange.svelte';
	import { srcFor } from '$lib/sanity/image';
	import { stegaClean } from '@sanity/client/stega';
	import Img from '@zerodevx/svelte-img';

	export let event;
	export let headingLevel;
</script>

<a href={`/events/${event.slug.current}`} class="event">
	{#if event.image}
		<Img src={srcFor(event.image, 'xs')} alt="Image for {stegaClean(event.title)}" />
	{/if}
	<div class="info">
		<h3 aria-level={headingLevel}>{event.title}</h3>
		{#if event.startTime && event.endTime}
			<div class="time">
				<DateTimeRange start={event.startTime} end={event.endTime} />
			</div>
		{/if}
		{#if event.description}
			<p class="description">{event.description}</p>
		{/if}
	</div>
</a>

<style lang="scss">
	.event {
		display: flex;
		text-decoration: none;
		position: relative;
		height: 11rem;
		background-color: var(--bg-2);
		overflow: hidden;
		@include border;
		@include elevate;
	}

	.event :global(picture) {
		position: relative;
		top: -2px;
		left: -2px;
		height: 11rem;
		width: 11rem;
		flex-shrink: 0;
	}

	.info {
		padding: 1.25rem;
	}

	.time {
		font-size: 1.125rem;
		margin: 0.75rem 0;
	}

	h3 {
		margin: 0;
		font-size: 1.5rem;
		@include line-clamp(1);
	}

	p {
		margin: 0.75rem 0 0 0;
	}
	.description {
		@include line-clamp(2);
	}

	@media (max-width: 500px) {
		.event {
			flex-direction: column;
			height: auto;
		}
		.event :global(picture) {
			width: calc(100% + 4px);
			aspect-ratio: 16/9;
			height: auto;
			position: relative;
			top: -2px;
			left: -2px;
		}
		.info {
			padding: 1rem 1.25rem 1.5rem 1.25rem;
			h3 {
				font-size: 1.25rem;
			}
		}
	}
</style>
