<script lang="ts">
	import { run } from 'svelte/legacy';

	import i18n from '$lib/i18n';
	import { Voicemail, Info, Settings, Wrench, FolderTree } from 'lucide-svelte';
	import { onMount } from 'svelte';
	import { pwaInfo } from 'virtual:pwa-info';
	import settings from '$lib/settings';

	import '../global.scss';
	interface Props {
		children?: import('svelte').Snippet;
	}

	let { children }: Props = $props();

	let ReloadPrompt: any = $state();
	onMount(async () => {
		ReloadPrompt = (await import('../components/ReloadPrompt/ReloadPrompt.svelte')).default;
	});

	run(() => {
		if (typeof document !== 'undefined')
			document?.documentElement.setAttribute('data-theme', $settings.theme);
	});

	let webManifest = $derived(pwaInfo ? pwaInfo.webManifest.linkTag : '');
</script>

<svelte:head>
	{@html webManifest}
	<meta name="theme-color" content="#e52b3e" />
</svelte:head>

<div class="werkkasten">
	<nav class="navigation">
		<a href="/" class="logo">werkkasten_</a>
		<a href="/tools" title={$i18n.t('navigation.tools')}
			><FolderTree /> <span>{$i18n.t('navigation.tools')}</span></a
		>
		<!--<a href="/datasette" title={$i18n.t('navigation.datasette')}><Voicemail /></a>-->
		<a href="/settings" title={$i18n.t('navigation.settings')}><Settings /></a>
		<a href="/about" title={$i18n.t('navigation.about')}><Info /></a>
	</nav>
	{#if ReloadPrompt}
		<ReloadPrompt />
	{/if}
	{@render children?.()}
	<footer>
		CC-BY-4.0 Kevin Kandlbinder / werkkasten | <a href="https://kevink.dev/legal/about">Imprint</a>
	</footer>
</div>

<style lang="scss">
	.werkkasten {
		footer {
			@include box;
			text-align: center;
			color: var(--color-text-faded);
		}

		.navigation {
			@include boxNoPad;
			display: flex;

			> a {
				text-decoration: none;
				color: inherit;

				display: flex;
				align-items: center;
				padding: var(--padding);
				color: var(--color-accent);
				gap: calc(0.5 * var(--gap));

				@media (width < 600px) {
					span {
						display: none;
					}
				}

				&.logo {
					font-weight: 600;
					margin-right: auto;
				}

				:global(svg) {
					color: var(--color-accent);
				}
			}
		}

		@include contentGrid;
		//gap: var(--gap);
		grid-row-gap: var(--gap);
		padding: var(--gap) 0;
	}
</style>
