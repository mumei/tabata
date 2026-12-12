<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'

const expiresAt = Date.parse('2027-01-07T09:00:00+09:00')
const maxTimeout = 2_147_483_647
const visible = ref(false)
let expiryTimer: number | undefined

function updateVisibility() {
  window.clearTimeout(expiryTimer)
  const remaining = expiresAt - Date.now()
  visible.value = remaining > 0

  if (visible.value) {
    expiryTimer = window.setTimeout(updateVisibility, Math.min(remaining, maxTimeout))
  }
}

onMounted(() => {
  updateVisibility()
  document.addEventListener('visibilitychange', updateVisibility)
})

onBeforeUnmount(() => {
  window.clearTimeout(expiryTimer)
  document.removeEventListener('visibilitychange', updateVisibility)
})
</script>

<template>
  <section v-if="visible" class="announcement" aria-labelledby="announcement-title">
    <div class="announcement__panel">
      <div>
        <h2 id="announcement-title">年末年始の営業予定</h2>
        <p class="announcement__hours">営業時間 9:00〜15:00（水曜定休）</p>
      </div>
      <dl class="announcement__dates">
        <div>
          <dt>
            <time datetime="2026-12-26">12月26日（土）</time><wbr />〜<time datetime="2026-12-29"
              >29日（火）</time
            >
          </dt>
          <dd>営業</dd>
        </div>
        <div class="announcement__closure">
          <dt><time datetime="2026-12-30">12月30日（水）</time></dt>
          <dd>定休日</dd>
        </div>
        <div>
          <dt><time datetime="2026-12-31">12月31日（木）</time></dt>
          <dd>年内最終営業日</dd>
        </div>
        <div class="announcement__closure">
          <dt>
            <time datetime="2027-01-01">1月1日（金）</time><wbr />〜<time datetime="2027-01-05"
              >5日（火）</time
            >
          </dt>
          <dd><strong>休業</strong></dd>
        </div>
        <div class="announcement__closure">
          <dt><time datetime="2027-01-06">1月6日（水）</time></dt>
          <dd>定休日</dd>
        </div>
        <div>
          <dt><time datetime="2027-01-07T09:00:00+09:00">1月7日（木）</time></dt>
          <dd>年始営業開始</dd>
        </div>
        <div>
          <dt>
            <time datetime="2027-01-08">1月8日（金）</time><wbr />〜<time datetime="2027-01-10"
              >10日（日）</time
            >
          </dt>
          <dd>営業</dd>
        </div>
      </dl>
    </div>
  </section>
</template>

<style scoped lang="scss">
.announcement {
  padding: var(--space-lg) var(--space-md);
  background: var(--color-paper-2);
  border-block-end: var(--rule-hair) solid var(--color-rule);
}

.announcement__panel {
  display: grid;
  gap: var(--space-sm) var(--space-xl);
  max-width: 50rem;
  margin-inline: auto;
  border-inline-start: 3px solid var(--color-accent);
  padding-inline-start: var(--space-md);
}

.announcement h2 {
  color: var(--color-accent);
  font-size: var(--text-md);
}

.announcement__hours {
  font-size: var(--text-sm);
}

.announcement__dates {
  display: grid;
  gap: 0.125rem;
}

.announcement__dates > div {
  display: grid;
  grid-template-columns: minmax(0, 13em) minmax(7em, 1fr);
  gap: var(--space-xs);
  padding: 0.25rem var(--space-xs);
}

.announcement__closure {
  color: #8a251e;
  background-color: #f8e2dc;
  border-radius: var(--radius-input);
}

.announcement dt {
  font-weight: 700;
}

.announcement time {
  white-space: nowrap;
}

.announcement dd {
  margin: 0;
}

@media (max-width: 30rem) {
  .announcement {
    padding-inline-end: calc(var(--space-lg) + 4.25rem);
  }

  .announcement__dates {
    font-size: var(--text-sm);
  }

  .announcement__dates > div {
    gap: 0.25rem;
    padding-inline: 0.25rem;
  }
}

@media (max-width: 22rem) {
  .announcement__dates > div {
    grid-template-columns: minmax(0, 1fr);
    gap: 0;
  }
}

@media (min-width: 40rem) {
  .announcement {
    padding-inline: var(--space-lg);
  }

  .announcement__panel {
    grid-template-columns: auto 1fr;
    align-items: start;
  }
}
</style>
