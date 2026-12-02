---
title: Support us
description: Become a Friend of the museum, give in person or in your will, volunteer with us or hire a space, and help keep the galleries open.
url: /support.html
menuOrder: 5
fonts: ["https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600&display=swap"]
---
<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-12 sm:px-8 sm:pt-16 lg:pt-20">
    <div aria-hidden="true" class="h-[7px] border-y-2 border-[#1c1a17]"></div>
    <h1 class="text-balance py-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.75rem,8.5vw,8.5rem)] font-medium uppercase leading-[0.9] tracking-[0.035em] sm:py-8">{{ page.title }}</h1>
    <div aria-hidden="true" class="h-px bg-[#1c1a17]"></div>
    <div class="grid gap-x-10 gap-y-4 pt-6 lg:grid-cols-12 lg:pt-8">
      <p class="max-w-2xl text-pretty [font-family:Cormorant_Garamond,Georgia,serif] text-[1.45rem] font-medium leading-snug sm:text-[1.7rem] lg:col-span-7 lg:col-start-6">{{ data.copy.supportIntro }}</p>
      <nav aria-label="On this page" class="flex flex-wrap gap-x-8 gap-y-1 text-[0.68rem] font-semibold uppercase tracking-[0.24em] lg:col-span-4 lg:col-start-1 lg:row-start-1 lg:flex-col lg:gap-0 lg:pt-1">
      <a href="#friends" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Become a Friend</a>
      <a href="#give" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Give</a>
      <a href="#volunteer" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Volunteer</a>
      <a href="#hire" class="inline-flex min-h-11 items-center gap-2.5 text-[#1c1a17] no-underline hover:text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Hire a space</a>
      </nav>
    </div>
  </div>
</section>

<section id="friends" class="lining-nums scroll-mt-24 bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pb-20 pt-10 sm:px-8 sm:pb-28 lg:pt-14">
    <div class="grid items-center gap-12 lg:grid-cols-12 lg:gap-10">
      <figure class="lg:col-span-6">
        <div class="bg-[#fbf9f4] p-3 shadow-[0_1px_0_rgb(28_26_23/0.08),0_30px_60px_-36px_rgb(28_26_23/0.55)] sm:p-5">
          <img data-photo="friends" src="/assets/img/kit/portico/friends.webp" alt="Members of the museum chatting with glasses in hand at an evening exhibition preview, paintings on the walls behind" width="1600" height="1100" class="block aspect-[16/11] w-full object-cover ring-1 ring-[#1c1a17]/10">
        </div>
      </figure>
      <div class="lg:col-span-5 lg:col-start-8">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">1</span>Membership</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.friendsTitle }}</h2>
        <p class="mt-6 max-w-md text-[1.05rem] leading-relaxed text-[#57514a]">{{ data.copy.friendsText }}</p>
      </div>
    </div>

    <ul class="mt-16 grid border-y-4 border-double border-[#1c1a17] sm:grid-cols-2 lg:mt-24 lg:grid-cols-4">
      {{# each data.levels.items }}
      <li {{# if sample }}data-sample{{/ if }} class="flex flex-col border-[#1c1a17]/20 py-9 max-lg:border-b sm:max-lg:odd:border-r sm:max-lg:odd:pr-8 sm:max-lg:even:pl-8 lg:border-r lg:px-7 lg:first:pl-0 lg:last:border-r-0 lg:last:pr-0">
        <p class="text-[0.66rem] font-semibold uppercase tracking-[0.28em] text-brand">{{ name }}</p>
        <p class="mt-5 [font-family:Cormorant_Garamond,Georgia,serif] text-[4.5rem] font-medium leading-[0.85] tracking-[-0.02em] lg:text-[5rem]">{{ price }}</p>
        <p class="mt-1 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.3rem] font-medium italic text-[#57514a]">{{ period }}</p>
        <p class="mt-5 text-[0.95rem] font-medium">{{ who }}</p>
        <ul class="mt-5 border-t border-[#1c1a17]/20 text-[0.95rem] text-[#57514a]">
          {{# each benefits }}<li class="flex items-baseline gap-3 border-b border-[#1c1a17]/10 py-2.5"><span aria-hidden="true" class="size-1.5 shrink-0 -translate-y-0.5 rotate-45 bg-brand"></span>{{ this }}</li>{{/ each }}
        </ul>
      </li>
      {{/ each }}
    </ul>

    <div class="mt-10 grid gap-8 lg:grid-cols-12 lg:items-center">
      <p class="max-w-2xl [font-family:Cormorant_Garamond,Georgia,serif] text-[1.45rem] font-medium leading-snug lg:col-span-7">{{ data.copy.joinText }}</p>
      <div class="flex flex-col gap-3 sm:flex-row lg:col-span-5 lg:justify-end">
        {{# if site.contact.phone }}<a href="tel:{{ site.contact.phone }}" class="group/b inline-flex min-h-12 items-center justify-between gap-5 bg-brand px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-white no-underline transition-colors hover:bg-[#1c1a17]">Call to join <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{/ if }}
        {{# if site.contact.email }}<a href="mailto:{{ site.contact.email }}?subject=Becoming%20a%20Friend" class="group/b inline-flex min-h-12 items-center justify-between gap-5 border border-[#1c1a17] px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-[#1c1a17] no-underline transition-colors hover:bg-[#1c1a17] hover:text-[#f2ede3]">Email for a form <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{/ if }}
      </div>
    </div>
  </div>
</section>

<section id="give" class="lining-nums scroll-mt-24 bg-[#e6dfd1] text-[#1c1a17]">
  <div class="mx-auto grid max-w-[88rem] gap-12 px-5 py-20 sm:px-8 sm:py-28 lg:grid-cols-12 lg:gap-10">
    <div class="lg:col-span-4">
      <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">2</span>Donations</p>
      <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,4.6vw,4.2rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.giveTitle }}</h2>
      <p class="mt-6 max-w-sm text-[1.02rem] leading-relaxed text-[#57514a]">{{ data.copy.giveText }}</p>
      {{# if site.contact.email }}<a href="mailto:{{ site.contact.email }}?subject=Making%20a%20gift" class="group mt-8 inline-flex min-h-11 items-center gap-3 border-b-2 border-brand text-[0.75rem] font-semibold uppercase tracking-[0.18em] text-[#1c1a17] no-underline transition-colors hover:text-brand">Talk to us about giving <span aria-hidden="true" class="transition-transform group-hover:translate-x-1">→</span></a>{{/ if }}
    </div>
    <ol class="border-t-4 border-double border-[#1c1a17] lg:col-span-7 lg:col-start-6">
      {{# each data.ways.items }}
      <li {{# if sample }}data-sample{{/ if }} class="grid grid-cols-[2.75rem_minmax(0,1fr)] gap-x-4 border-b border-[#1c1a17]/20 py-7 sm:grid-cols-[4rem_minmax(0,1fr)]">
        <span aria-hidden="true" class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.6rem] font-medium italic leading-none text-brand">{{ @padded }}</span>
        <div>
          <h3 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.8rem] font-semibold leading-tight">{{ title }}</h3>
          <p class="mt-2 max-w-xl text-[1rem] leading-relaxed text-[#57514a]">{{ text }}</p>
        </div>
      </li>
      {{/ each }}
    </ol>
  </div>
</section>

<section id="volunteer" class="lining-nums scroll-mt-24 bg-[#1c1a17] text-[#f2ede3] [&_:focus-visible]:outline-[#f2ede3]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28">
    <div class="grid gap-6 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#b8ad99]"><span aria-hidden="true" class="grid size-7 place-items-center bg-[#cdb06e] [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-[#1c1a17]">3</span>Give your time</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.volunteerTitle }}</h2>
      </div>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-[#b8ad99] lg:col-span-5 lg:pb-2">{{ data.copy.volunteerText }}</p>
    </div>
    <ul class="mt-12 grid border-y border-[#f2ede3]/25 sm:grid-cols-2 lg:grid-cols-4">
      {{# each data.roles.items }}
      <li {{# if sample }}data-sample{{/ if }} class="border-[#f2ede3]/15 py-8 max-lg:border-b sm:max-lg:odd:border-r sm:max-lg:odd:pr-8 sm:max-lg:even:pl-8 lg:border-r lg:px-6 lg:first:pl-0 lg:last:border-r-0 lg:last:pr-0">
        <h3 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.85rem] font-medium leading-tight">{{ title }}</h3>
        <p class="mt-2 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.15rem] italic text-[#cdb06e]">{{ time }}</p>
        <p class="mt-4 text-[0.98rem] leading-relaxed text-[#b8ad99]">{{ text }}</p>
      </li>
      {{/ each }}
    </ul>
    <div class="mt-10 flex flex-col gap-3 sm:flex-row">
      {{# if site.contact.email }}<a href="mailto:{{ site.contact.email }}?subject=Volunteering" class="group/b inline-flex min-h-12 items-center justify-between gap-5 bg-[#cdb06e] px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-[#1c1a17] no-underline transition-colors hover:bg-[#f2ede3]">Ask about volunteering <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{/ if }}
      {{# if site.contact.phone }}<a href="tel:{{ site.contact.phone }}" class="group/b inline-flex min-h-12 items-center justify-between gap-5 border border-[#f2ede3]/50 px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-[#f2ede3] no-underline transition-colors hover:bg-[#f2ede3] hover:text-[#1c1a17]">Call {{ site.contact.phone }} <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{/ if }}
    </div>
  </div>
</section>

<section id="hire" class="lining-nums scroll-mt-24 bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-20 sm:px-8 sm:pt-28">
    <div class="grid gap-6 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">4</span>Events and hire</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.hireTitle }}</h2>
      </div>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-[#57514a] lg:col-span-5 lg:pb-2">{{ data.copy.hireText }}</p>
    </div>
    <div class="mt-12 border-t-4 border-double border-[#1c1a17]">
      {{# each data.spaces.items }}
      <div {{# if sample }}data-sample{{/ if }} class="grid gap-x-8 gap-y-2 border-b border-[#1c1a17]/20 py-7 md:grid-cols-[minmax(0,1fr)_minmax(0,1.3fr)_13rem] md:items-baseline">
        <h3 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[2rem] font-medium italic leading-tight">{{ name }}</h3>
        <p class="text-[1rem] leading-relaxed text-[#57514a]">{{ text }}</p>
        <p class="text-[0.68rem] font-semibold uppercase tracking-[0.22em] md:text-right">{{ capacity }}</p>
      </div>
      {{/ each }}
    </div>
    <div class="flex flex-col gap-4 pt-6 sm:flex-row sm:items-center sm:justify-end">
      {{# if site.contact.email }}<a href="mailto:{{ site.contact.email }}?subject=Hiring%20a%20space" class="group/b inline-flex min-h-12 items-center justify-between gap-6 bg-brand px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-white no-underline transition-colors hover:bg-[#1c1a17]">Ask about dates <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{ else }}<a href="/contact.html" class="group/b inline-flex min-h-12 items-center justify-between gap-6 bg-brand px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-white no-underline transition-colors hover:bg-[#1c1a17]">Ask about dates <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>{{/ if }}
    </div>
  </div>
</section>
