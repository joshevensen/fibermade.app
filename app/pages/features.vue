<script setup lang="ts">
const { ctaLabel, ctaNoteShort, comingSoon } = useLaunch()

useSeoMeta({
  title: 'Features — Fibermade',
  description:
    'Catalog, storefront, inventory, wholesale, shows, and in-person sales — the whole business in one place, in the language the fiber community already uses.',
})

const storefront = [
  {
    icon: 'world',
    title: 'Free address or your own domain',
    body: 'Launch on yourshop.fibermade.shop today and point your own domain at it whenever you are ready. SSL is included either way.',
  },
  {
    icon: 'file-text',
    title: 'Policies written for you',
    body: 'Answer a few questions about processing time and returns, and Fibermade writes the policy from a vetted template so you are not drafting legal language.',
  },
  {
    icon: 'filter',
    title: 'Easy to find the right skein',
    body: 'Shoppers can sort your shop, filter yarn by color and technique, and browse by collection. You choose which sections show on your home page, and in what order.',
  },
  {
    icon: 'repeat',
    title: 'Yarn clubs and gift cards',
    body: 'Run a yarn club with contents you pick for each box, and automatic retries when a card is declined. Sell gift cards in amounts you set, or let the buyer choose.',
  },
]

const catalog = [
  {
    icon: 'palette',
    title: 'Colorways stay central',
    body: 'Photograph, describe, and merchandise the colorways people ask for by name instead of hiding them behind generic product records.',
  },
  {
    icon: 'box',
    title: 'Bases and skeins stay connected',
    body: 'Define bases once with materials, weights, and yardage. Every colorway dyed on that base becomes a skein you can price and count.',
  },
  {
    icon: 'packages',
    title: 'More than yarn',
    body: 'Sell PDF patterns, kits, and merch beside your yarn. Patterns are downloads, so they never ask for a stock count or a shipping box.',
  },
]

const wholesale = [
  {
    icon: 'users',
    title: 'One account per store, not per creator',
    body: 'A store owner who carries several Fibermade dyers browses and orders from all of them in one place.',
  },
  {
    icon: 'shopping-cart',
    title: 'Draft, send, track',
    body: 'Stores build an order over days and send it when it is ready. You accept it, fulfill it, and mark it delivered, and the store gets an email at each step.',
  },
  {
    icon: 'needle',
    title: 'Orders that fit your dye pots',
    body: 'Set how many skeins of a colorway fit in a pan, and stores order in that multiple. Each store sees its own minimum and how close it is to meeting it.',
  },
]

const rest = [
  {
    icon: 'layout-grid',
    title: 'Real inventory',
    body: 'One count per skein, shared by your shop, your wholesale orders, and the booth. Accept a wholesale order and those skeins are held for that store.',
  },
  {
    icon: 'list-check',
    title: 'A dye list that writes itself',
    body: 'See how many skeins of each colorway to dye on each base to fill the orders you have. Recipes and notes stay with the colorway.',
  },
  {
    icon: 'clock',
    title: 'Dyed to order',
    body: 'Mark a base as dyed to order and your shop keeps selling it at zero stock, with your lead time. Those skeins land on your dye list.',
  },
  {
    icon: 'device-mobile',
    title: 'Sell at the booth',
    body: 'Ring up sales in the Square Point of Sale app. Fibermade keeps its products, prices, and stock up to date, and brings each sale back as an order.',
  },
  {
    icon: 'calendar-event',
    title: 'Shows your customers can find',
    body: 'Add a show once and it appears on your shop\'s shows page. In the last 30 days before it starts, a "See us at" bar tells every visitor.',
  },
  {
    icon: 'tag',
    title: 'Discounts for knitters',
    body: 'Take a little off every skein when someone buys a sweater quantity. Offer free shipping over an amount, or a welcome code. The cart tells shoppers how close they are.',
  },
  {
    icon: 'truck-delivery',
    title: 'Shipping labels',
    body: 'Charge flat rates or live USPS rates at checkout, then buy the label from the order. Your customer gets the tracking by email.',
  },
  {
    icon: 'help-circle',
    title: 'Questions and inquiries',
    body: 'Your shop has an FAQ, a contact form, and a wholesale inquiry form, and the messages come to your own email.',
  },
  {
    icon: 'dashboard',
    title: 'Traffic you can read',
    body: 'See how many people visit, where they come from, which pages they look at, and how many visits turn into orders.',
  },
]
</script>

<template>
  <main>
    <PageHero eyebrow="Features" title="Built for fiber">
      Catalog, storefront, inventory, wholesale, shows, and in-person sales — the whole
      business in one place, in the language the fiber community already uses.
      <template #cta>
        <CtaButton :waitlist="comingSoon">{{ ctaLabel }}</CtaButton>
        <span class="text-[15px]/[1.6] text-stone-500">
          30-day free trial, then $49/month
        </span>
      </template>
    </PageHero>

    <!-- Your storefront -->
    <div class="overflow-hidden bg-stone-200 py-20 lg:py-28">
      <div class="mx-auto max-w-7xl px-6 lg:px-8">
        <div class="grid grid-cols-1 items-center gap-16 lg:grid-cols-2">
          <div>
            <SectionHeader eyebrow="Your storefront" title="A shop that looks like you">
              A public shop on your own domain with your logo, your colors, and your heading
              font. Big photography, one clear call to action, and a single-page guest
              checkout — the layout decisions are already made, and made for yarn.
            </SectionHeader>
            <dl class="mt-9 flex flex-col gap-7 text-base/[1.75] text-stone-600">
              <IconFeature
                v-for="item in storefront"
                :key="item.title"
                :icon="item.icon"
                :title="item.title"
                variant="inline"
              >
                {{ item.body }}
              </IconFeature>
            </dl>
          </div>
          <PlaceholderImage
            src="/screenshots/bad-frog-storefront.png"
            alt="The Bad Frog Yarn Co storefront, showing the hero and featured colorways"
            label="REPLACE — STOREFRONT"
            brief="A live Fibermade storefront: shop home page with the hero and a colorway grid, ideally desktop and phone side by side. Show two different moods/palettes if you can — it proves the shop looks like the dyer, not like Fibermade."
            :placeholder="false"
          />
        </div>
      </div>
    </div>

    <!-- Fiber catalog -->
    <div class="bg-stone-50 py-20 lg:py-28">
      <div class="mx-auto max-w-7xl px-6 lg:px-8">
        <div class="grid grid-cols-1 items-center gap-16 lg:grid-cols-2">
          <PlaceholderImage
            class="order-2 lg:order-1"
            src="/screenshots/colorways-screenshot.png"
            alt="The Fibermade colorways screen"
            label="KEEP — COLORWAYS SCREEN"
            brief="This one is fine as a real product screenshot — just retake it with a full, photographed catalog rather than sparse seed data. Overlay is here only to mark it for a refresh."
            :placeholder="false"
          />
          <div class="order-1 lg:order-2">
            <SectionHeader eyebrow="Fiber catalog" title="Colorways first">
              Your catalog is organized the way you talk about it: colorways on bases, dyed
              into skeins, gathered into collections your customers recognize.
            </SectionHeader>
            <dl class="mt-9 flex flex-col gap-7 text-base/[1.75] text-stone-600">
              <IconFeature
                v-for="item in catalog"
                :key="item.title"
                :icon="item.icon"
                :title="item.title"
                variant="inline"
              >
                {{ item.body }}
              </IconFeature>
            </dl>
          </div>
        </div>
      </div>
    </div>

    <!-- Wholesale -->
    <div class="bg-stone-200 py-20 lg:py-28">
      <div class="mx-auto max-w-7xl px-6 lg:px-8">
        <div class="grid grid-cols-1 items-center gap-16 lg:grid-cols-2">
          <div>
            <SectionHeader eyebrow="Wholesale" title="Terms attached to the order">
              Invite the stores you sell to, publish a wholesale catalog, and let them build
              an order at their own pace. Every store has its own discount, minimum, lead
              time, and payment terms — so you stop digging them out of old emails.
            </SectionHeader>
            <dl class="mt-9 flex flex-col gap-7 text-base/[1.75] text-stone-600">
              <IconFeature
                v-for="item in wholesale"
                :key="item.title"
                :icon="item.icon"
                :title="item.title"
                variant="inline"
              >
                {{ item.body }}
              </IconFeature>
            </dl>
          </div>
          <PlaceholderImage
            src="/screenshots/wholesale-order-screenshot.png"
            alt="The Fibermade wholesale order screen"
            label="REPLACE — WHOLESALE ORDER"
            brief="The wholesale order detail screen with a realistic order on it: a named store, several colorways and bases, quantities, the store's terms and discount visible, and a status. This is the screen that sells wholesale — a dashboard is too abstract."
            :placeholder="false"
          />
        </div>
      </div>
    </div>

    <!-- And the rest of the job -->
    <div class="bg-stone-50 py-20 lg:py-28">
      <div class="mx-auto max-w-7xl px-6 lg:px-8">
        <div class="max-w-2xl">
          <SectionHeader title="And the rest of the job">
            The work that currently lives in spreadsheets, inboxes, a payment app, and
            memory.
          </SectionHeader>
        </div>
        <dl
          class="mt-14 grid grid-cols-1 gap-x-8 gap-y-12 text-base/[1.75] sm:grid-cols-2 lg:grid-cols-3"
        >
          <IconFeature
            v-for="item in rest"
            :key="item.title"
            :icon="item.icon"
            :title="item.title"
          >
            {{ item.body }}
          </IconFeature>
        </dl>
        <div class="mt-14 flex flex-wrap items-center gap-6">
          <CtaButton :waitlist="comingSoon">{{ ctaLabel }}</CtaButton>
          <span class="text-[15px]/[1.6] text-stone-500">
            Import from Shopify and be open in an afternoon.
          </span>
        </div>
      </div>
    </div>

    <CtaBand
      title="Work in fiber language"
      body="$49/month for the whole platform — catalog, storefront, inventory, wholesale, shows, and in-person sales."
      :label="ctaLabel"
      :note="comingSoon ? ctaNoteShort : 'Try it free for 30 days. Cancel anytime before then and you are never charged.'"
      :waitlist="comingSoon"
    />
  </main>
</template>
