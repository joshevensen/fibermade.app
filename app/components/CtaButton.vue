<script setup lang="ts">
withDefaults(
  defineProps<{
    /** `primary` on light surfaces, `light` on the terracotta bands. */
    variant?: 'primary' | 'light'
    /** Fills its container instead of hugging the label. */
    block?: boolean
    /** Opens the waitlist modal instead of linking to the app's signup page. */
    waitlist?: boolean
  }>(),
  { variant: 'primary', block: false, waitlist: false },
)

const { open } = useWaitlistModal()

// Falls back to the production app, so a missing NUXT_PUBLIC_APP_URL never
// leaves the live site's main button going nowhere.
const appUrl = useRuntimeConfig().public.appUrl || 'https://my.fibermade.app'
const registerUrl = `${appUrl}/register`

const base =
  'inline-flex h-14 items-center justify-center rounded-lg px-8 text-[17px] font-semibold whitespace-nowrap'

const variants = {
  primary: 'bg-terracotta text-stone-50 shadow-cta hover:bg-terracotta-dark',
  light: 'bg-stone-50 text-stone-900 shadow-cta-light hover:bg-white',
}
</script>

<template>
  <button
    v-if="waitlist"
    type="button"
    :class="[base, variants[variant], block && 'flex w-full px-6']"
    @click="open()"
  >
    <slot />
  </button>
  <a v-else :href="registerUrl" :class="[base, variants[variant], block && 'flex w-full px-6']">
    <slot />
  </a>
</template>
