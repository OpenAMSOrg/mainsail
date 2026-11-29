<template>
    <div class="ams-reset" data-setting="ams_reset" :data-state="reset.state">
        <div class="reset-head">
            <span class="reset-title">{{ reset.title }}</span>
            <span v-if="reset.progress" class="reset-progress">{{ reset.progress }}</span>
        </div>
        <p class="reset-text" :class="{ problem }" role="status">{{ reset.text }}</p>
        <ul v-if="reset.units.length" class="units">
            <li
                v-for="u in reset.units"
                :key="u.id"
                :data-unit="u.id"
                :data-back="String(u.back)"
                :class="{ back: u.back }">
                {{ u.text }}
            </li>
        </ul>
        <action-row v-if="reset.action" :action="reset.action" />
    </div>
</template>

<script lang="ts">
import { Component, Prop, Vue } from 'vue-property-decorator'
import type { ViewAmsReset } from '../logic/index'
import ActionRow from './ActionRow.vue'

/** The AMS numbering reset (C2 4.11): every AMS behind a Cortex Bridge at
 *  once. The core offers it only where the bridge can and no print runs, and
 *  composes its text, each AMS back or not, and the one action: Reset AMS IDs
 *  with its confirm, or Restart Klipper once every AMS is back. Drawn in the
 *  settings, and at the top of the panel while a reset runs. */
@Component({ components: { ActionRow } })
export default class AmsResetCard extends Vue {
    @Prop({ required: true }) readonly reset!: ViewAmsReset

    /** A refusal or a failure reads as one. */
    get problem(): boolean {
        return this.reset.state === 'refused' || this.reset.state === 'failed'
    }
}
</script>

<style lang="scss" scoped>
@use '../tokens' as *;

.reset-head {
    display: flex;
    align-items: baseline;
    gap: 8px;
}

.reset-title {
    font-size: 13px;
    font-weight: 600;
    line-height: 1.3;
}

.reset-progress {
    margin-left: auto;
    font-size: var(--oams-fs-meta);
    color: var(--oams-text-muted);
    white-space: nowrap;
}

.reset-text {
    font-size: var(--oams-fs-meta);
    color: var(--oams-text-muted);
    line-height: 1.35;

    &.problem {
        color: var(--oams-error);
    }
}

.units {
    list-style: none;
    margin: 4px 0 2px;
    padding: 0 0 0 2px;
    font-family: var(--oams-font-mono);
    font-size: var(--oams-fs-meta);
    color: var(--oams-text-muted);
    line-height: 1.5;

    li.back {
        color: inherit;
    }
}
</style>
