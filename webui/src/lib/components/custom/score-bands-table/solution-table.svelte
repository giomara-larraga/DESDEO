<script lang="ts">
	import * as Table from '$lib/components/ui/table/index.js';
	import { formatNumber } from '$lib/helpers';
	import * as Tooltip from '$lib/components/ui/tooltip/index.js';
	import InfoIcon from '@lucide/svelte/icons/info';

	export type ObjectiveRange = {
		min: number;
		max: number;
		median: number;
		scaleMin: number;
		scaleMax: number;
	};

	export type ClusterBandRow = {
		id: number;
		label: string;
		color: string;
		numSolutions: number;
		objectiveRanges: Record<string, ObjectiveRange>;
	};

	let {
		axisNames = [],
		axisDirections = [],
		axisUnits = [],
		axisDescriptions = [],
		bands = [],
		selectedBand = null,
		onBandSelect = () => {}
	}: {
		axisNames: string[];
		axisDirections: ('min' | 'max')[];
		axisUnits: string[];
		axisDescriptions?: string[];
		bands: ClusterBandRow[];
		selectedBand: number | null;
		onBandSelect?: (clusterId: number) => void;
	} = $props();

	let totalSolutions = $derived.by(() => bands.reduce((sum, band) => sum + band.numSolutions, 0));

	function normalize(value: number, scaleMin: number, scaleMax: number) {
		if (scaleMax === scaleMin) return 0;
		const normalized = (value - scaleMin) / (scaleMax - scaleMin);
		return Math.max(0, Math.min(1, normalized));
	}
	// create dictionary for axis directions for easy lookup
	const axisDirectionsDict = axisNames.reduce(
		(acc, name, index) => {
			acc[name] = axisDirections[index];
			return acc;
		},
		{} as Record<string, 'min' | 'max'>
	);

	// create dictionary for axis units for easy lookup
	const axisUnitsDict = axisNames.reduce(
		(acc, name, index) => {
			acc[name] = axisUnits[index];
			return acc;
		},
		{} as Record<string, string>
	);
</script>

{#snippet RangeCell({ range, color }: { range?: ObjectiveRange; color: string })}
	{#if range}
		{@const minNorm = normalize(range.min, range.scaleMin, range.scaleMax)}
		{@const maxNorm = normalize(range.max, range.scaleMin, range.scaleMax)}
		{@const medianNorm = normalize(range.median, range.scaleMin, range.scaleMax)}
		{@const left = Math.min(minNorm, maxNorm) * 100}
		{@const width = Math.abs(maxNorm - minNorm) * 100}
		{@const medianLeft = medianNorm * 100}

		<div
			class="w-full min-w-[130px]"
			title={`Range: ${formatNumber(range.min, 3)} – ${formatNumber(range.max, 3)}, median: ${formatNumber(range.median, 3)}`}
		>
			<div class="relative h-7 px-1">
				<div class="bg-muted-foreground/30 absolute top-1/2 right-1 left-1 h-px"></div>

				<div
					class="absolute top-1/2 h-1.5 -translate-y-1/2 rounded-full"
					style={`left: calc(${left}% + 0.25rem); width: max(6px, calc(${width}% - 0.5rem)); background-color: ${color}; opacity: 0.45;`}
				></div>

				<div
					class="border-background absolute top-1/2 h-3 w-3 -translate-x-1/2 -translate-y-1/2 rounded-full border shadow-sm"
					style={`left: ${medianLeft}%; background-color: ${color};`}
				></div>
			</div>

			<div class="text-muted-foreground flex justify-between px-1 text-[10px]">
				<span>{formatNumber(range.scaleMin, 2)}</span>
				<span>{formatNumber(range.scaleMax, 2)}</span>
			</div>
		</div>
	{:else}
		<span class="text-muted-foreground">—</span>
	{/if}
{/snippet}

<div class="bg-card rounded-lg border shadow-sm">
	<div class="border-b px-4 py-3">
		<h3 class="text-sm font-semibold">Current bands</h3>
		<p class="text-muted-foreground mt-1 text-xs">
			Each row is a band. Objective cells show the median and the [min, max] range.
		</p>
	</div>

	<Tooltip.Provider delayDuration={200}>
		<Table.Root>
			<Table.Header>
				<Table.Row>
					<Table.Head class="w-[220px]">Band</Table.Head>
					<Table.Head class="text-right"># Solutions</Table.Head>
					<Table.Head class="text-right">% of total</Table.Head>
					{#each axisNames as axisName, index}
						<Table.Head class="min-w-[100px] text-right">
							<div class="flex items-center justify-end gap-1">
								<span>
									{axisName}
									{#if axisDirections[index] || axisUnits[index]}
										({[axisDirections[index], axisUnits[index]].filter(Boolean).join(', ')})
									{/if}
								</span>

								{#if axisDescriptions[index]}
									<Tooltip.Root>
										<Tooltip.Trigger
											class="text-muted-foreground inline-flex cursor-help items-center"
											aria-label={`Description of ${axisName}`}
										>
											<InfoIcon class="h-3.5 w-3.5" />
										</Tooltip.Trigger>

										<Tooltip.Content side="top" class="max-w-xs text-sm whitespace-normal">
											<p>{axisDescriptions[index]}</p>
										</Tooltip.Content>
									</Tooltip.Root>
								{/if}
							</div>
						</Table.Head>
					{/each}
				</Table.Row>
			</Table.Header>

			<Table.Body>
				{#each bands as band}
					<Table.Row
						class="hover:bg-muted/50 cursor-pointer {selectedBand === band.id ? 'bg-muted' : ''}"
						onclick={() => onBandSelect(band.id)}
					>
						<Table.Cell
							class="border-l-4"
							style={`border-left-color: ${selectedBand === band.id ? band.color : 'transparent'};`}
						>
							<div class="flex items-center gap-3">
								<span class="h-3 w-3 rounded-full" style={`background-color: ${band.color};`}
								></span>

								<div>
									<div class="font-medium">{band.label}</div>
									<!-- 								<div class="text-xs text-muted-foreground">Click to select</div>
 -->
								</div>
							</div>
						</Table.Cell>
						<Table.Cell class="text-right">
							{band.numSolutions}
						</Table.Cell>

						<Table.Cell class="text-right">
							{#if totalSolutions > 0}
								{formatNumber((band.numSolutions / totalSolutions) * 100, 0)}%
							{:else}
								—
							{/if}
						</Table.Cell>

						{#each axisNames as axisName}
							{@const range = band.objectiveRanges[axisName]}

							<Table.Cell class="text-right">
								{#if range}
									<div class="flex flex-col items-end gap-1">
										<span class="font-medium">
											{formatNumber(range.median, 2)}
										</span>

										<span class="text-accent-foreground text-xs">
											[{formatNumber(range.min, 2)},
											{formatNumber(range.max, 2)}]
										</span>
									</div>
								{:else}
									<span class="text-muted-foreground">—</span>
								{/if}
							</Table.Cell>
						{/each}
					</Table.Row>
				{:else}
					<Table.Row>
						<Table.Cell colspan={axisNames.length + 3} class="h-24 text-center">
							No bands available.
						</Table.Cell>
					</Table.Row>
				{/each}
			</Table.Body>
		</Table.Root>
	</Tooltip.Provider>
	<!-- 	<div class="flex gap-6 border-t px-4 py-2 text-xs text-muted-foreground">
		<span>Line = objective scale</span>
		<span>Colored segment = band range</span>
		<span>Dot = median</span>
	</div> -->
</div>
