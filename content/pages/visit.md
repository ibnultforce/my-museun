---
title: Plan your visit
menuLabel: Visit
menu: footer
menuOrder: 1
description: Opening times, admission prices, what’s on each floor, getting here, access and answers to common questions before you visit the museum.
url: /visit.html
fonts: ["https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600&display=swap"]
---
<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-12 sm:px-8 sm:pt-16 lg:pt-20">
    <div aria-hidden="true" class="h-[7px] border-y-2 border-[#1c1a17]"></div>
    <h1 class="text-balance py-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.75rem,8.5vw,8.5rem)] font-medium uppercase leading-[0.9] tracking-[0.035em] sm:py-8">{{ page.title }}</h1>
    <div aria-hidden="true" class="h-px bg-[#1c1a17]"></div>
    <div class="grid gap-x-10 gap-y-4 pt-6 lg:grid-cols-12 lg:pt-8">
      <p class="max-w-2xl text-pretty [font-family:Cormorant_Garamond,Georgia,serif] text-[1.45rem] font-medium leading-snug sm:text-[1.7rem] lg:col-span-7 lg:col-start-6">{{ data.copy.visitIntro }}</p>
      <nav aria-label="On this page" class="flex flex-wrap gap-x-8 gap-y-1 text-[0.68rem] font-semibold uppercase tracking-[0.24em] lg:col-span-4 lg:col-start-1 lg:row-start-1 lg:flex-col lg:gap-0 lg:pt-1">
      <a href="#tickets" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Times and tickets</a>
      <a href="#floors" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>What’s where</a>
      <a href="#travel" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Getting here</a>
      <a href="#access" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Access</a>
      <a href="#questions" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Good to know</a>
      </nav>
    </div>
  </div>

  <div class="mx-auto grid max-w-[88rem] items-center gap-12 px-5 pb-20 pt-8 sm:px-8 sm:pb-28 lg:grid-cols-12 lg:gap-10 lg:pt-12">
    <div class="lg:col-span-7">
      <div class="bg-[#1c1a17] p-2 text-[#f2ede3] [&_:focus-visible]:outline-[#cdb06e]">
        <div class="border border-[#cdb06e]/40 px-6 py-8 sm:px-10 sm:py-10">
          <p class="flex items-center justify-between text-[0.66rem] font-semibold uppercase tracking-[0.3em] text-[#cdb06e]"><span>The front desk</span><span aria-hidden="true" class="size-2 rotate-45 bg-[#cdb06e]"></span></p>
          <dl class="mt-6 divide-y divide-[#f2ede3]/15">
            <div class="pb-6"><dt class="text-[0.66rem] font-semibold uppercase tracking-[0.26em] text-[#b8ad99]">Open</dt><dd class="mt-2 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2rem,4.4vw,3.4rem)] font-medium leading-[1.02]">{{# if site.contact.hours }}{{ site.contact.hours }}{{ else }}{{ data.copy.hoursFallback }}{{/ if }}</dd></div>
            <div class="py-5"><dt class="text-[0.66rem] font-semibold uppercase tracking-[0.26em] text-[#b8ad99]">Admission</dt><dd class="mt-1.5 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.6rem] font-medium leading-snug">{{ data.copy.admissionLine }}</dd></div>
            {{# if site.contact.address }}<div class="py-5"><dt class="text-[0.66rem] font-semibold uppercase tracking-[0.26em] text-[#b8ad99]">Address</dt><dd class="mt-1.5 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.6rem] font-medium leading-snug">{{ site.contact.address }}</dd></div>{{/ if }}
            {{# if site.contact.phone }}<div class="pt-5"><dt class="text-[0.66rem] font-semibold uppercase tracking-[0.26em] text-[#b8ad99]">Questions before you come</dt><dd class="mt-1.5"><a href="tel:{{ site.contact.phone }}" class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.6rem] font-medium text-[#f2ede3] underline decoration-[#cdb06e] decoration-1 underline-offset-[6px] hover:text-[#cdb06e]">{{ site.contact.phone }}</a></dd></div>{{/ if }}
          </dl>
        </div>
      </div>
    </div>
    <figure class="mx-auto w-full max-w-md lg:col-span-4 lg:col-start-9 lg:max-w-none">
      <div class="bg-[#fbf9f4] p-3 shadow-[0_1px_0_rgb(28_26_23/0.08),0_30px_60px_-36px_rgb(28_26_23/0.55)] sm:p-4">
        <img data-photo="entrance" src="/assets/img/kit/portico/entrance.webp" alt="The museum’s main doors at the top of a short flight of stone steps, with a ramp to the side" width="1200" height="1500" class="block aspect-[4/5] w-full object-cover ring-1 ring-[#1c1a17]/10">
      </div>
      <figcaption class="mt-4 text-[0.85rem] leading-snug text-[#57514a]"><span class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.1rem] font-semibold italic text-[#1c1a17]">The way in.</span> {{ data.copy.findText }}</figcaption>
    </figure>
  </div>
</section>

<section id="tickets" class="lining-nums scroll-mt-24 bg-[#e6dfd1] text-[#1c1a17]">
  <div class="mx-auto grid max-w-[88rem] gap-14 px-5 py-20 sm:px-8 sm:py-28 lg:grid-cols-12 lg:gap-10">
    <div class="lg:col-span-5">
      <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">1</span>When to come</p>
      <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.4rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.hoursTitle }}</h2>
      <p class="mt-8 border-y-4 border-double border-[#1c1a17] py-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(1.9rem,3.6vw,2.8rem)] font-medium leading-[1.08]">{{# if site.contact.hours }}{{ site.contact.hours }}{{ else }}{{ data.copy.hoursFallback }}{{/ if }}</p>
      <p class="mt-6 max-w-md text-[1.02rem] leading-relaxed text-[#57514a]">{{ data.copy.hoursText }}</p>
    </div>
    <div class="lg:col-span-6 lg:col-start-7">
      <h2 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.4rem)] font-medium leading-none tracking-[-0.01em] lg:mt-[3.25rem]">{{ data.copy.admissionTitle }}</h2>
      <table class="mt-8 w-full border-t-4 border-double border-[#1c1a17] text-left">
        <caption class="sr-only">Admission prices</caption>
        <thead class="sr-only"><tr><th scope="col">Visitor</th><th scope="col">Price</th></tr></thead>
        <tbody>
          {{# each data.admission.items }}
          <tr {{# if sample }}data-sample{{/ if }} class="border-b border-[#1c1a17]/20">
            <th scope="row" class="py-4 pr-6 text-[1.02rem] font-medium">{{ who }}</th>
            <td class="whitespace-nowrap py-4 text-right [font-family:Cormorant_Garamond,Georgia,serif] text-[1.9rem] font-medium leading-none">{{ price }}</td>
          </tr>
          {{/ each }}
        </tbody>
      </table>
      <p class="mt-6 flex gap-3 text-[0.98rem] leading-relaxed text-[#57514a]"><span aria-hidden="true" class="mt-2 size-1.5 shrink-0 rotate-45 bg-brand"></span>{{ data.admission.note }}</p>
    </div>
  </div>
</section>

<section id="floors" class="lining-nums scroll-mt-24 bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28">
    <div class="grid gap-6 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">2</span>Floor by floor</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.floorsTitle }}</h2>
      </div>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-[#57514a] lg:col-span-5 lg:pb-2">{{ data.copy.floorsText }}</p>
    </div>

    <div class="mx-auto mt-14 max-w-6xl lg:mt-20">
      <svg viewBox="0 0 1000 110" preserveAspectRatio="none" aria-hidden="true" class="block h-14 w-full text-[#1c1a17] sm:h-20 lg:h-24"><path d="M14 108 L500 6 L986 108" fill="none" stroke="currentColor" stroke-width="2" vector-effect="non-scaling-stroke"/><path d="M80 98 L500 20 L920 98" fill="none" stroke="currentColor" stroke-width="1" stroke-opacity="0.35" vector-effect="non-scaling-stroke"/></svg>
      <div class="border-y-2 border-[#1c1a17] py-[3px]"><p class="border-y border-[#1c1a17] py-2.5 text-center [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold uppercase tracking-[0.42em] sm:text-[1.1rem]">{{ site.name }}</p></div>
      <ol class="border-x-2 border-[#1c1a17] sm:mx-6 lg:mx-10">
        {{# each data.floors.items }}
        <li {{# if sample }}data-sample{{/ if }} class="grid grid-cols-[3.5rem_minmax(0,1fr)] gap-x-4 gap-y-2 border-b border-[#1c1a17]/30 px-4 py-6 last:border-b-0 sm:grid-cols-[4.5rem_minmax(0,1fr)] sm:gap-x-6 sm:px-6 md:grid-cols-[4.5rem_minmax(0,1fr)_15rem] lg:px-10 lg:py-8">
          <span class="grid size-12 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[1.45rem] font-semibold text-white sm:size-14 sm:text-[1.7rem]"><span class="sr-only">Level </span>{{ level }}</span>
          <div>
            <h3 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.8rem] font-medium italic leading-tight sm:text-[2.1rem]">{{ name }}</h3>
            <p class="mt-2 max-w-2xl text-[1rem] leading-relaxed text-[#57514a]">{{ rooms }}</p>
          </div>
          <p class="col-start-2 text-[0.66rem] font-semibold uppercase leading-relaxed tracking-[0.2em] md:col-start-auto md:pt-3 md:text-right">{{ facilities }}</p>
        </li>
        {{/ each }}
      </ol>
      <div aria-hidden="true">
        <div class="mx-3 h-2.5 bg-[#d9d0bf] sm:mx-4 lg:mx-8"></div>
        <div class="mx-1.5 h-2.5 bg-[#c2b7a1] sm:mx-2 lg:mx-4"></div>
        <div class="h-2.5 bg-[#a3967d]"></div>
      </div>
    </div>
  </div>
</section>

<section id="travel" class="lining-nums scroll-mt-24 bg-[#1c1a17] text-[#f2ede3] [&_:focus-visible]:outline-[#f2ede3]">
  <div class="mx-auto grid max-w-[88rem] gap-12 px-5 py-20 sm:px-8 sm:py-28 lg:grid-cols-12 lg:gap-10">
    <div class="lg:col-span-4">
      <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#b8ad99]"><span aria-hidden="true" class="grid size-7 place-items-center bg-[#cdb06e] [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-[#1c1a17]">3</span>Finding us</p>
      <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,4.6vw,4.2rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.travelTitle }}</h2>
      {{# if site.contact.address }}<p class="mt-8 border-t border-[#f2ede3]/25 pt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.8rem] font-medium leading-snug">{{ site.contact.address }}</p>{{/ if }}
      <p class="mt-4 max-w-sm text-[1rem] leading-relaxed text-[#b8ad99]">{{ data.copy.travelLine }}</p>
    </div>
    <ul class="grid border-t border-[#f2ede3]/25 sm:grid-cols-2 lg:col-span-7 lg:col-start-6">
      {{# each data.travel.items }}
      <li {{# if sample }}data-sample{{/ if }} class="border-b border-[#f2ede3]/15 py-7 sm:odd:border-r sm:odd:pr-8 sm:even:pl-8">
        <h3 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.75rem] font-medium italic leading-tight text-[#cdb06e]">{{ how }}</h3>
        <p class="mt-3 text-[1rem] leading-relaxed text-[#d9cfbd]">{{ text }}</p>
      </li>
      {{/ each }}
    </ul>
  </div>
</section>

<section id="access" class="lining-nums scroll-mt-24 bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28">
    <div class="grid gap-6 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">4</span>For every visitor</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.accessTitle }}</h2>
      </div>
      <div class="lg:col-span-5 lg:pb-2">
        <p class="max-w-md text-[1.05rem] leading-relaxed text-[#57514a]">{{ data.copy.accessText }}</p>
        {{# if site.contact.phone }}<a href="tel:{{ site.contact.phone }}" class="group mt-6 inline-flex min-h-11 items-center gap-3 border-b-2 border-brand text-[0.75rem] font-semibold uppercase tracking-[0.18em] text-[#1c1a17] no-underline transition-colors hover:text-brand">Call {{ site.contact.phone }} <span aria-hidden="true" class="transition-transform group-hover:translate-x-1">→</span></a>{{/ if }}
      </div>
    </div>
    <ul class="mt-12 grid border-t-4 border-double border-[#1c1a17] sm:grid-cols-2 lg:grid-cols-4">
      {{# each data.access.items }}
      <li {{# if sample }}data-sample{{/ if }} class="border-b border-[#1c1a17]/20 py-7 sm:pr-8 lg:pr-10">
        <h3 class="flex items-baseline gap-3 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.45rem] font-semibold leading-tight"><span aria-hidden="true" class="size-1.5 shrink-0 -translate-y-1 rotate-45 bg-brand"></span>{{ title }}</h3>
        <p class="mt-2.5 pl-[1.125rem] text-[0.97rem] leading-relaxed text-[#57514a]">{{ text }}</p>
      </li>
      {{/ each }}
    </ul>
  </div>
</section>

<section id="questions" class="lining-nums scroll-mt-24 bg-[#e6dfd1] text-[#1c1a17]">
  <div class="mx-auto grid max-w-[88rem] gap-12 px-5 py-20 sm:px-8 sm:py-28 lg:grid-cols-12 lg:gap-10">
    <div class="lg:col-span-4">
      <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">5</span>Questions</p>
      <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,4.6vw,4.2rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.questionsTitle }}</h2>
    </div>
    <div class="border-t-4 border-double border-[#1c1a17] lg:col-span-8">
      {{# each data.questions.items }}
      <details {{# if sample }}data-sample{{/ if }} class="group border-b border-[#1c1a17]/20">
        <summary class="flex min-h-16 cursor-pointer list-none items-center justify-between gap-6 py-5 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.6rem] font-medium leading-tight marker:hidden [&::-webkit-details-marker]:hidden">
          {{ question }}
          <span aria-hidden="true" class="relative grid size-9 shrink-0 place-items-center border border-[#1c1a17] transition-colors group-open:bg-brand group-open:text-white group-open:border-brand"><span class="absolute h-px w-3.5 bg-current"></span><span class="absolute h-3.5 w-px bg-current transition-transform group-open:rotate-90"></span></span>
        </summary>
        <p class="max-w-2xl pb-7 pr-14 text-[1.02rem] leading-relaxed text-[#57514a]">{{ answer }}</p>
      </details>
      {{/ each }}
    </div>
  </div>
</section>

<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-20 sm:px-8 sm:pt-28">
    <div class="grid items-end gap-10 border-y border-[#1c1a17] py-12 lg:grid-cols-12 lg:py-16">
      <div class="lg:col-span-7">
        <h2 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.4rem)] font-medium uppercase leading-[0.92] tracking-[0.03em]">{{ data.copy.groupsTitle }}</h2>
        <p class="mt-6 max-w-xl text-[1.05rem] leading-relaxed text-[#57514a]">{{ data.copy.groupsText }}</p>
      </div>
      <div class="flex flex-col gap-3 lg:col-span-4 lg:col-start-9">
        {{# if site.contact.phone }}<a href="tel:{{ site.contact.phone }}" class="group/b inline-flex min-h-12 items-center justify-between gap-3 bg-brand px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-white no-underline transition-colors hover:bg-[#1c1a17]">Call {{ site.contact.phone }} <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{/ if }}
        {{# if site.contact.email }}<a href="mailto:{{ site.contact.email }}?subject=A%20group%20visit" class="group/b inline-flex min-h-12 items-center justify-between gap-3 border border-[#1c1a17] px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-[#1c1a17] no-underline transition-colors hover:bg-[#1c1a17] hover:text-[#f2ede3]">Email about a group visit <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{/ if }}
        <a href="/learning.html#schools" class="inline-flex min-h-11 items-center text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-[#1c1a17] underline decoration-brand decoration-2 underline-offset-[6px] hover:text-brand">School visits</a>
      </div>
    </div>
  </div>
</section>
