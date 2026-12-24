<script setup lang="ts">
const { ctaLabel, ctaNoteShort, comingSoon } = useLaunch()

useSeoMeta({
  title: 'Pricing — Fibermade',
  description:
    'One plan at $49 a month for the whole platform. No tiers, no per-store fees, no cut of your sales, and a 30-day free trial.',
})

const included = [
  'Free yourshop.fibermade.shop address',
  'Custom domain with SSL included',
  'Colorways, bases, patterns, kits, and merch',
  'Inventory across retail, wholesale, and shows',
  'Wholesale catalog, terms, and ordering',
  'Booth sales through the Square Point of Sale app',
  'Yarn clubs and gift cards',
  'Dye list and dyed-to-order bases',
  'Discounts and shipping labels',
  'Catalog import from Shopify',
]

const otherCosts = [
  {
    icon: 'credit-card',
    title: 'A Square account',
    body: "Required, and the free plan is all you need. Square's standard processing rates apply to your sales and their payouts go straight to your bank.",
    price: '$0/month',
  },
  {
    icon: 'truck-delivery',
    title: 'Postage on what you ship',
    body: 'Buy shipping labels right inside Fibermade. You pay the postage plus the card processing fee on that charge. Fibermade takes no markup.',
    price: 'Per label',
  },
  {
    icon: 'device-mobile',
    title: 'A card reader, if you do shows',
    body: "Your first Square magstripe reader is free. The tap-and-chip reader is $59, and the $299 terminal works without a phone. You buy them once, from Square.",
    price: '$0 · $59 · $299 one-time',
  },
  {
    icon: 'world',
    title: 'A domain, if you want one',
    body: 'Every shop gets a free yourshop.fibermade.shop address. Bring your own domain instead and Fibermade hosts it with SSL at no extra charge.',
    price: "$0 — or your registrar's fee",
  },
]

const billingFaqs = [
  {
    question: 'How does the free trial work?',
    answer:
      'You get the full product free for 30 days. A card is required to start, and your first $49 charge happens when the trial ends. Cancel any time before then and you are never charged — no email, no explanation.',
  },
  {
    question: 'Can I cancel anytime?',
    answer:
      'Yes, from inside the app through the Stripe Billing Portal. Your account stays active until the end of the period you already paid for.',
  },
  {
    question: 'What happens to my data if I leave?',
    answer:
      'Your account becomes read-only for 90 days. You can still log in and see everything, and people can browse your shop but not buy. Come back in that time and it is all still there. After 90 days we delete it, and we email you reminders before that happens.',
  },
  {
    question: 'Do you take a cut of my sales?',
    answer:
      'No. $49 is the whole bill from us — no revenue share, no per-store fees, no feature gates. Square charges its own processing rate on cards, the same as it would anywhere else.',
  },
  {
    question: 'Are there any other fees?',
    answer:
      "Not from Fibermade. The only other costs are Square's processing fees on card payments and the shipping labels you buy. A label costs the postage plus the card processing fee on that charge.",
  },
  {
    question: 'Does Fibermade handle wholesale payments?',
    answer:
      'No. Fibermade manages wholesale ordering, terms, and status. You keep the payment arrangements that already work with each store.',
  },
  {
    question: 'Who handles my subscription billing?',
    answer:
      "Stripe handles the $49, securely. Fibermade never sees your full card number. Your customers' payments are separate and run through your own Square account.",
  },
]
</script>

<template>
  <main>
    <PageHero eyebrow="Pricing" title="$49 a month">
      One plan, the whole platform. No tiers, no per-store fees, no cut of your sales, and
      a 30-day free trial to see if it is the right fit.
    </PageHero>

    <!-- The plan -->
    <div class="bg-stone-200 py-20 lg:py-28">
      <div class="mx-auto max-w-7xl px-6 lg:px-8">
        <div class="flex flex-col rounded-3xl bg-stone-50 shadow-hairline lg:flex-row">
          <div class="flex-auto p-8 lg:p-10">
            <h3 class="text-3xl/[1.2] font-semibold tracking-tight text-stone-900">
              Fibermade
            </h3>
            <p class="mt-2 text-base/[1.75] text-stone-600">
              The whole platform for a hand-dyed yarn business. One plan, no tiers, no
              surprise fees.
            </p>
            <div class="mt-4 flex items-center gap-4">
              <h4 class="flex-none text-sm/[1.5] font-semibold text-terracotta">
                What's included
              </h4>
              <div class="h-px flex-auto bg-stone-100" />
            </div>
            <ul
              class="mt-2 grid list-none grid-cols-1 gap-2 p-0 text-sm/[1.5] text-stone-600 sm:grid-cols-2"
            >
              <li v-for="item in included" :key="item" class="flex gap-3">
                <i class="ti ti-check w-5 flex-none text-xl/6 text-terracotta" aria-hidden="true" />
                {{ item }}
              </li>
            </ul>
          </div>

          <div class="w-full flex-shrink-0 p-2 lg:max-w-md">
            <div
              class="flex h-full flex-col justify-center rounded-2xl bg-stone-200 py-14 text-center shadow-[inset_0_0_0_1px_rgba(28,25,23,0.05)]"
            >
              <div class="mx-auto max-w-xs px-4">
                <p class="text-2xl/[1.3] font-semibold text-stone-600">
                  One Price, No Hidden Fees
                </p>
                <p class="mt-6 flex items-baseline justify-center gap-2">
                  <span class="text-7xl/none font-semibold tracking-tight text-stone-900">
                    $49
                  </span>
                  <span class="text-lg/[1.5] font-semibold tracking-wide text-stone-600">
                    /month
                  </span>
                </p>
                <CtaButton class="mt-8" block :waitlist="comingSoon">{{ ctaLabel }}</CtaButton>
                <p class="mt-3.5 text-center text-[15px]/[1.5] text-stone-600">
                  {{ comingSoon ? ctaNoteShort : 'Free for 30 days. Cancel before then and pay nothing.' }}
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- What else it costs -->
    <div class="bg-stone-50 py-20 lg:py-28">
      <div class="mx-auto max-w-7xl px-6 lg:px-8">
        <div class="max-w-2xl">
          <SectionHeader eyebrow="The honest math" title="What else it costs">
            Fibermade has no extra charges, but card payments and postage still cost
            something. Here is everything outside the $49 so there are no surprises.
          </SectionHeader>
        </div>
        <div class="mt-14 grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-4">
          <div
            v-for="cost in otherCosts"
            :key="cost.title"
            class="rounded-2xl bg-white p-8 shadow-hairline"
          >
            <i :class="`ti ti-${cost.icon}`" class="text-[26px]/7 text-terracotta" aria-hidden="true" />
            <h3 class="mt-4 text-xl/[1.3] font-semibold text-stone-900">{{ cost.title }}</h3>
            <p class="mt-2.5 text-base/[1.7] text-stone-600">{{ cost.body }}</p>
            <p class="mt-4 font-mono text-[13px] font-semibold text-terracotta">
              {{ cost.price }}
            </p>
          </div>
        </div>
      </div>
    </div>

    <FaqSection title="Billing questions" :items="billingFaqs" background="beige">
      Anything else about money, cancelling, or getting your data out —
      <a
        href="mailto:support@fibermade.com"
        class="font-semibold text-terracotta-deep underline underline-offset-2 hover:text-terracotta"
      >
        email us
      </a>
      and you will get a real answer.
    </FaqSection>

    <CtaBand
      title="One plan, everything included"
      body="$49/month for the whole platform — catalog, storefront, inventory, wholesale, shows, and in-person sales. No tiers, no per-store fees, and a 30-day free trial."
      :label="ctaLabel"
      :note="comingSoon ? ctaNoteShort : undefined"
      :waitlist="comingSoon"
    />
  </main>
</template>
