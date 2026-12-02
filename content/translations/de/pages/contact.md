---
title: Kontakt
description: Wie Sie das Museum telefonisch, per E-Mail oder per Post erreichen, an wen Sie sich bei Fragen zu Besuchen, Schulen, Sammlungen, Spenden und Vermietung wenden können und wie Sie uns finden.
sourceHash: h93585d224f1b
fonts: ["https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600&display=swap"]
---
<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-12 sm:px-8 sm:pt-16 lg:pt-20">
    <div aria-hidden="true" class="h-[7px] border-y-2 border-[#1c1a17]"></div>
    <h1 class="text-balance py-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.75rem,8.5vw,8.5rem)] font-medium uppercase leading-[0.9] tracking-[0.035em] sm:py-8">{{ page.title }}</h1>
    <div aria-hidden="true" class="h-px bg-[#1c1a17]"></div>
    <div class="grid gap-x-10 gap-y-4 pb-10 pt-6 lg:grid-cols-12 lg:pb-14 lg:pt-8">
      <p class="max-w-2xl text-pretty [font-family:Cormorant_Garamond,Georgia,serif] text-[1.45rem] font-medium leading-snug sm:text-[1.7rem] lg:col-span-7 lg:col-start-6">{{ data.copy.contactIntro }}</p>
    </div>
  </div>

  <div class="mx-auto max-w-[88rem] px-5 pb-20 pt-6 sm:px-8 sm:pb-28 lg:pt-10">
    <div class="mx-auto max-w-4xl bg-[#fbf9f4] p-2 shadow-[0_1px_0_rgb(28_26_23/0.08),0_40px_70px_-40px_rgb(28_26_23/0.55)] sm:p-3">
      <div class="border border-[#1c1a17]/25 px-6 py-10 text-center sm:px-12 sm:py-14">
        <p class="text-balance [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(1.8rem,4.6vw,3.2rem)] font-medium uppercase leading-none tracking-[0.12em]">{{ site.name }}</p>
        <p aria-hidden="true" class="mt-5 flex items-center justify-center gap-3 text-brand"><span class="h-px w-14 bg-current"></span><span class="size-1.5 rotate-45 bg-current"></span><span class="h-px w-14 bg-current"></span></p>
        {{# if site.contact.address }}<p class="mt-5 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.45rem] font-medium italic leading-snug text-[#57514a]">{{ site.contact.address }}</p>{{/ if }}
        {{# if nav.appearance.footer.hasContact }}
        <dl class="mt-10 grid gap-px border-y border-[#1c1a17]/20 text-left sm:grid-cols-2">
          {{# if site.contact.phone }}<div class="border-[#1c1a17]/20 py-5 max-sm:border-b sm:border-r sm:pr-6"><dt class="text-[0.64rem] font-semibold uppercase tracking-[0.26em] text-[#57514a]">Telefon</dt><dd class="mt-1.5"><a href="tel:{{ site.contact.phone }}" class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.6rem] font-medium text-[#1c1a17] no-underline hover:text-brand">{{ site.contact.phone }}</a></dd></div>{{/ if }}
          {{# if site.contact.email }}<div class="min-w-0 border-[#1c1a17]/20 py-5 max-sm:border-b sm:pl-6"><dt class="text-[0.64rem] font-semibold uppercase tracking-[0.26em] text-[#57514a]">E-Mail</dt><dd class="mt-1.5"><a href="mailto:{{ site.contact.email }}" class="break-all [font-family:Cormorant_Garamond,Georgia,serif] text-[1.6rem] font-medium text-[#1c1a17] no-underline hover:text-brand">{{ site.contact.email }}</a></dd></div>{{/ if }}
          {{# if site.contact.hours }}<div class="border-[#1c1a17]/20 py-5 max-sm:border-b sm:col-span-2 sm:border-t sm:text-center"><dt class="text-[0.64rem] font-semibold uppercase tracking-[0.26em] text-[#57514a]">Geöffnet</dt><dd class="mt-1.5 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.6rem] font-medium">{{ site.contact.hours }}</dd></div>{{/ if }}
          {{# if site.contact.whatsappUrl }}<div class="border-[#1c1a17]/20 py-5 sm:border-t sm:pl-6"><dt class="text-[0.64rem] font-semibold uppercase tracking-[0.26em] text-[#57514a]">WhatsApp</dt><dd class="mt-1.5"><a href="{{ site.contact.whatsappUrl }}" class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.6rem] font-medium text-[#1c1a17] no-underline hover:text-brand">{{ site.contact.whatsapp }}</a></dd></div>{{/ if }}
        </dl>
        {{/ if }}
        {{# if site.contact.responseTime }}<p class="mt-6 text-[0.9rem] text-[#57514a]">Wir antworten in der Regel {{ site.contact.responseTime }}.</p>{{/ if }}
      </div>
    </div>
  </div>
</section>

<section class="lining-nums bg-[#e6dfd1] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28">
    <div class="grid gap-6 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">1</span>Anfragen</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.enquiriesTitle }}</h2>
      </div>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-[#57514a] lg:col-span-5 lg:pb-2">{{ data.copy.enquiriesText }}</p>
    </div>
    <ul class="mt-12 grid border-t-4 border-double border-[#1c1a17] md:grid-cols-2 md:gap-x-12">
      {{# each data.enquiries.items }}
      <li class="border-b border-[#1c1a17]/20">
        {{# if site.contact.email }}<a href="mailto:{{ site.contact.email }}?subject={{ subject }}" class="group flex min-h-24 items-center justify-between gap-6 py-6 text-[#1c1a17] no-underline">{{ else }}<div class="flex min-h-24 items-center justify-between gap-6 py-6">{{/ if }}
          <span>
            <span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.75rem] font-medium leading-tight group-hover:text-brand">{{ title }}</span>
            <span class="mt-1 block text-[0.97rem] leading-relaxed text-[#57514a]">{{ text }}</span>
          </span>
          {{# if site.contact.email }}<span aria-hidden="true" class="grid size-11 shrink-0 place-items-center border border-[#1c1a17] transition-colors group-hover:border-brand group-hover:bg-brand group-hover:text-white">→</span>{{/ if }}
        {{# if site.contact.email }}</a>{{ else }}</div>{{/ if }}
      </li>
      {{/ each }}
    </ul>
    {{# unless site.contact.email }}{{# if site.contact.phone }}<p class="mt-8 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.5rem] font-medium">Für alle diese Anliegen erreichen Sie uns telefonisch unter <a href="tel:{{ site.contact.phone }}" class="text-[#1c1a17] underline decoration-brand underline-offset-4">{{ site.contact.phone }}</a>.</p>{{/ if }}{{/ unless }}
  </div>
</section>

<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto grid max-w-[88rem] gap-12 px-5 pt-20 sm:px-8 sm:pt-28 lg:grid-cols-12 lg:gap-10">
    <div class="lg:col-span-5">
      <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">2</span>Vor Ort</p>
      <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.4rem)] font-medium leading-none tracking-[-0.01em]">{{ data.copy.findTitle }}</h2>
      <p class="mt-6 max-w-md text-pretty [font-family:Cormorant_Garamond,Georgia,serif] text-[1.5rem] font-medium leading-snug">{{ data.copy.findText }}</p>
      <a href="/visit.html" class="group mt-9 inline-flex min-h-12 items-center gap-3 bg-brand px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-white no-underline transition-colors hover:bg-[#1c1a17]">Besuch planen <span aria-hidden="true" class="transition-transform group-hover:translate-x-1">→</span></a>
    </div>
    <ul class="border-t-4 border-double border-[#1c1a17] lg:col-span-6 lg:col-start-7">
      {{# each data.travel.items }}
      <li {{# if sample }}data-sample{{/ if }} class="grid gap-x-8 gap-y-1 border-b border-[#1c1a17]/20 py-5 sm:grid-cols-[9rem_minmax(0,1fr)]">
        <h3 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.4rem] font-semibold italic leading-tight text-brand">{{ how }}</h3>
        <p class="text-[0.98rem] leading-relaxed text-[#57514a]">{{ text }}</p>
      </li>
      {{/ each }}
    </ul>
  </div>
</section>
