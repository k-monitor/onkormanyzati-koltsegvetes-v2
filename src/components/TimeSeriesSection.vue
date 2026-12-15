<script setup lang="ts">
// The defaults must be explicit: Vue casts an omitted boolean prop to false,
// which would disable both views on the embed pages.
const {
	side,
	title,
	text = '',
	funcEnabled = true,
	econEnabled = true,
	embedded = false,
} = defineProps<{
	side: 'expense' | 'income';
	title: string;
	text?: string;
	funcEnabled?: boolean;
	econEnabled?: boolean;
	embedded?: boolean;
}>();

const isFuncEnabled = computed(() => funcEnabled);
const isEconEnabled = computed(() => econEnabled);

const years = computed(() => {
	const allowedYears = CONFIG.timeseries?.years
		? String(CONFIG.timeseries.years || '')
				.split(',')
				.map((y: string) => y.trim())
		: null;
	return Object.keys(DATA)
		.filter((year) => !allowedYears || allowedYears.includes(year))
		.sort();
});
const yearsRange = computed(() => {
	if (years.value.length === 0) return '';
	if (years.value.length === 1) return years.value[0];
	return `${years.value[0]} - ${years.value[years.value.length - 1]}`;
});

// Check if functional data is available (and enabled by config)
const hasFuncData = computed(() => {
	return (
		isFuncEnabled.value &&
		years.value.some(
			(year) =>
				(DATA[year]?.expense?.func && side === 'expense') ||
				(DATA[year]?.income?.func && side === 'income'),
		)
	);
});

// Check if economic data is available (and enabled by config)
const hasEconData = computed(() => {
	return (
		isEconEnabled.value &&
		years.value.some(
			(year) =>
				(DATA[year]?.expense?.econ && side === 'expense') ||
				(DATA[year]?.income?.econ && side === 'income'),
		)
	);
});

/**
 * `timeseries.defaultView` picks the tab the section opens on: `econ` for the
 * economic view, anything else (or an empty cell, as in config files written
 * before the option existed) for the functional one. If the picked view has no
 * data or is turned off, the section opens on the other one.
 */
function configuredView(): 'func' | 'econ' {
	const value = (CONFIG.timeseries as Record<string, unknown> | undefined)?.defaultView;
	return String(value ?? '')
		.trim()
		.toLowerCase() === 'econ'
		? 'econ'
		: 'func';
}

const preferredView = configuredView();
const preferredAvailable =
	preferredView === 'econ' ? hasEconData.value : hasFuncData.value;
const activeView = ref<'func' | 'econ'>(
	preferredAvailable ? preferredView : preferredView === 'econ' ? 'func' : 'econ',
);
</script>

<template>
	<section
		class="page-section"
		:class="{ 'is-embedded': embedded }"
	>
		<div class="container">
			<div class="row justify-content-center">
				<div class="col-lg-10 text-center">
					<h2>
						{{ title }}
						<small class="ml-3 text-muted">{{ yearsRange }}</small>
					</h2>
					<hr class="divider my-4 mb-5" />
				</div>
			</div>

			<!-- View tabs -->
			<div
				v-if="hasFuncData && hasEconData"
				class="row justify-content-center mb-4"
			>
				<div class="col-lg-8 text-center">
					<ul class="justify-content-center mb-3 nav nav-pills w-100">
						<li
							v-if="hasFuncData"
							class="nav-item"
						>
							<a
								class="nav-link"
								:class="{ active: activeView === 'func' }"
								:title="CONFIG.vis?.funcHint"
								href="javascript:void(0)"
								data-placement="bottom"
								data-toggle="tooltip"
								@click="activeView = 'func'"
							>
								{{ CONFIG.vis?.func || 'Funkcionális nézet' }}
							</a>
						</li>
						<li
							v-if="hasEconData"
							class="nav-item"
						>
							<a
								class="nav-link"
								:class="{ active: activeView === 'econ' }"
								:title="CONFIG.vis?.econHint"
								href="javascript:void(0)"
								data-placement="bottom"
								data-toggle="tooltip"
								@click="activeView = 'econ'"
							>
								{{ CONFIG.vis?.econ || 'Közgazdasági nézet' }}
							</a>
						</li>
					</ul>
				</div>
			</div>

			<div class="row justify-content-center">
				<div class="col-lg-10">
					<TimeSeries
						:side="side"
						:view="activeView"
						:embedded="embedded"
					/>
				</div>
			</div>
			<div
				v-if="text"
				class="row justify-content-center mt-5"
			>
				<div class="col-lg-8 text-center">
					<VueMarkdown
						:source="text"
						:anchor-attributes="{ target: '_blank' }"
					/>
				</div>
			</div>
		</div>
	</section>
</template>

<style lang="scss" scoped>
.page-section.is-embedded {
	padding: 0rem 0;

	@media (max-width: 1000px) {
		.container {
			max-width: none;
		}
	}
}
</style>
