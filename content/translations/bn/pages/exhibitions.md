---
title: Exhibitions
description: Exhibitions now showing, opening soon and from years past, with dates, galleries and what’s included in your ticket.
url: /exhibitions.html
menuOrder: 1
fonts: ["https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600&display=swap"]
sourceHash: h889cd4d36030
---
<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-12 sm:px-8 sm:pt-16 lg:pt-20">
    <div aria-hidden="true" class="h-[7px] border-y-2 border-[#1c1a17]"></div>
    <h1 class="text-balance py-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.75rem,8.5vw,8.5rem)] font-medium uppercase leading-[0.9] tracking-[0.035em] sm:py-8">{{ page.title }}</h1>
    <div aria-hidden="true" class="h-px bg-[#1c1a17]"></div>
    <div class="grid gap-x-10 gap-y-4 pt-6 lg:grid-cols-12 lg:pt-8">
      <p class="max-w-2xl text-pretty [font-family:Cormorant_Garamond,Georgia,serif] text-[1.45rem] font-medium leading-snug sm:text-[1.7rem] lg:col-span-7 lg:col-start-6">{{ data.copy.exhibitionsIntro }}</p>
      <nav aria-label="On this pag" class="flex flex-wrap gap-x-8 gap-y-1 text-[0.68rem] font-semibold uppercase tracking-[0.24em] lg:col-span-4 lg:col-start-1 lg:row-start-1 lg:flex-col lg:gap-0 lg:pt-1">
      <a href="#now" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Now showin</a>
      <a href="#soon" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-[#1c1a17]"></span>Opening soon</a>
      <a href="#past" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-[#a3967d]"></span>Past exhibitions</a>
      </nav>
    </div>
  </div>
</section>

<section id="now" aria-labelledby="now-title" class="lining-nums scroll-mt-24 bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pb-20 pt-12 sm:px-8 sm:pb-28 lg:pt-16">
    <h2 id="now-title" class="sr-only">Now showing</h2>
    <div class="grid gap-24 lg:gap-32">
      {{# each data.showing.items }}
      <article id="{{ slug }}" {{# if sample }}data-sample{{/ if }} class="group/ex grid scroll-mt-28 items-center gap-12 lg:grid-cols-12 lg:gap-10">
        <div class="relative mx-auto w-full max-w-md lg:col-span-5 lg:max-w-none lg:group-even/ex:order-last lg:group-even/ex:col-start-8">
          <span aria-hidden="true" class="absolute -inset-x-3 top-0 z-10 flex h-1.5 items-center justify-between bg-[#1c1a17]"><span class="-ml-1.5 size-3 rounded-full bg-[#1c1a17]"></span><span class="-mr-1.5 size-3 rounded-full bg-[#1c1a17]"></span></span>
          <div class="mt-1.5 flex h-[28rem] overflow-hidden bg-brand [clip-path:polygon(0_0,100%_0,100%_100%,50%_calc(100%-2rem),0_100%)] sm:h-[38rem] lg:h-[42rem]">
            <p class="flex w-16 shrink-0 justify-center pb-14 pt-7 text-[0.66rem] font-semibold uppercase tracking-[0.34em] text-white [writing-mode:vertical-rl] sm:w-[4.5rem]">{{ dates }}</p>
            <img data-photo="{{ slug }}" src="{{ image }}" alt="{{ imageAlt }}" width="1000" height="1600" {{# unless @first }}loading="lazy" {{/ unless }}class="min-w-0 flex-1 object-cover">
          </div>
        </div>
        <div class="lg:col-span-6 lg:col-start-7 lg:group-even/ex:col-start-1 lg:group-even/ex:row-start-1">
          <p class="flex items-center gap-2.5 text-[0.68rem] font-semibold uppercase tracking-[0.26em] text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Now showing</p>
          <h3 class="mt-5 text-balance [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(3rem,6.5vw,6.25rem)] font-medium italic leading-[0.92] tracking-[-0.015em]">{{ title }}</h3>
          <p class="mt-4 text-pretty [font-family:Cormorant_Garamond,Georgia,serif] text-[1.5rem] font-medium leading-snug text-[#57514a] sm:text-[1.75rem]">{{ subtitle }}</p>
          <p class="mt-7 max-w-xl text-[1.05rem] leading-relaxed text-[#57514a]">{{ summary }}</p>
          <dl class="mt-9 grid border-y border-[#1c1a17] sm:grid-cols-3">
            <div class="border-[#1c1a17]/20 py-4 max-sm:border-b sm:border-r sm:pr-5"><dt class="text-[0.64rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">Dates</dt><dd class="mt-1.5 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.3rem] font-semibold leading-tight">{{ dates }}</dd></div>
            <div class="border-[#1c1a17]/20 py-4 max-sm:border-b sm:border-r sm:px-5"><dt class="text-[0.64rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">Where</dt><dd class="mt-1.5 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.3rem] font-semibold leading-tight">{{ place }}</dd></div>
            <div class="py-4 sm:pl-5"><dt class="text-[0.64rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">Admission</dt><dd class="mt-1.5 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.3rem] font-semibold leading-tight">{{ price }}</dd></div>
          </dl>
          <div class="mt-8 flex flex-wrap items-center gap-x-8 gap-y-4">
            {{# if link }}<a href="{{ link }}" class="group/b inline-flex min-h-12 items-center gap-3 bg-brand px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-white no-underline transition-colors hover:bg-[#1c1a17]">About the exhibition <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{/ if }}
            <a href="/visit.html" class="group/b inline-flex min-h-11 items-center gap-3 border-b-2 border-brand text-[0.75rem] font-semibold uppercase tracking-[0.18em] text-[#1c1a17] no-underline transition-colors hover:text-brand">Plan your visit <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>
          </div>
        </div>
      </article>
      {{/ each }}
    </div>
  </div>
</section>

<section id="soon" class="lining-nums scroll-mt-24 bg-[#e6dfd1] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28">
    <div class="grid gap-6 border-b-4 border-double border-[#1c1a17] pb-8 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">2</span>Coming up</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.comingTitle }}</h2>
      </div>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-[#57514a] lg:col-span-5 lg:pb-2">{{ data.copy.comingText }}</p>
    </div>
    <ul class="mt-12 grid gap-6 md:grid-cols-3 lg:gap-8">
      {{# each data.coming.items }}
      <li {{# if sample }}data-sample{{/ if }} class="flex min-h-[29rem] flex-col bg-[#f2ede3] p-2 text-[#1c1a17] first:bg-brand first:text-white nth-2:bg-[#1c1a17] nth-2:text-[#f2ede3] nth-3:bg-[#cdb06e] nth-3:text-[#1c1a17] lg:min-h-[34rem]">
        <div class="flex flex-1 flex-col border border-current/30 px-6 pb-7 pt-6 sm:px-7">
          <p class="flex items-center justify-between text-[0.64rem] font-semibold uppercase tracking-[0.3em]"><span>Opens</span><span class="opacity-80">{{ place }}</span></p>
          <p class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[7.5rem] font-medium leading-[0.78] tracking-[-0.03em] lg:text-[9rem]">{{ day }}</p>
          <p class="mt-3 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.7rem] font-medium italic leading-none">{{ month }}</p>
          <div class="mt-auto pt-12">
            <h3 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[2.4rem] font-medium italic leading-[0.95] lg:text-[2.75rem]">{{ title }}</h3>
            <p class="mt-2 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.2rem] font-medium leading-snug opacity-85">{{ subtitle }}</p>
            <p class="mt-5 border-t border-current/30 pt-4 text-[0.92rem] leading-relaxed opacity-90">{{ summary }}</p>
            <p class="mt-4 text-[0.64rem] font-semibold uppercase tracking-[0.24em]">{{ price }}</p>
          </div>
        </div>
      </li>
      {{/ each }}
    </ul>
  </div>
</section>

<section id="past" class="lining-nums scroll-mt-24 bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto grid max-w-[88rem] gap-12 px-5 py-20 sm:px-8 sm:py-28 lg:grid-cols-12 lg:gap-10">
    <div class="lg:col-span-4">
      <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">3</span>The archive</p>
      <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,4.4vw,4rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.pastTitle }}</h2>
      <p class="mt-6 max-w-sm text-[1.02rem] leading-relaxed text-[#57514a]">{{ data.copy.pastText }}</p>
    </div>
    <ol class="border-t-4 border-double border-[#1c1a17] lg:col-span-7 lg:col-start-6">
      {{# each data.past.items }}
      <li {{# if sample }}data-sample{{/ if }} class="grid grid-cols-[4.25rem_minmax(0,1fr)] items-baseline gap-4 border-b border-[#1c1a17]/20 py-5 sm:grid-cols-[7rem_minmax(0,1fr)] sm:gap-6">
        <span class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.4rem] font-medium tabular-nums text-[#57514a] sm:text-[1.9rem]">{{ year }}</span>
        <p><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.55rem] font-medium italic leading-tight sm:text-[1.9rem]">{{ title }}</span><span class="mt-1 block text-[0.95rem] text-[#57514a]">{{ subtitle }}</span></p>
      </li>
      {{/ each }}
    </ol>
  </div>
</section>

<section class="lining-nums bg-[#1c1a17] text-[#f2ede3] [&_:focus-visible]:outline-[#f2ede3]">
  <div class="mx-auto grid max-w-[88rem] gap-10 px-5 py-20 sm:px-8 sm:py-24 lg:grid-cols-12 lg:items-end">
    <div class="lg:col-span-7">
      <h2 class="text-balance [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.4rem)] font-medium italic leading-[1] tracking-[-0.01em]">{{ data.copy.proposeTitle }}</h2>
      <p class="mt-6 max-w-xl text-[1.05rem] leading-relaxed text-[#b8ad99]">{{ data.copy.proposeText }}</p>
    </div>
    <div class="flex flex-col gap-3 lg:col-span-4 lg:col-start-9">
      {{# if site.contact.email }}<a href="mailto:{{ site.contact.email }}?subject=An%20idea%20for%20an%20exhibition" class="group/b inline-flex min-h-12 items-center justify-between gap-3 bg-[#cdb06e] px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-[#1c1a17] no-underline transition-colors hover:bg-[#f2ede3]">Write to the curators <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{/ if }}
      <a href="/contact.html" class="group/b inline-flex min-h-12 items-center justify-between gap-3 border border-[#f2ede3]/50 px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-[#f2ede3] no-underline transition-colors hover:bg-[#f2ede3] hover:text-[#1c1a17]">All the ways to reach us <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>
    </div>
  </div>
</section>
