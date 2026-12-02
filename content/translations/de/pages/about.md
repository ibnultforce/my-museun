---
title: Über das Museum
menuLabel: Über uns
description: Die Geschichte des Museums von der Markthalle zu den Galerien, was uns wichtig ist, das Gebäude, das wir pflegen, und die Menschen, die es führen.
sourceHash: h6901594d4aa8
menuOrder: 6
fonts: ["https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600&display=swap"]
---
<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-12 sm:px-8 sm:pt-16 lg:pt-20">
    <div aria-hidden="true" class="h-[7px] border-y-2 border-[#1c1a17]"></div>
    <h1 class="text-balance py-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.75rem,8.5vw,8.5rem)] font-medium uppercase leading-[0.9] tracking-[0.035em] sm:py-8">{{ page.title }}</h1>
    <div aria-hidden="true" class="h-px bg-[#1c1a17]"></div>
    <div class="grid gap-x-10 gap-y-4 pb-10 pt-6 lg:grid-cols-12 lg:pb-14 lg:pt-8">
      <p class="max-w-2xl text-pretty [font-family:Cormorant_Garamond,Georgia,serif] text-[1.45rem] font-medium leading-snug sm:text-[1.7rem] lg:col-span-7 lg:col-start-6">{{ data.copy.aboutIntro }}</p>
    </div>
  </div>
  <figure class="relative">
    <img data-photo="building" src="/assets/img/kit/portico/building.webp" alt="Die steinerne Fassade des Museums mit ihren Säulen und der breiten Freitreppe, in Schwarzweiß" width="1600" height="1100" class="block aspect-[4/3] w-full object-cover sm:aspect-[16/7]">
    <figcaption class="mx-auto -mt-10 max-w-[88rem] px-5 sm:absolute sm:inset-x-0 sm:bottom-10 sm:mt-0 sm:flex sm:justify-end sm:px-8">
      <span class="relative block max-w-xs border-l-2 border-brand bg-[#fbf9f4] px-4 py-3 text-[0.8rem] leading-snug text-[#57514a] shadow-[0_20px_40px_-28px_rgb(28_26_23/0.6)]"><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.15rem] font-semibold italic text-[#1c1a17]">{{ site.name }}</span>{{ data.copy.buildingCaption }}</span>
    </figcaption>
  </figure>
</section>

<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto grid max-w-[88rem] gap-12 px-5 py-20 sm:px-8 sm:py-28 lg:grid-cols-12 lg:gap-10">
    <div class="lg:col-span-4">
      <div class="lg:sticky lg:top-32">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">1</span>Unsere Geschichte</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,4.6vw,4.2rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.historyTitle }}</h2>
      </div>
    </div>
    <ol class="relative border-t-4 border-double border-[#1c1a17] lg:col-span-8">
      {{# each data.history.items }}
      <li {{# if sample }}data-sample{{/ if }} class="grid gap-x-10 gap-y-3 border-b border-[#1c1a17]/20 py-9 sm:grid-cols-[10rem_minmax(0,1fr)] lg:grid-cols-[13rem_minmax(0,1fr)]">
        <p class="[font-family:Cormorant_Garamond,Georgia,serif] text-[4rem] font-medium leading-[0.85] tracking-[-0.02em] text-brand sm:text-[4.6rem] lg:text-[5.5rem]">{{ year }}</p>
        <div class="sm:pt-2">
          <h3 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.9rem] font-medium italic leading-tight">{{ title }}</h3>
          <p class="mt-3 max-w-xl text-[1.02rem] leading-relaxed text-[#57514a]">{{ text }}</p>
        </div>
      </li>
      {{/ each }}
    </ol>
  </div>
</section>

<section class="lining-nums bg-[#e6dfd1] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28">
    <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">2</span>Grundsätze</p>
    <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.valuesTitle }}</h2>
    <ol class="mt-12 grid border-y-4 border-double border-[#1c1a17] md:grid-cols-3">
      {{# each data.values.items }}
      <li {{# if sample }}data-sample{{/ if }} class="border-[#1c1a17]/20 py-9 max-md:border-b max-md:last:border-b-0 md:border-r md:px-8 md:first:pl-0 md:last:border-r-0 md:last:pr-0">
        <span aria-hidden="true" class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[4.5rem] font-medium italic leading-none text-brand">{{ @number }}</span>
        <h3 class="mt-5 [font-family:Cormorant_Garamond,Georgia,serif] text-[2rem] font-semibold leading-tight">{{ title }}</h3>
        <p class="mt-3 text-[1.02rem] leading-relaxed text-[#57514a]">{{ text }}</p>
      </li>
      {{/ each }}
    </ol>
  </div>
</section>

<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto grid max-w-[88rem] items-center gap-12 px-5 py-20 sm:px-8 sm:py-28 lg:grid-cols-12 lg:gap-10">
    <div class="lg:col-span-6 lg:col-start-1 lg:row-start-1">
      <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">3</span>Stein, Eisen und Glas</p>
      <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.buildingTitle }}</h2>
      <p class="mt-6 max-w-lg text-pretty [font-family:Cormorant_Garamond,Georgia,serif] text-[1.55rem] font-medium leading-snug">{{ data.copy.buildingText }}</p>
      <a href="/visit.html" class="group mt-9 inline-flex min-h-11 items-center gap-3 border-b-2 border-brand text-[0.75rem] font-semibold uppercase tracking-[0.18em] text-[#1c1a17] no-underline transition-colors hover:text-brand">Finden Sie sich zurecht <span aria-hidden="true" class="transition-transform group-hover:translate-x-1">→</span></a>
    </div>
    <figure class="mx-auto w-full max-w-md lg:col-span-4 lg:col-start-8 lg:max-w-none">
      <div class="bg-[#fbf9f4] p-3 shadow-[0_1px_0_rgb(28_26_23/0.08),0_30px_60px_-36px_rgb(28_26_23/0.55)] sm:p-5">
        <img data-photo="staircase" src="/assets/img/kit/portico/staircase.webp" alt="Eine geschwungene Steintreppe mit eisernem Geländer unter einem Glasdach, in Schwarzweiß" width="1000" height="1400" loading="lazy" class="block aspect-[5/7] w-full object-cover ring-1 ring-[#1c1a17]/10">
      </div>
    </figure>
  </div>
</section>

<section class="lining-nums bg-[#1c1a17] text-[#f2ede3] [&_:focus-visible]:outline-[#f2ede3]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28">
    <div class="grid gap-6 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#b8ad99]"><span aria-hidden="true" class="grid size-7 place-items-center bg-[#cdb06e] [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-[#1c1a17]">4</span>Team</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.teamTitle }}</h2>
      </div>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-[#b8ad99] lg:col-span-5 lg:pb-2">{{ data.copy.teamText }}</p>
    </div>
    <ul class="mt-12 grid border-t border-[#f2ede3]/25 sm:grid-cols-2 lg:grid-cols-3">
      {{# each data.team.items }}
      <li {{# if sample }}data-sample{{/ if }} class="flex items-center gap-5 border-b border-[#f2ede3]/15 py-6 sm:pr-6">
        <span aria-hidden="true" class="grid size-14 shrink-0 place-items-center border border-[#cdb06e]/60 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.35rem] font-semibold tracking-[0.06em] text-[#cdb06e]">{{ initials }}</span>
        <p><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.6rem] font-medium leading-tight">{{ name }}</span><span class="mt-1 block text-[0.66rem] font-semibold uppercase tracking-[0.22em] text-[#b8ad99]">{{ role }}</span></p>
      </li>
      {{/ each }}
    </ul>
  </div>
</section>

<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-20 sm:px-8 sm:pt-28">
    <div class="grid items-end gap-10 border-y border-[#1c1a17] py-12 lg:grid-cols-12 lg:py-16">
      <div class="lg:col-span-7">
        <h2 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.4rem)] font-medium uppercase leading-[0.92] tracking-[0.03em]">{{ data.copy.governanceTitle }}</h2>
        <p class="mt-6 max-w-xl text-[1.05rem] leading-relaxed text-[#57514a]">{{ data.copy.governanceText }}</p>
      </div>
      <div class="flex flex-col gap-3 lg:col-span-4 lg:col-start-9">
        {{# if site.contact.email }}<a href="mailto:{{ site.contact.email }}?subject=A%20copy%20of%20your%20annual%20report" class="group/b inline-flex min-h-12 items-center justify-between gap-3 bg-brand px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-white no-underline transition-colors hover:bg-[#1c1a17]">Jahresbericht anfordern <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{/ if }}
        <a href="/support.html" class="group/b inline-flex min-h-12 items-center justify-between gap-3 border border-[#1c1a17] px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-[#1c1a17] no-underline transition-colors hover:bg-[#1c1a17] hover:text-[#f2ede3]">Unterstützen Sie das Museum <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>
      </div>
    </div>
  </div>
</section>
