<script setup lang="ts">
import { h, defineAsyncComponent, computed } from 'vue'
import { Button, Tooltip, Dropdown, createListResource } from 'frappe-ui'

import { renderDialog } from '@/utils/components'
import { getTeam } from '@/data/team'
import { userCurrency } from '@/utils/format'
import { onDropServer } from './utils'
import ServerIcon from './ServerIcon.vue'
import Collapsable from '@/components/common/Collapsable.vue'

import BenchRow from './BenchRow.vue'

interface Props {
	data: any
}

const props = defineProps<Props>()

const isIndia = computed(() => getTeam().doc?.currency === 'INR')

const planPrice = (price_usd: number, price_inr: number) => {
	let price = isIndia.value ? price_inr : price_usd
	return userCurrency(price, 0)
}

const benches = createListResource({
	doctype: 'Release Group',
	pageLength: 5,
	auto: true,
	fields: [
		'name',
		'title',
		'version',
		'active_benches',
		'site_count',
		{ apps: ['app'] },
	],
	filters: { server: props.data.name },
	cache: ['benchesRes', props.data.name],
	orderBy: 'creation desc',
})

const serverActions = (server) => [
	{
		label: 'Add Bench',
		icon: LucideCirclePlus,
		onClick: () => {
			const AddBenchDialog = defineAsyncComponent(
				() => import('./AddBenchDialog.vue'),
			)
			renderDialog(
				h(AddBenchDialog, {
					server: server,
					onSuccess: () => benches.reload(),
				}),
			)
		},
	},
	{
		label: 'Visit Server',
		icon: 'external-link',
		route: `/servers/${server.name}`,
	},
	{ label: 'View Backups', icon: 'archive' },
	{
		label: 'Server Actions',
		icon: LucideSlidersVertical,
		route: `/servers/${server.name}/actions`,
	},
	{
		label: 'Drop Server',
		theme: 'red',
		icon: 'trash-2',
		onClick: () => onDropServer(server),
	},
]
</script>

<template>
	<Collapsable :key="data.name">
		<template #header="{ opened, toggle }">
			<div
				class="bordered p-2 px-4 gap-3 items-center row-grid"
				@click="toggle"
			>
				<div class="flex gap-2 items-center">
					<LucideChevronRight
						class="shrink-0 size-4 justify-self-end transition-transform duration-300"
						:class="opened ? 'rotate-90' : ''"
					/>
				</div>
				<!-- server name -->

				<div class="flex gap-3 items-center">
					<Tooltip :text="data.provider">
						<ServerIcon :provider="data.provider" class="size-5" />
					</Tooltip>

					<Tooltip text="Go to server dashboard">
						<router-link :to="`/servers/${data.name}`" class="hover:underline">
							<span class="font-medium">{{ data?.title || data?.name }}</span>
						</router-link>
					</Tooltip>
				</div>

				<div class="flex items-center gap-2">
					<div
						class="rounded-full size-2 ml-1"
						:class="data.status === 'Active' ? 'bg-surface-green-3' : 'bg-surface-red-5'"
					/>

					<span>{{ data.status }}</span>
				</div>

				<div>
					<Tooltip :hoverDelay="0" placement="bottom">
						<span class="text-ink-gray-6 text-sm">
							{{ data.vcpu }}
							vCPU, {{ Math.round(data.memory / 1024) }} GB RAM,
							{{ data.disk }}
							GB Disk
						</span>
						<template #content>
							<div class="flex flex-col gap-0.5">
								<span
									>App server:
									{{ planPrice(data.price_usd, data.price_inr) }}</span
								>
								<span v-if="data.db_plan"
									>DB server:
									{{ planPrice(data.db_plan.price_usd, data.db_plan.price_inr) }}</span
								>
							</div>
						</template>
					</Tooltip>
				</div>

				<div class="flex items-center gap-1 text-ink-gray-6">
					<LucideMapPin class="size-4" />
					<span
						>{{ data?.cluster_title }}
						{{ data?.cluster_country ? `, ${data.cluster_country}` : '' }}</span
					>
				</div>
				<Dropdown :options="serverActions(data)">
					<Button variant="ghost"><LucideEllipsis class="size-4" /></Button>
				</Dropdown>
			</div>
		</template>

		<!-- benches header -->
		<div class="row-grid px-4 pt-2 items-center text-ink-gray-5 text-sm">
			<span />
			<template v-if="benches?.data?.length">
				<span>Bench</span>
				<span>Status</span>
				<span>Version</span>
				<span>Apps</span>
			</template>

			<div v-else class="flex gap-2 items-center pb-2 col-span-4">
				<Tooltip
					text="Add benches via the more button or benches tab to start hosting sites"
					:hoverDelay="0"
				>
					<LucideAlertCircle class="size-4" />
				</Tooltip>
				<span class="text-ink-gray-5">No Benches added</span>
			</div>
			<Button variant="ghost" class="invisible pointer-events-none">
				<LucideEllipsis class="size-4" />
			</Button>
		</div>

		<BenchRow
			v-for="(bench, bench_i) in benches?.data"
			:key="bench.name"
			:bench_i="bench_i"
			:data="bench"
			:totalLength="benches?.data?.length"
			:server="data"
		/>

		<div
			v-if="benches.hasNextPage"
			class="flex px-4 py-2 border-t dark:border-outline-gray-2"
		>
			<Button
				@click="benches.next()"
				class="ml-auto"
				:loading="benches.list?.loading"
			>
				Load more
			</Button>
		</div>
	</Collapsable>
</template>

<style scoped>
.bordered {
	@apply border-b dark:border-outline-gray-2;
}

.row-grid {
	@apply grid gap-3 grid-cols-[1.5rem_1fr_0.5fr_0.5fr_0.5fr_auto];
}
</style>
