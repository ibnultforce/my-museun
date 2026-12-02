---
title: Small Hours
description: Small Hours, our exhibition about the town after dark: the night workers, late dancers and stargazers, told through objects, photographs and voices.
url: /small-hours.html
fonts: ["https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600&display=swap"]
---
<section class="lining-nums relative isolate overflow-hidden bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto grid max-w-[88rem] items-center gap-14 px-5 pb-20 pt-10 sm:px-8 sm:pt-14 lg:grid-cols-12 lg:gap-10 lg:pb-28">
    <div class="lg:col-span-7">
      <nav aria-label="Breadcrumb" class="text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">
        <ol class="flex flex-wrap items-center gap-2">
          <li><a href="/exhibitions.html" class="inline-flex min-h-11 items-center text-[#57514a] no-underline hover:text-brand">Exhibitions</a></li>
          <li aria-hidden="true">/</li>
          <li aria-current="page" class="text-[#1c1a17]">{{ data.showing.items.0.title }}</li>
        </ol>
      </nav>
      <div aria-hidden="true" class="mt-4 h-[7px] border-y-2 border-[#1c1a17]"></div>
      <p class="mt-8 flex items-center gap-2.5 text-[0.68rem] font-semibold uppercase tracking-[0.26em] text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Exhibition · now showing</p>
      <h1 class="mt-5 text-balance [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(4rem,12vw,11rem)] font-medium italic leading-[0.82] tracking-[-0.025em]">{{ data.showing.items.0.title }}</h1>
      <p class="mt-6 max-w-2xl text-pretty [font-family:Cormorant_Garamond,Georgia,serif] text-[1.7rem] font-medium leading-snug text-[#57514a] sm:text-[2.1rem]">{{ data.showing.items.0.subtitle }}</p>
      <dl class="mt-10 grid border-y border-[#1c1a17] sm:grid-cols-3">
        <div class="border-[#1c1a17]/20 py-4 max-sm:border-b sm:border-r sm:pr-5"><dt class="text-[0.64rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">Dates</dt><dd class="mt-1.5 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.35rem] font-semibold leading-tight">{{ data.showing.items.0.dates }}</dd></div>
        <div class="border-[#1c1a17]/20 py-4 max-sm:border-b sm:border-r sm:px-5"><dt class="text-[0.64rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">Where</dt><dd class="mt-1.5 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.35rem] font-semibold leading-tight">{{ data.showing.items.0.place }}</dd></div>
        <div class="py-4 sm:pl-5"><dt class="text-[0.64rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">Admission</dt><dd class="mt-1.5 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.35rem] font-semibold leading-tight">{{ data.showing.items.0.price }}</dd></div>
      </dl>
      <div class="mt-9 flex flex-wrap items-center gap-x-8 gap-y-4">
        <a href="/visit.html" class="group/b inline-flex min-h-12 items-center gap-3 bg-brand px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-white no-underline transition-colors hover:bg-[#1c1a17]">Plan your visit <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>
        <a href="/whats-on.html" class="group/b inline-flex min-h-11 items-center gap-3 border-b-2 border-brand text-[0.75rem] font-semibold uppercase tracking-[0.18em] text-[#1c1a17] no-underline transition-colors hover:text-brand">Talks and late openings <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>
      </div>
    </div>
    <div class="relative mx-auto w-full max-w-md lg:col-span-4 lg:col-start-9 lg:max-w-none">
      <span aria-hidden="true" class="absolute -inset-x-3 top-0 z-10 flex h-1.5 items-center justify-between bg-[#1c1a17]"><span class="-ml-1.5 size-3 rounded-full bg-[#1c1a17]"></span><span class="-mr-1.5 size-3 rounded-full bg-[#1c1a17]"></span></span>
      <div class="mt-1.5 flex h-[30rem] overflow-hidden bg-brand [clip-path:polygon(0_0,100%_0,100%_100%,50%_calc(100%-2rem),0_100%)] sm:h-[40rem] lg:h-[44rem]">
        <p class="flex w-16 shrink-0 justify-center pb-14 pt-7 text-[0.66rem] font-semibold uppercase tracking-[0.34em] text-white [writing-mode:vertical-rl]">{{ data.showing.items.0.dates }}</p>
        <img data-photo="small-hours" src="{{ data.showing.items.0.image }}" alt="{{ data.showing.items.0.imageAlt }}" width="1000" height="1600" class="min-w-0 flex-1 object-cover">
      </div>
    </div>
  </div>
</section>

<section class="lining-nums bg-[#e6dfd1] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28 lg:py-32">
    <div class="grid gap-14 lg:grid-cols-12 lg:gap-10">
      <p class="text-pretty [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(1.75rem,3.3vw,2.9rem)] font-medium leading-[1.18] first-letter:float-left first-letter:mr-3 first-letter:mt-1 first-letter:text-[3.6em] first-letter:font-semibold first-letter:leading-[0.78] first-letter:text-brand lg:col-span-8">{{ data.exhibition.intro }}</p>
      <div class="grid content-start gap-6 text-[1.02rem] leading-relaxed text-[#57514a] lg:col-span-4 lg:pt-3">
        <p>{{ data.exhibition.wallText1 }}</p>
        <p>{{ data.exhibition.wallText2 }}</p>
      </div>
    </div>
    <figure class="mt-16 grid gap-6 border-t-4 border-double border-[#1c1a17] pt-10 lg:mt-24 lg:grid-cols-12 lg:gap-10">
      <p aria-hidden="true" class="[font-family:Cormorant_Garamond,Georgia,serif] text-[7rem] font-semibold leading-[0.6] text-brand lg:col-span-2 lg:text-right lg:text-[10rem]">“</p>
      <div class="lg:col-span-9">
        <blockquote class="text-balance [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2rem,4.2vw,3.6rem)] font-medium italic leading-[1.08] tracking-[-0.01em]">{{ data.exhibition.quote }}</blockquote>
        <figcaption class="mt-6 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">{{ data.exhibition.quoteBy }}</figcaption>
      </div>
    </figure>
  </div>
</section>

<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28">
    <div class="grid gap-6 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">1</span>The route</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.exhibition.roomsTitle }}</h2>
      </div>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-[#57514a] lg:col-span-5 lg:pb-2">{{ data.exhibition.roomsText }}</p>
    </div>
    <ol class="relative mt-14 grid gap-12 before:absolute before:bottom-2 before:left-[1.1rem] before:top-2 before:w-px before:bg-[#1c1a17]/30 before:content-[''] md:grid-cols-2 md:gap-x-10 md:before:hidden lg:mt-20 lg:grid-cols-4 lg:gap-8 lg:before:block lg:before:inset-x-0 lg:before:bottom-auto lg:before:left-0 lg:before:top-[1.1rem] lg:before:h-px lg:before:w-auto">
      {{# each data.rooms.items }}
      <li {{# if sample }}data-sample{{/ if }} class="relative pl-16 md:pl-0">
        <span aria-hidden="true" class="absolute left-0 top-0 grid size-9 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[1.2rem] font-semibold text-white ring-8 ring-[#f2ede3] md:relative">{{ @number }}</span>
        <p class="text-[0.66rem] font-semibold uppercase tracking-[0.24em] text-[#57514a] md:mt-6">Room {{ @number }} <span aria-hidden="true">·</span> {{ time }}</p>
        <h3 class="mt-3 [font-family:Cormorant_Garamond,Georgia,serif] text-[2.1rem] font-medium italic leading-none">{{ title }}</h3>
        <p class="mt-4 max-w-sm text-[0.98rem] leading-relaxed text-[#57514a]">{{ text }}</p>
      </li>
      {{/ each }}
    </ol>
  </div>
</section>

<section class="lining-nums relative isolate overflow-hidden bg-brand text-white [&_:focus-visible]:outline-[#f2ede3]">
  <div aria-hidden="true" class="absolute inset-0 -z-10 bg-[linear-gradient(180deg,rgb(0_0_0/0.2),transparent_25%,transparent_80%,rgb(0_0_0/0.22))]"></div>
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28 lg:py-32">
    <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-white/80"><span aria-hidden="true" class="grid size-7 place-items-center bg-white [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-brand">2</span>In the exhibition</p>
    <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.exhibition.objectsTitle }}</h2>
    <ul class="mt-14 grid items-end gap-14 lg:mt-20 lg:grid-cols-12 lg:gap-12">
      {{# each data.exhibits.items }}
      <li {{# if sample }}data-sample{{/ if }} class="lg:col-span-7 lg:first:col-span-5">
        <figure>
          <div class="bg-[#f7f3ea] p-[5%] shadow-[0_0_0_1px_#cdb06e,0_0_0_5px_rgb(28_26_23/0.35),0_28px_50px_-18px_rgb(0_0_0/0.6)]">
            <img data-photo="{{ slug }}" src="{{ image }}" alt="{{ imageAlt }}" width="{{ width }}" height="{{ height }}" loading="lazy" class="block h-auto w-full shadow-[0_0_0_1px_rgb(28_26_23/0.12)]">
          </div>
          <figcaption class="mt-6 grid gap-5 sm:grid-cols-[minmax(0,15rem)_minmax(0,1fr)] sm:gap-7">
            <span class="block bg-[#f7f3ea] px-4 py-3.5 text-[0.78rem] leading-snug text-[#57514a]">
              <span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.15rem] font-semibold italic leading-tight text-[#1c1a17]">{{ title }}</span>
              <span class="mt-1 block">{{ maker }}, {{ date }}</span>
              <span class="block">{{ medium }}</span>
              <span class="mt-1.5 block text-[0.62rem] font-semibold uppercase tracking-[0.18em] tabular-nums">{{ number }}</span>
            </span>
            <span class="block text-[1.02rem] leading-relaxed text-white/85">{{ story }}</span>
          </figcaption>
        </figure>
      </li>
      {{/ each }}
    </ul>
  </div>
</section>

<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-20 sm:px-8 sm:pt-28">
    <div class="grid gap-10 lg:grid-cols-12 lg:items-end">
      <h2 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.8rem,6vw,5.5rem)] font-medium uppercase leading-[0.92] tracking-[0.03em] lg:col-span-7">{{ data.exhibition.practicalTitle }}</h2>
      <p class="max-w-md text-[1.02rem] leading-relaxed text-[#57514a] lg:col-span-5 lg:pb-2">{{ data.exhibition.credit }}</p>
    </div>
    <div aria-hidden="true" class="mt-10 h-[7px] border-y-2 border-[#1c1a17]"></div>
    <dl class="grid md:grid-cols-3">
      <div class="border-b border-[#1c1a17]/20 py-7 md:border-b-0 md:border-r md:pr-8"><dt class="text-[0.66rem] font-semibold uppercase tracking-[0.26em] text-[#57514a]">How long</dt><dd class="mt-3 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.5rem] font-medium leading-snug">{{ data.exhibition.duration }}</dd></div>
      <div class="border-b border-[#1c1a17]/20 py-7 md:border-b-0 md:border-r md:px-8"><dt class="text-[0.66rem] font-semibold uppercase tracking-[0.26em] text-[#57514a]">Who it’s for</dt><dd class="mt-3 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.5rem] font-medium leading-snug">{{ data.exhibition.suitability }}</dd></div>
      <div class="py-7 md:pl-8"><dt class="text-[0.66rem] font-semibold uppercase tracking-[0.26em] text-[#57514a]">Access</dt><dd class="mt-3 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.5rem] font-medium leading-snug">{{ data.exhibition.accessNote }}</dd></div>
    </dl>
    <div class="flex flex-col gap-4 border-t border-[#1c1a17] pt-6 sm:flex-row sm:items-center sm:justify-between">
      <p class="flex items-center gap-3 text-[0.95rem] text-[#57514a]"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>{{ data.showing.items.0.dates }} · {{ data.showing.items.0.place }} · {{ data.showing.items.0.price }}</p>
      <a href="/exhibitions.html" class="group/b inline-flex min-h-12 items-center justify-between gap-6 border border-[#1c1a17] px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-[#1c1a17] no-underline transition-colors hover:bg-[#1c1a17] hover:text-[#f2ede3]">Every exhibition <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>
    </div>
  </div>
</section>
