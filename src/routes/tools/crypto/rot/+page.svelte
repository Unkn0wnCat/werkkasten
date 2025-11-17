<script lang="ts">
	import { run } from 'svelte/legacy';

	import { t } from 'i18next';
	import ToolFrame from '../../../../components/ToolFrame/ToolFrame.svelte';
	import type { PageData } from './$types';

	import rot from '$lib/tools/crypto/rot';
	import { AlertCircle } from 'lucide-svelte';
	import { scale } from 'svelte/transition';

	let reverse = $state(false);
	let input = $state('CAESAR');
	let output = $state('');
	let offset = $state(13);
	let hasOutOfRange = $state(false);

	run(() => {
		if (!reverse) {
			input = input.toUpperCase();
			const res = rot({ input, offset });
			output = res.output;
			hasOutOfRange = res.hasOutOfRange;
		}
		if (reverse) {
			output = output.toUpperCase();
			const res = rot({ input: output, offset, reverse: true });
			input = res.output;
			hasOutOfRange = res.hasOutOfRange;
		}
	});

	interface Props {
		data: PageData;
	}

	let { data }: Props = $props();
</script>

<svelte:head>
	<title>{t('tools.crypto.rot.name')} | werkkasten_</title>
</svelte:head>

<ToolFrame tool="rot" category="crypto">
	<div class="warning" class:show={hasOutOfRange}>
		<AlertCircle />
		<span>{t('tools.crypto.rot.outOfRange')}</span>
	</div>

	<label for="input">{t('tools.common.clearText')}</label>
	<textarea
		id="input"
		bind:value={input}
		onkeydown={() => {
			reverse = false;
		}}
	></textarea><br />
	<label for="offset" class="center">{t('tools.crypto.rot.offset')}</label>
	<input id="offset" bind:value={offset} type="number" class="center" /><br />
	<label for="output">{t('tools.common.cypherText')}</label>
	<textarea
		id="output"
		bind:value={output}
		onkeydown={() => {
			reverse = true;
		}}
	></textarea>
</ToolFrame>

<style lang="scss">
	.warning {
		@include box;
		background-color: var(--color-error);
		color: var(--color-error-text);
		display: flex;
		justify-content: center;
		align-items: center;
		gap: var(--gap);

		opacity: 0;
		pointer-events: none;
		height: 0;
		padding: 0 var(--padding);
		transition: opacity 0.25s, height 0.25s, padding 0.25s;

		&.show {
			opacity: 1;
			pointer-events: all;
			height: 80px;
			padding: var(--padding);
		}
	}
</style>
