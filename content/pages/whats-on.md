---
title: What’s on
description: Talks, tours, family workshops and late openings at the museum, with dates, times, prices and how to come along.
url: /whats-on.html
menuOrder: 2
fonts: ["https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600&display=swap"]
---
<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-12 sm:px-8 sm:pt-16 lg:pt-20">
    <div aria-hidden="true" class="h-[7px] border-y-2 border-[#1c1a17]"></div>
    <h1 class="text-balance py-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.75rem,8.5vw,8.5rem)] font-medium uppercase leading-[0.9] tracking-[0.035em] sm:py-8">{{ page.title }}</h1>
    <div aria-hidden="true" class="h-px bg-[#1c1a17]"></div>
    <div class="grid gap-x-10 gap-y-4 pt-6 lg:grid-cols-12 lg:pt-8">
      <p class="max-w-2xl text-pretty [font-family:Cormorant_Garamond,Georgia,serif] text-[1.45rem] font-medium leading-snug sm:text-[1.7rem] lg:col-span-7 lg:col-start-6">{{ data.copy.whatsonIntro }}</p>
    </div>
    <ul aria-label="How to come" class="mt-8 grid gap-x-10 border-t border-[#1c1a17]/30 py-5 text-[0.95rem] sm:grid-cols-3">
      <li class="flex gap-3 py-2"><span aria-hidden="true" class="mt-1.5 size-2 shrink-0 rotate-45 bg-brand"></span><span><strong class="block text-[0.66rem] font-semibold uppercase tracking-[0.24em]">Drop in</strong><span class="text-[#57514a]">Just turn up, no need to book.</span></span></li>
      <li class="flex gap-3 py-2"><span aria-hidden="true" class="mt-1.5 size-2 shrink-0 rotate-45 border border-[#1c1a17]"></span><span><strong class="block text-[0.66rem] font-semibold uppercase tracking-[0.24em]">Save a place</strong><span class="text-[#57514a]">{{# if site.contact.phone }}Call <a href="tel:{{ site.contact.phone }}" class="text-[#1c1a17] underline decoration-brand underline-offset-4">{{ site.contact.phone }}</a> or email us.{{ else }}Email us and we’ll put your name down.{{/ if }}</span></span></li>
      <li class="flex gap-3 py-2"><span aria-hidden="true" class="mt-1.5 size-2 shrink-0 rotate-45 bg-[#cdb06e]"></span><span><strong class="block text-[0.66rem] font-semibold uppercase tracking-[0.24em]">On the door</strong><span class="text-[#57514a]">Pay when you arrive, by card or cash.</span></span></li>
    </ul>
  </div>
  <figure class="relative mx-auto mt-4 max-w-[88rem] sm:px-8">
    <img data-photo="talk" src="/assets/img/kit/portico/talk.webp" alt="A curator giving an evening talk to a seated audience in a gallery hung with paintings" width="1600" height="1000" class="block aspect-[4/3] w-full object-cover sm:aspect-[21/8]">
    <figcaption class="mx-5 -mt-7 max-w-xs border-l-2 border-brand bg-[#fbf9f4] px-4 py-3 text-[0.8rem] leading-snug text-[#57514a] shadow-[0_20px_40px_-28px_rgb(28_26_23/0.6)] sm:absolute sm:bottom-8 sm:left-16 sm:mx-0 sm:mt-0"><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.1rem] font-semibold italic text-[#1c1a17]">{{ data.copy.talkCaptionTitle }}</span>{{ data.copy.talkCaption }}</figcaption>
  </figure>
</section>

<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pb-20 pt-16 sm:px-8 sm:pb-28 sm:pt-20">
    <div class="flex flex-wrap items-end justify-between gap-6 border-b-4 border-double border-[#1c1a17] pb-6">
      <h2 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.2rem,4.4vw,3.8rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.programmeListTitle }}</h2>
      <p class="text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">Soonest first</p>
    </div>
    <ol>
      {{# each data.events.items }}
      <li {{# if sample }}data-sample{{/ if }} class="grid grid-cols-[4.5rem_minmax(0,1fr)] gap-x-5 gap-y-3 border-b border-[#1c1a17]/20 py-8 sm:grid-cols-[6.5rem_minmax(0,1fr)] md:grid-cols-[7rem_9rem_minmax(0,1fr)_13rem] md:gap-x-8 lg:grid-cols-[8rem_10rem_minmax(0,1fr)_16rem]">
        <p class="row-span-2 text-center md:row-span-1"><span class="block text-[0.64rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">{{ weekday }}</span><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[3.4rem] font-medium leading-[0.95] sm:text-[4.4rem]">{{ day }}</span><span class="block text-[0.64rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">{{ month }}</span></p>
        <p class="self-start md:pt-3"><span class="inline-block border border-[#1c1a17] px-2.5 py-1 text-[0.8rem] font-semibold tabular-nums">{{ time }}</span></p>
        <div class="col-start-2 md:col-start-auto md:pt-2">
          <h3 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.7rem] font-medium italic leading-tight sm:text-[2.1rem]">{{ title }}</h3>
          <p class="mt-2 max-w-xl text-[1rem] leading-relaxed text-[#57514a]">{{ summary }}</p>
        </div>
        <dl class="col-start-2 grid gap-1 text-[0.88rem] md:col-start-auto md:pt-3 md:text-right">
          <div><dt class="sr-only">Type</dt><dd class="text-[0.66rem] font-semibold uppercase tracking-[0.22em] text-brand">{{ type }}</dd></div>
          <div><dt class="sr-only">Where</dt><dd class="text-[#57514a]">{{ where }}</dd></div>
          <div><dt class="sr-only">Price</dt><dd class="font-medium">{{ price }}</dd></div>
        </dl>
      </li>
      {{/ each }}
    </ol>
  </div>
</section>

<section class="lining-nums bg-[#e6dfd1] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28">
    <div class="grid gap-6 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">2</span>Regulars</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.weeklyTitle }}</h2>
      </div>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-[#57514a] lg:col-span-5 lg:pb-2">{{ data.copy.weeklyText }}</p>
    </div>
    <ul class="mt-12 grid border-y-4 border-double border-[#1c1a17] sm:grid-cols-2 lg:mt-16 lg:grid-cols-5">
      {{# each data.weekly.items }}
      <li {{# if sample }}data-sample{{/ if }} class="flex flex-col border-[#1c1a17]/20 py-7 max-lg:border-b max-lg:last:border-b-0 sm:max-lg:odd:border-r sm:max-lg:odd:pr-6 sm:max-lg:even:pl-6 lg:border-r lg:px-5 lg:first:pl-0 lg:last:border-r-0 lg:last:pr-0">
        <p class="[font-family:Cormorant_Garamond,Georgia,serif] text-[2rem] font-medium italic leading-none text-brand">{{ day }}</p>
        <p class="mt-3 text-[0.66rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">{{ time }}</p>
        <h3 class="mt-5 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.45rem] font-semibold leading-tight">{{ title }}</h3>
        <p class="mt-2 text-[0.95rem] leading-relaxed text-[#57514a]">{{ text }}</p>
        <p class="mt-auto pt-5 text-[0.85rem] font-medium">{{ price }}</p>
      </li>
      {{/ each }}
    </ul>
  </div>
</section>

<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-20 sm:px-8 sm:pt-28">
    <div class="grid items-center gap-10 border-y border-[#1c1a17] py-12 lg:grid-cols-12 lg:py-16">
      <div class="lg:col-span-7">
        <h2 class="text-balance [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.2rem,4.4vw,3.8rem)] font-medium italic leading-[1.02]">{{ data.copy.mailingTitle }}</h2>
        <p class="mt-5 max-w-xl text-[1.05rem] leading-relaxed text-[#57514a]">{{ data.copy.mailingText }}</p>
      </div>
      <div class="flex flex-col gap-3 lg:col-span-4 lg:col-start-9">
        {{# if site.contact.email }}<a href="mailto:{{ site.contact.email }}?subject=Please%20add%20me%20to%20the%20programme%20list" class="group/b inline-flex min-h-12 items-center justify-between gap-3 bg-brand px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-white no-underline transition-colors hover:bg-[#1c1a17]">Email to join the list <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{/ if }}
        <a href="/visit.html" class="group/b inline-flex min-h-12 items-center justify-between gap-3 border border-[#1c1a17] px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-[#1c1a17] no-underline transition-colors hover:bg-[#1c1a17] hover:text-[#f2ede3]">Opening times and tickets <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>
      </div>
    </div>
  </div>
</section>
