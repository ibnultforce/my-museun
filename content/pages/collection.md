---
title: The collection
menuLabel: Collection
description: What the museum collects, highlights from the galleries and stores, and how to research the collection or offer us an object.
url: /collection.html
menuOrder: 3
fonts: ["https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600&display=swap"]
---
<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-12 sm:px-8 sm:pt-16 lg:pt-20">
    <div aria-hidden="true" class="h-[7px] border-y-2 border-[#1c1a17]"></div>
    <h1 class="text-balance py-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.75rem,8.5vw,8.5rem)] font-medium uppercase leading-[0.9] tracking-[0.035em] sm:py-8">{{ page.title }}</h1>
    <div aria-hidden="true" class="h-px bg-[#1c1a17]"></div>
    <div class="grid gap-x-10 gap-y-4 pt-6 lg:grid-cols-12 lg:pt-8">
      <p class="max-w-2xl text-pretty [font-family:Cormorant_Garamond,Georgia,serif] text-[1.45rem] font-medium leading-snug sm:text-[1.7rem] lg:col-span-7 lg:col-start-6">{{ data.copy.collectionIntro }}</p>
    </div>
    <dl class="mt-10 grid border-t border-[#1c1a17]/30 sm:grid-cols-3">
      {{# each data.figures.items }}
      <div {{# if sample }}data-sample{{/ if }} class="flex flex-col-reverse border-[#1c1a17]/20 py-8 max-sm:border-b sm:border-r sm:px-8 sm:first:pl-0 sm:last:border-r-0">
        <dt class="mt-2 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">{{ label }}</dt>
        <dd class="[font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(3.6rem,7vw,6.5rem)] font-medium leading-[0.9] tracking-[-0.02em]">{{ value }}</dd>
      </div>
      {{/ each }}
    </dl>
  </div>
</section>

<section class="lining-nums bg-[#e6dfd1] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28">
    <div class="grid gap-6 border-b-4 border-double border-[#1c1a17] pb-8 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">1</span>Collecting areas</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.areasTitle }}</h2>
      </div>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-[#57514a] lg:col-span-5 lg:pb-2">{{ data.copy.areasText }}</p>
    </div>
    <ol>
      {{# each data.areas.items }}
      <li {{# if sample }}data-sample{{/ if }} class="grid grid-cols-[2.75rem_minmax(0,1fr)] gap-x-4 gap-y-3 border-b border-[#1c1a17]/20 py-8 md:grid-cols-[4.5rem_minmax(0,1fr)_minmax(0,1fr)] md:gap-x-8 lg:grid-cols-[5rem_minmax(0,1.15fr)_minmax(0,1fr)_11rem] lg:items-baseline">
        <span aria-hidden="true" class="pt-1 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.3rem] font-semibold text-brand md:text-[1.6rem]">{{ @padded }}</span>
        <h3 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2rem,4vw,3.3rem)] font-medium leading-none tracking-[-0.01em]">{{ name }}</h3>
        <p class="col-start-2 max-w-lg text-[1rem] leading-relaxed text-[#57514a] md:col-start-auto">{{ text }}</p>
        <p class="col-start-2 text-[0.68rem] font-semibold uppercase tracking-[0.24em] md:col-start-3 lg:col-start-auto lg:text-right">{{ count }}</p>
      </li>
      {{/ each }}
    </ol>
  </div>
</section>

<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28">
    <div class="grid gap-6 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">2</span>On display</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.highlightsTitle }}</h2>
      </div>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-[#57514a] lg:col-span-5 lg:pb-2">{{ data.copy.highlightsText }}</p>
    </div>
    <ul class="mt-14 grid items-start gap-x-8 gap-y-16 sm:grid-cols-2 lg:mt-20 lg:grid-cols-6 lg:gap-x-12 lg:gap-y-20">
      {{# each data.objects.items }}
      <li {{# if sample }}data-sample{{/ if }} class="lg:col-span-2 lg:first:col-span-3 lg:nth-2:col-span-3 lg:nth-2:mt-24">
        <figure>
          <div class="bg-[#fbf9f4] p-[6%] shadow-[0_1px_0_rgb(28_26_23/0.08),0_30px_60px_-36px_rgb(28_26_23/0.6)]">
            <img data-photo="{{ slug }}" src="{{ image }}" alt="{{ imageAlt }}" width="{{ width }}" height="{{ height }}" loading="lazy" class="block h-auto w-full ring-1 ring-[#1c1a17]/10">
          </div>
          <figcaption class="mt-6 grid gap-4">
            <span class="block border-l-2 border-brand pl-4 text-[0.8rem] leading-snug text-[#57514a]">
              <span class="block text-[0.62rem] font-semibold uppercase tracking-[0.22em] text-brand">No. {{ @number }}</span>
              <span class="mt-1.5 block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.35rem] font-semibold italic leading-tight text-[#1c1a17]">{{ title }}</span>
              <span class="mt-1 block">{{ maker }}, {{ date }}</span>
              <span class="block">{{ medium }}</span>
              <span class="mt-1.5 block text-[0.62rem] font-semibold uppercase tracking-[0.18em] tabular-nums">{{ number }}</span>
            </span>
            <span class="block">
              <span class="block text-[1rem] leading-relaxed text-[#57514a]">{{ story }}</span>
              <span class="mt-4 flex items-center gap-2.5 text-[0.66rem] font-semibold uppercase tracking-[0.22em]"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>See it in {{ where }}</span>
            </span>
          </figcaption>
        </figure>
      </li>
      {{/ each }}
    </ul>
  </div>
</section>

<section class="lining-nums bg-[#1c1a17] text-[#f2ede3] [&_:focus-visible]:outline-[#f2ede3]">
  <div class="mx-auto grid max-w-[88rem] gap-12 px-5 py-20 sm:px-8 sm:py-28 lg:grid-cols-12 lg:gap-10">
    <div class="lg:col-span-5">
      <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#b8ad99]"><span aria-hidden="true" class="grid size-7 place-items-center bg-[#cdb06e] [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-[#1c1a17]">3</span>Research</p>
      <h2 class="mt-6 text-balance [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,4.6vw,4.2rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.researchTitle }}</h2>
      <p class="mt-6 max-w-md text-[1.05rem] leading-relaxed text-[#b8ad99]">{{ data.copy.researchText }}</p>
    </div>
    <ul class="border-t border-[#f2ede3]/20 lg:col-span-6 lg:col-start-7">
      <li>{{# if site.contact.email }}<a href="mailto:{{ site.contact.email }}?subject=Identifying%20an%20object" class="group flex min-h-20 items-center justify-between gap-6 border-b border-[#f2ede3]/20 py-5 text-[#f2ede3] no-underline">{{ else }}<a href="/contact.html" class="group flex min-h-20 items-center justify-between gap-6 border-b border-[#f2ede3]/20 py-5 text-[#f2ede3] no-underline">{{/ if }}<span><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.7rem] font-medium leading-tight group-hover:text-[#cdb06e]">Ask about an object</span><span class="mt-1 block text-[0.95rem] text-[#b8ad99]">Send us a photograph and we’ll tell you what we can.</span></span><span aria-hidden="true" class="text-xl text-[#cdb06e] transition-transform group-hover:translate-x-1">→</span></a></li>
      <li>{{# if site.contact.email }}<a href="mailto:{{ site.contact.email }}?subject=Visiting%20the%20stores" class="group flex min-h-20 items-center justify-between gap-6 border-b border-[#f2ede3]/20 py-5 text-[#f2ede3] no-underline">{{ else }}<a href="/contact.html" class="group flex min-h-20 items-center justify-between gap-6 border-b border-[#f2ede3]/20 py-5 text-[#f2ede3] no-underline">{{/ if }}<span><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.7rem] font-medium leading-tight group-hover:text-[#cdb06e]">Visit the stores</span><span class="mt-1 block text-[0.95rem] text-[#b8ad99]">See objects that aren’t on display, by appointment.</span></span><span aria-hidden="true" class="text-xl text-[#cdb06e] transition-transform group-hover:translate-x-1">→</span></a></li>
      <li>{{# if site.contact.email }}<a href="mailto:{{ site.contact.email }}?subject=Using%20your%20images" class="group flex min-h-20 items-center justify-between gap-6 border-b border-[#f2ede3]/20 py-5 text-[#f2ede3] no-underline">{{ else }}<a href="/contact.html" class="group flex min-h-20 items-center justify-between gap-6 border-b border-[#f2ede3]/20 py-5 text-[#f2ede3] no-underline">{{/ if }}<span><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.7rem] font-medium leading-tight group-hover:text-[#cdb06e]">Use our photographs</span><span class="mt-1 block text-[0.95rem] text-[#b8ad99]">Pictures of the collection for books, talks and study.</span></span><span aria-hidden="true" class="text-xl text-[#cdb06e] transition-transform group-hover:translate-x-1">→</span></a></li>
    </ul>
  </div>
</section>

<section id="offering" class="lining-nums scroll-mt-24 bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-20 sm:px-8 sm:pt-28">
    <div class="grid gap-6 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">4</span>Gifts to the collection</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.offerTitle }}</h2>
      </div>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-[#57514a] lg:col-span-5 lg:pb-2">{{ data.copy.offerText }}</p>
    </div>
    <ol class="mt-12 grid border-y-4 border-double border-[#1c1a17] md:grid-cols-3">
      <li class="border-[#1c1a17]/20 py-8 max-md:border-b md:border-r md:pr-8"><span aria-hidden="true" class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[4.5rem] font-medium italic leading-none text-brand">1</span><p class="mt-4 text-[1.05rem] leading-relaxed">{{ data.copy.offerStep1 }}</p></li>
      <li class="border-[#1c1a17]/20 py-8 max-md:border-b md:border-r md:px-8"><span aria-hidden="true" class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[4.5rem] font-medium italic leading-none text-brand">2</span><p class="mt-4 text-[1.05rem] leading-relaxed">{{ data.copy.offerStep2 }}</p></li>
      <li class="py-8 md:pl-8"><span aria-hidden="true" class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[4.5rem] font-medium italic leading-none text-brand">3</span><p class="mt-4 text-[1.05rem] leading-relaxed">{{ data.copy.offerStep3 }}</p></li>
    </ol>
    <div class="flex flex-col gap-4 pt-6 sm:flex-row sm:items-center sm:justify-end">
      {{# if site.contact.email }}<a href="mailto:{{ site.contact.email }}?subject=Offering%20an%20object" class="group/b inline-flex min-h-12 items-center justify-between gap-6 bg-brand px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-white no-underline transition-colors hover:bg-[#1c1a17]">Tell us about your object <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{ else }}<a href="/contact.html" class="group/b inline-flex min-h-12 items-center justify-between gap-6 bg-brand px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-white no-underline transition-colors hover:bg-[#1c1a17]">Tell us about your object <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{/ if }}
    </div>
  </div>
</section>
