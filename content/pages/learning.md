---
title: Learning
description: Hands-on sessions for schools, workshops and trails for families, and courses, talks and memory boxes for adults and community groups.
url: /learning.html
menuOrder: 4
fonts: ["https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600&display=swap"]
---
<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-12 sm:px-8 sm:pt-16 lg:pt-20">
    <div aria-hidden="true" class="h-[7px] border-y-2 border-[#1c1a17]"></div>
    <h1 class="text-balance py-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.75rem,8.5vw,8.5rem)] font-medium uppercase leading-[0.9] tracking-[0.035em] sm:py-8">{{ page.title }}</h1>
    <div aria-hidden="true" class="h-px bg-[#1c1a17]"></div>
    <div class="grid gap-x-10 gap-y-4 pb-10 pt-6 lg:grid-cols-12 lg:pb-14 lg:pt-8">
      <p class="max-w-2xl text-pretty [font-family:Cormorant_Garamond,Georgia,serif] text-[1.45rem] font-medium leading-snug sm:text-[1.7rem] lg:col-span-7 lg:col-start-6">{{ data.copy.learningIntro }}</p>
    </div>
  </div>
  <figure class="relative mx-auto max-w-[88rem] sm:px-8">
    <img data-photo="learning" src="/assets/img/kit/portico/learning.webp" alt="A class of schoolchildren gathered round a museum educator, handling an old object at a table in a gallery" width="1600" height="1100" class="block aspect-[4/3] w-full object-cover sm:aspect-[21/9]">
  </figure>
  <nav aria-label="On this page" class="relative z-10 mx-5 -mt-8 max-w-md bg-[#fbf9f4] px-5 py-4 shadow-[0_20px_40px_-28px_rgb(28_26_23/0.6)] sm:mx-auto sm:-mt-14 sm:w-[calc(100%-4rem)] sm:max-w-[84rem] lg:w-[calc(100%-6rem)]">
    <ul class="flex flex-wrap items-center gap-x-8 gap-y-1 text-[0.68rem] font-semibold uppercase tracking-[0.22em]">
      <li class="text-[#57514a]">On this page</li>
      <li><a href="#schools" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Schools</a></li>
      <li><a href="#families" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Families</a></li>
      <li><a href="#adults" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Adults and communities</a></li>
      <li><a href="#booking" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Booking</a></li>
    </ul>
  </nav>
</section>

<section id="schools" class="lining-nums scroll-mt-24 bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28">
    <div class="grid gap-6 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">1</span>For teachers</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.schoolsTitle }}</h2>
      </div>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-[#57514a] lg:col-span-5 lg:pb-2">{{ data.copy.schoolsText }}</p>
    </div>
    <div class="mt-12 border-t-4 border-double border-[#1c1a17]">
      {{# each data.sessions.items }}
      <article {{# if sample }}data-sample{{/ if }} class="grid gap-x-10 gap-y-6 border-b border-[#1c1a17]/20 py-9 lg:grid-cols-12">
        <div class="lg:col-span-5">
          <h3 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[2.1rem] font-medium italic leading-none sm:text-[2.5rem]">{{ title }}</h3>
          <p class="mt-4 max-w-md text-[1rem] leading-relaxed text-[#57514a]">{{ text }}</p>
        </div>
        <dl class="grid grid-cols-2 gap-x-6 gap-y-5 sm:grid-cols-5 lg:col-span-7 lg:pt-2">
          <div><dt class="text-[0.62rem] font-semibold uppercase tracking-[0.22em] text-[#57514a]">Ages</dt><dd class="mt-1 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.2rem] font-semibold leading-tight">{{ ages }}</dd></div>
          <div><dt class="text-[0.62rem] font-semibold uppercase tracking-[0.22em] text-[#57514a]">Subject</dt><dd class="mt-1 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.2rem] font-semibold leading-tight">{{ subject }}</dd></div>
          <div><dt class="text-[0.62rem] font-semibold uppercase tracking-[0.22em] text-[#57514a]">Length</dt><dd class="mt-1 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.2rem] font-semibold leading-tight">{{ length }}</dd></div>
          <div><dt class="text-[0.62rem] font-semibold uppercase tracking-[0.22em] text-[#57514a]">Group</dt><dd class="mt-1 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.2rem] font-semibold leading-tight">{{ size }}</dd></div>
          <div><dt class="text-[0.62rem] font-semibold uppercase tracking-[0.22em] text-[#57514a]">Price</dt><dd class="mt-1 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.2rem] font-semibold leading-tight text-brand">{{ price }}</dd></div>
        </dl>
      </article>
      {{/ each }}
    </div>
  </div>
</section>

<section id="families" class="lining-nums scroll-mt-24 bg-[#e6dfd1] text-[#1c1a17]">
  <div class="mx-auto grid max-w-[88rem] gap-12 px-5 py-20 sm:px-8 sm:py-28 lg:grid-cols-12 lg:gap-10">
    <div class="lg:col-span-4">
      <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">2</span>Children and grown-ups</p>
      <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,4.6vw,4.2rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.familiesTitle }}</h2>
      <p class="mt-6 max-w-sm text-[1.02rem] leading-relaxed text-[#57514a]">{{ data.copy.familiesText }}</p>
    </div>
    <ul class="grid border-t-4 border-double border-[#1c1a17] sm:grid-cols-2 lg:col-span-8">
      {{# each data.families.items }}
      <li {{# if sample }}data-sample{{/ if }} class="flex flex-col border-b border-[#1c1a17]/20 py-8 sm:odd:border-r sm:odd:pr-8 sm:even:pl-8">
        <p class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.25rem] font-medium italic text-brand">{{ when }}</p>
        <h3 class="mt-2 [font-family:Cormorant_Garamond,Georgia,serif] text-[2rem] font-semibold leading-tight">{{ title }}</h3>
        <p class="mt-3 text-[1rem] leading-relaxed text-[#57514a]">{{ text }}</p>
        <p class="mt-auto pt-5 text-[0.66rem] font-semibold uppercase tracking-[0.24em]">{{ price }}</p>
      </li>
      {{/ each }}
    </ul>
  </div>
</section>

<section id="adults" class="lining-nums scroll-mt-24 bg-[#1c1a17] text-[#f2ede3] [&_:focus-visible]:outline-[#f2ede3]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28">
    <div class="grid gap-6 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#b8ad99]"><span aria-hidden="true" class="grid size-7 place-items-center bg-[#cdb06e] [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-[#1c1a17]">3</span>Lifelong learning</p>
        <h2 class="mt-6 text-balance [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.adultsTitle }}</h2>
      </div>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-[#b8ad99] lg:col-span-5 lg:pb-2">{{ data.copy.adultsText }}</p>
    </div>
    <ul class="mt-12 grid gap-x-12 border-t border-[#f2ede3]/25 md:grid-cols-2">
      {{# each data.adults.items }}
      <li {{# if sample }}data-sample{{/ if }} class="grid grid-cols-[minmax(0,1fr)_auto] gap-x-6 gap-y-2 border-b border-[#f2ede3]/15 py-7">
        <h3 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.85rem] font-medium leading-tight">{{ title }}</h3>
        <p class="pt-2 text-right text-[0.66rem] font-semibold uppercase tracking-[0.22em] text-[#cdb06e]">{{ price }}</p>
        <p class="col-span-2 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.15rem] italic text-[#d9cfbd]">{{ when }}</p>
        <p class="col-span-2 max-w-lg text-[0.98rem] leading-relaxed text-[#b8ad99]">{{ text }}</p>
      </li>
      {{/ each }}
    </ul>
  </div>
</section>

<section id="booking" class="lining-nums scroll-mt-24 bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-20 sm:px-8 sm:pt-28">
    <div class="grid items-end gap-10 border-y border-[#1c1a17] py-12 lg:grid-cols-12 lg:py-16">
      <div class="lg:col-span-7">
        <h2 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.4rem)] font-medium uppercase leading-[0.92] tracking-[0.03em]">{{ data.copy.bookingTitle }}</h2>
        <p class="mt-6 max-w-xl text-[1.05rem] leading-relaxed text-[#57514a]">{{ data.copy.bookingText }}</p>
      </div>
      <div class="flex flex-col gap-3 lg:col-span-4 lg:col-start-9">
        {{# if site.contact.phone }}<a href="tel:{{ site.contact.phone }}" class="group/b inline-flex min-h-12 items-center justify-between gap-3 bg-brand px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-white no-underline transition-colors hover:bg-[#1c1a17]">Call {{ site.contact.phone }} <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{/ if }}
        {{# if site.contact.email }}<a href="mailto:{{ site.contact.email }}?subject=Booking%20a%20learning%20session" class="group/b inline-flex min-h-12 items-center justify-between gap-3 border border-[#1c1a17] px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-[#1c1a17] no-underline transition-colors hover:bg-[#1c1a17] hover:text-[#f2ede3]">Email the learning team <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{/ if }}
        <a href="/contact.html" class="inline-flex min-h-11 items-center text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-[#1c1a17] underline decoration-brand decoration-2 underline-offset-[6px] hover:text-brand">Other ways to reach us</a>
      </div>
    </div>
  </div>
</section>
