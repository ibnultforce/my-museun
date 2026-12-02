---
title: Home
url: /
fonts: ["https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600&display=swap"]
---
<section class="lining-nums relative isolate overflow-hidden bg-[#f2ede3] text-[#1c1a17]">
  <div class="border-b border-[#1c1a17]/15">
    <div class="mx-auto flex max-w-[88rem] flex-wrap items-center gap-x-8 gap-y-1.5 px-5 py-3 text-[0.68rem] font-semibold uppercase tracking-[0.22em] text-[#57514a] sm:px-8">
      {{# if site.contact.hours }}<p class="flex items-center gap-2.5"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Open {{ site.contact.hours }}</p>{{/ if }}
      {{# if site.contact.address }}<p class="max-sm:hidden">{{ site.contact.address }}</p>{{/ if }}
      <p class="lg:ml-auto">{{ data.copy.admissionLine }}</p>
    </div>
  </div>

  <div class="mx-auto max-w-[88rem] px-5 pt-10 sm:px-8 sm:pt-14 lg:pt-16">
    <div aria-hidden="true" class="h-[7px] border-y-2 border-[#1c1a17]"></div>
    <h1 class="text-balance py-6 text-center [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.6rem,8vw,8.75rem)] font-medium uppercase leading-[0.9] tracking-[0.045em] sm:py-8">{{ site.name }}</h1>
    <div aria-hidden="true" class="h-px bg-[#1c1a17]"></div>
    <p class="mt-4 text-center text-[0.66rem] font-semibold uppercase leading-relaxed tracking-[0.38em] text-[#57514a] sm:text-[0.72rem] sm:tracking-[0.46em]">{{ data.copy.inscription }}</p>
  </div>

  <div class="mx-auto grid max-w-[88rem] gap-12 px-5 pb-16 pt-12 sm:px-8 sm:pt-16 lg:grid-cols-[minmax(0,1fr)_16.5rem] lg:gap-10 lg:pb-24 xl:grid-cols-[minmax(0,1fr)_21rem] xl:gap-20">
    <div class="relative min-w-0">
      <h2 class="sr-only">Now showing</h2>
      <div aria-hidden="true" class="absolute inset-x-0 top-[1px] h-px bg-[#1c1a17]/25 max-lg:hidden"></div>
      <ul class="-mx-5 flex snap-x snap-mandatory scroll-px-5 gap-6 overflow-x-auto px-5 pb-2 sm:scroll-px-8 [scrollbar-width:none] sm:-mx-8 sm:gap-8 sm:px-8 lg:mx-0 lg:snap-none lg:items-start lg:gap-9 lg:overflow-visible lg:px-0 xl:gap-12">
        {{# each data.showing.items }}
        <li {{# if sample }}data-sample{{/ if }} class="group/ban relative flex h-[31rem] w-[76%] shrink-0 snap-start flex-col sm:h-[34rem] sm:w-[44%] lg:h-[32rem] lg:w-auto lg:flex-1 lg:first:h-[39rem] lg:first:flex-[1.5] lg:nth-3:h-[35rem]">
          <span aria-hidden="true" class="absolute -inset-x-2 top-0 z-10 flex h-[5px] items-center justify-between bg-[#1c1a17]"><span class="-ml-1.5 size-2.5 rounded-full bg-[#1c1a17]"></span><span class="-mr-1.5 size-2.5 rounded-full bg-[#1c1a17]"></span></span>
          <a href="{{# if link }}{{ link }}{{ else }}/exhibitions.html#{{ slug }}{{/ if }}" class="group flex min-h-0 flex-1 flex-col text-[#1c1a17] no-underline focus-visible:outline-offset-4">
            <div class="mt-[5px] flex min-h-0 flex-1 overflow-hidden bg-brand [clip-path:polygon(0_0,100%_0,100%_100%,50%_calc(100%-1.6rem),0_100%)]">
              <div class="flex w-[4.75rem] shrink-0 justify-center pb-12 pt-6 text-white sm:w-20 lg:w-14 lg:group-first/ban:w-20 xl:w-[4.75rem] xl:group-first/ban:w-24">
                <h3 class="[writing-mode:vertical-rl] [font-family:Cormorant_Garamond,Georgia,serif] text-[2.15rem] font-medium italic leading-[0.95] tracking-[-0.01em] sm:text-[2.35rem] lg:text-[1.85rem] lg:group-first/ban:text-[2.7rem] xl:text-[2.2rem] xl:group-first/ban:text-[3.2rem]">{{ title }}</h3>
              </div>
              <div class="relative min-w-0 flex-1 overflow-hidden">
                <img data-photo="{{ slug }}" src="{{ image }}" alt="{{ imageAlt }}" width="1000" height="1600" class="h-full w-full object-cover transition-transform duration-700 group-hover:scale-[1.03]">
              </div>
            </div>
            <div class="mt-4 pr-2">
              <p class="flex items-center gap-2 text-[0.62rem] font-semibold uppercase tracking-[0.24em] text-brand"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>Now showing</p>
              <p class="mt-1.5 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.25rem] font-medium italic leading-snug group-hover:text-brand">{{ subtitle }}</p>
              <p class="mt-1 text-[0.66rem] font-semibold uppercase tracking-[0.2em] text-[#57514a]">{{ dates }} <span aria-hidden="true">·</span> {{ place }}</p>
            </div>
          </a>
        </li>
        {{/ each }}
      </ul>
    </div>

    <aside class="lg:pt-1">
      <div class="h-[7px] border-y-2 border-[#1c1a17]" aria-hidden="true"></div>
      <p class="mt-6 text-[0.68rem] font-semibold uppercase tracking-[0.26em] text-[#57514a]">Welcome</p>
      <p class="mt-3 text-pretty [font-family:Cormorant_Garamond,Georgia,serif] text-[1.65rem] font-medium leading-[1.18]">{{ site.description }}</p>
      <div class="mt-8 grid gap-3">
        <a href="/visit.html" class="group/b inline-flex min-h-12 items-center justify-between gap-3 bg-brand px-5 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-white no-underline transition-colors hover:bg-[#1c1a17]">Plan your visit <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>
        <a href="/exhibitions.html" class="group/b inline-flex min-h-12 items-center justify-between gap-3 border border-[#1c1a17] px-5 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-[#1c1a17] no-underline transition-colors hover:bg-[#1c1a17] hover:text-[#f2ede3]">All exhibitions <span aria-hidden="true" class="transition-transform group-hover/b:translate-x-1">→</span></a>
      </div>
      {{# each data.events.items }}{{# if @first }}
      <a href="/whats-on.html" class="group mt-10 block border-t border-[#1c1a17]/20 pt-5 text-[#1c1a17] no-underline">
        <p class="text-[0.68rem] font-semibold uppercase tracking-[0.26em] text-[#57514a]">Next at the museum</p>
        <div class="mt-3 flex items-start gap-4">
          <p class="shrink-0 text-center"><span class="block text-[0.62rem] font-semibold uppercase tracking-[0.2em] text-[#57514a]">{{ weekday }}</span><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[2.6rem] font-medium leading-none">{{ day }}</span><span class="block text-[0.62rem] font-semibold uppercase tracking-[0.2em] text-[#57514a]">{{ month }}</span></p>
          <p class="pt-1"><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.3rem] font-medium italic leading-tight group-hover:text-brand">{{ title }}</span><span class="mt-1.5 block text-sm text-[#57514a]">{{ time }} · {{ price }}</span></p>
        </div>
      </a>
      {{/ if }}{{/ each }}
    </aside>
  </div>
</section>

<section class="lining-nums relative overflow-hidden bg-[#e6dfd1] text-[#1c1a17]">
  <div class="mx-auto grid max-w-[88rem] items-center gap-12 px-5 py-20 sm:px-8 sm:py-28 lg:grid-cols-12 lg:gap-10 lg:py-32">
    <figure class="lg:col-span-7">
      <div class="bg-[#fbf9f4] p-3 shadow-[0_1px_0_rgb(28_26_23/0.08),0_30px_60px_-34px_rgb(28_26_23/0.55)] sm:p-5 lg:p-6">
        <img data-photo="building" src="/assets/img/kit/portico/building.webp" alt="The museum’s stone front with its columns and wide steps, in black and white" width="1600" height="1100" loading="lazy" class="block aspect-[16/11] w-full object-cover ring-1 ring-[#1c1a17]/10">
      </div>
      <figcaption class="mt-5 flex justify-end">
        <span class="max-w-xs border-l-2 border-brand bg-[#fbf9f4] px-4 py-3 text-[0.8rem] leading-snug text-[#57514a] shadow-[0_1px_0_rgb(28_26_23/0.1)]"><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.1rem] font-semibold italic text-[#1c1a17]">{{ site.name }}</span>{{ data.copy.buildingCaption }}</span>
      </figcaption>
    </figure>
    <div class="lg:col-span-5 lg:pl-6 xl:pl-10">
      <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">1</span>The museum</p>
      <h2 class="mt-6 text-balance [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,4.6vw,4.4rem)] font-medium leading-[1.02] tracking-[-0.01em]">{{ data.copy.introTitle }}</h2>
      <p class="mt-6 max-w-lg text-lg leading-relaxed text-[#57514a]">{{ data.copy.introText }}</p>
      <a href="/about.html" class="group mt-9 inline-flex min-h-11 items-center gap-3 border-b-2 border-brand text-[0.75rem] font-semibold uppercase tracking-[0.18em] text-[#1c1a17] no-underline transition-colors hover:text-brand">Our story <span aria-hidden="true" class="transition-transform group-hover:translate-x-1">→</span></a>
    </div>
  </div>
</section>

<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28">
    <div class="grid gap-8 border-b-4 border-double border-[#1c1a17] pb-8 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">2</span>What’s on</p>
        <h2 class="mt-6 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-[1] tracking-[-0.01em]">{{ data.copy.programmeTitle }}</h2>
      </div>
      <div class="lg:col-span-5 lg:pb-2">
        <p class="max-w-md text-[1.05rem] leading-relaxed text-[#57514a]">{{ data.copy.programmeText }}</p>
        <a href="/whats-on.html" class="group mt-6 inline-flex min-h-11 items-center gap-3 border-b-2 border-brand text-[0.75rem] font-semibold uppercase tracking-[0.18em] text-[#1c1a17] no-underline transition-colors hover:text-brand">The full programme <span aria-hidden="true" class="transition-transform group-hover:translate-x-1">→</span></a>
      </div>
    </div>
    <ol>
      {{# each data.events.items }}
      <li {{# if sample }}data-sample{{/ if }} class="grid grid-cols-[4.5rem_minmax(0,1fr)] gap-x-5 gap-y-3 border-b border-[#1c1a17]/20 py-7 sm:grid-cols-[6.5rem_minmax(0,1fr)] md:grid-cols-[7rem_9rem_minmax(0,1fr)_13rem] md:gap-x-8 lg:grid-cols-[8rem_10rem_minmax(0,1fr)_16rem]">
        <p class="row-span-2 text-center md:row-span-1"><span class="block text-[0.64rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">{{ weekday }}</span><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[3.4rem] font-medium leading-[0.95] sm:text-[4.2rem]">{{ day }}</span><span class="block text-[0.64rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]">{{ month }}</span></p>
        <p class="self-start md:pt-3"><span class="inline-block border border-[#1c1a17] px-2.5 py-1 text-[0.8rem] font-semibold tabular-nums">{{ time }}</span></p>
        <div class="col-start-2 md:col-start-auto md:pt-2">
          <h3 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[1.65rem] font-medium italic leading-tight sm:text-[1.9rem]">{{ title }}</h3>
          <p class="mt-2 max-w-xl text-[0.98rem] leading-relaxed text-[#57514a]">{{ summary }}</p>
        </div>
        <dl class="col-start-2 grid gap-1 text-[0.85rem] md:col-start-auto md:pt-3 md:text-right">
          <div><dt class="sr-only">Type</dt><dd class="text-[0.66rem] font-semibold uppercase tracking-[0.22em] text-brand">{{ type }}</dd></div>
          <div><dt class="sr-only">Where</dt><dd class="text-[#57514a]">{{ where }}</dd></div>
          <div><dt class="sr-only">Price</dt><dd class="font-medium">{{ price }}</dd></div>
        </dl>
      </li>
      {{/ each }}
    </ol>
  </div>
</section>

<section class="lining-nums relative isolate overflow-hidden bg-brand text-white [&_:focus-visible]:outline-[#f2ede3]">
  <div aria-hidden="true" class="absolute inset-0 -z-10 bg-[linear-gradient(180deg,rgb(0_0_0/0.18),transparent_22%,transparent_80%,rgb(0_0_0/0.22))]"></div>
  <div class="mx-auto max-w-[88rem] px-5 py-20 sm:px-8 sm:py-28 lg:py-32">
    <div class="grid gap-8 lg:grid-cols-12 lg:items-end">
      <div class="lg:col-span-7">
        <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-white/80"><span aria-hidden="true" class="grid size-7 place-items-center bg-white [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-brand">3</span>From the collection</p>
        <h2 class="mt-6 text-balance [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-[1] tracking-[-0.01em]">{{ data.copy.collectionTitle }}</h2>
      </div>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-white/85 lg:col-span-5 lg:pb-2">{{ data.copy.collectionText }}</p>
    </div>

    <ul class="mt-16 grid grid-cols-2 items-start gap-x-5 gap-y-12 sm:flex sm:flex-wrap sm:items-center sm:justify-center sm:gap-x-10 sm:gap-y-14 lg:mt-24 lg:flex-nowrap lg:justify-between lg:gap-8 lg:pb-40">
      {{# each data.objects.items }}
      <li {{# if sample }}data-sample{{/ if }} class="relative max-sm:first:col-span-2 max-sm:first:mx-auto max-sm:first:w-4/5 sm:w-[24%] sm:first:w-[34%] sm:nth-2:w-[25%] sm:nth-3:w-[27%] sm:nth-4:w-[32%] lg:w-[14%] lg:first:w-[21%] lg:nth-2:w-[15%] lg:nth-3:w-[18%] lg:nth-4:w-[22%]">
        <figure>
          <div class="bg-[#f7f3ea] p-[7%] shadow-[0_0_0_1px_#cdb06e,0_0_0_5px_rgb(28_26_23/0.35),0_28px_50px_-18px_rgb(0_0_0/0.6)]">
            <img data-photo="{{ slug }}" src="{{ image }}" alt="{{ imageAlt }}" width="{{ width }}" height="{{ height }}" loading="lazy" class="block h-auto w-full shadow-[0_0_0_1px_rgb(28_26_23/0.12)]">
          </div>
          <figcaption class="mt-5 max-w-[16rem] bg-[#f7f3ea] px-3.5 py-3 text-[0.75rem] leading-snug text-[#57514a] lg:absolute lg:left-0 lg:top-full lg:w-[max(100%,13rem)]">
            <span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.05rem] font-semibold italic leading-tight text-[#1c1a17]">{{ title }}</span>
            <span class="mt-1 block">{{ maker }}, {{ date }}</span>
            <span class="block">{{ medium }}</span>
            <span class="mt-1.5 block text-[0.62rem] font-semibold uppercase tracking-[0.18em] tabular-nums">{{ number }}</span>
          </figcaption>
        </figure>
      </li>
      {{/ each }}
    </ul>

    <div class="mt-16 flex sm:justify-center lg:mt-4">
      <a href="/collection.html" class="group inline-flex min-h-12 items-center gap-3 border border-white/70 px-6 text-[0.75rem] font-semibold uppercase tracking-[0.18em] text-white no-underline transition-colors hover:bg-white hover:text-[#1c1a17]">Explore the collection <span aria-hidden="true" class="transition-transform group-hover:translate-x-1">→</span></a>
    </div>
  </div>
</section>

<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto grid max-w-[88rem] items-center gap-y-0 px-5 py-20 sm:px-8 sm:py-28 lg:grid-cols-12 lg:py-32">
    <div class="relative lg:col-span-8 lg:col-start-5 lg:row-start-1">
      <img data-photo="learning" src="/assets/img/kit/portico/learning.webp" alt="A class of schoolchildren gathered round a museum educator, handling an old object at a table in a gallery" width="1600" height="1100" loading="lazy" class="block aspect-[4/3] w-full object-cover sm:aspect-[16/11]">
    </div>
    <div class="relative z-10 -mt-10 bg-[#fbf9f4] p-7 shadow-[0_30px_60px_-34px_rgb(28_26_23/0.5)] sm:mx-8 sm:-mt-16 sm:p-10 lg:col-span-5 lg:col-start-1 lg:row-start-1 lg:mx-0 lg:mt-0 lg:p-12">
      <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#57514a]"><span aria-hidden="true" class="grid size-7 place-items-center bg-brand [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-white">4</span>Learning</p>
      <h2 class="mt-5 text-balance [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.2rem,3.8vw,3.5rem)] font-medium leading-[1.02]">{{ data.copy.learningTitle }}</h2>
      <p class="mt-5 text-[1.02rem] leading-relaxed text-[#57514a]">{{ data.copy.learningText }}</p>
      <ul class="mt-8 border-t border-[#1c1a17]/20">
        <li><a href="/learning.html#schools" class="group flex min-h-14 items-center justify-between gap-4 border-b border-[#1c1a17]/20 py-3 text-[#1c1a17] no-underline"><span><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.35rem] font-semibold leading-tight group-hover:text-brand">Schools</span><span class="block text-sm text-[#57514a]">{{ data.copy.schoolsLine }}</span></span><span aria-hidden="true" class="text-brand transition-transform group-hover:translate-x-1">→</span></a></li>
        <li><a href="/learning.html#families" class="group flex min-h-14 items-center justify-between gap-4 border-b border-[#1c1a17]/20 py-3 text-[#1c1a17] no-underline"><span><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.35rem] font-semibold leading-tight group-hover:text-brand">Families</span><span class="block text-sm text-[#57514a]">{{ data.copy.familiesLine }}</span></span><span aria-hidden="true" class="text-brand transition-transform group-hover:translate-x-1">→</span></a></li>
        <li><a href="/learning.html#adults" class="group flex min-h-14 items-center justify-between gap-4 border-b border-[#1c1a17]/20 py-3 text-[#1c1a17] no-underline"><span><span class="block [font-family:Cormorant_Garamond,Georgia,serif] text-[1.35rem] font-semibold leading-tight group-hover:text-brand">Adults and groups</span><span class="block text-sm text-[#57514a]">{{ data.copy.adultsLine }}</span></span><span aria-hidden="true" class="text-brand transition-transform group-hover:translate-x-1">→</span></a></li>
      </ul>
    </div>
  </div>
</section>

<section class="lining-nums relative isolate overflow-hidden bg-[#1c1a17] text-[#f2ede3] [&_:focus-visible]:outline-[#f2ede3]">
  <div class="mx-auto grid max-w-[88rem] gap-14 px-5 py-20 sm:px-8 sm:py-28 lg:grid-cols-12 lg:items-center lg:gap-10 lg:py-32">
    <div class="lg:col-span-6">
      <p class="flex items-center gap-3 text-[0.68rem] font-semibold uppercase tracking-[0.24em] text-[#b8ad99]"><span aria-hidden="true" class="grid size-7 place-items-center bg-[#cdb06e] [font-family:Cormorant_Garamond,Georgia,serif] text-[0.95rem] font-semibold tracking-normal text-[#1c1a17]">5</span>Support us</p>
      <h2 class="mt-6 text-balance [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(2.4rem,5vw,4.6rem)] font-medium leading-[1] tracking-[-0.01em]">{{ data.copy.supportTitle }}</h2>
      <p class="mt-6 max-w-lg text-[1.05rem] leading-relaxed text-[#b8ad99]">{{ data.copy.supportText }}</p>
      <div class="mt-10 flex flex-wrap items-center gap-x-8 gap-y-4">
        <a href="/support.html" class="group inline-flex min-h-12 items-center gap-3 bg-[#cdb06e] px-6 text-[0.75rem] font-semibold uppercase tracking-[0.18em] text-[#1c1a17] no-underline transition-colors hover:bg-[#f2ede3]">Become a Friend <span aria-hidden="true" class="transition-transform group-hover:translate-x-1">→</span></a>
        <a href="/support.html#give" class="inline-flex min-h-11 items-center border-b border-[#f2ede3]/40 text-[0.75rem] font-semibold uppercase tracking-[0.18em] text-[#f2ede3] no-underline transition-colors hover:border-[#f2ede3]">Other ways to give</a>
      </div>
    </div>
    <div class="lg:col-span-5 lg:col-start-8">
      {{# each data.levels.items }}{{# if @first }}
      <div {{# if sample }}data-sample{{/ if }} class="border border-[#cdb06e]/60 p-2">
        <div class="border border-[#cdb06e]/30 px-6 py-9 text-center sm:px-10">
          <p class="text-[0.66rem] font-semibold uppercase tracking-[0.32em] text-[#cdb06e]">{{ name }}</p>
          <p class="mt-4 [font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(4.5rem,11vw,7.5rem)] font-medium leading-[0.85] text-[#f2ede3]">{{ price }}</p>
          <p class="mt-2 [font-family:Cormorant_Garamond,Georgia,serif] text-xl italic text-[#b8ad99]">{{ period }}</p>
          <ul class="mx-auto mt-8 max-w-xs border-t border-[#f2ede3]/15 text-left text-[0.95rem]">
            {{# each benefits }}<li class="flex items-baseline gap-3 border-b border-[#f2ede3]/15 py-3"><span aria-hidden="true" class="size-1.5 shrink-0 -translate-y-0.5 rotate-45 bg-[#cdb06e]"></span>{{ this }}</li>{{/ each }}
          </ul>
        </div>
      </div>
      {{/ if }}{{/ each }}
    </div>
  </div>
</section>

<section class="lining-nums bg-[#f2ede3] text-[#1c1a17]">
  <div class="mx-auto max-w-[88rem] px-5 pt-20 sm:px-8 sm:pt-28">
    <div class="grid gap-10 lg:grid-cols-12 lg:items-end">
      <h2 class="[font-family:Cormorant_Garamond,Georgia,serif] text-[clamp(3rem,8vw,7.5rem)] font-medium uppercase leading-[0.9] tracking-[0.03em] lg:col-span-7">{{ data.copy.visitTitle }}</h2>
      <p class="max-w-md text-[1.05rem] leading-relaxed text-[#57514a] lg:col-span-5 lg:pb-3">{{ data.copy.visitText }}</p>
    </div>
    <div aria-hidden="true" class="mt-10 h-[7px] border-y-2 border-[#1c1a17]"></div>
    <dl class="grid md:grid-cols-3">
      <div class="border-b border-[#1c1a17]/20 py-7 md:border-b-0 md:border-r md:pr-8">
        <dt class="text-[0.66rem] font-semibold uppercase tracking-[0.26em] text-[#57514a]">Opening hours</dt>
        <dd class="mt-3 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.6rem] font-medium leading-snug">{{# if site.contact.hours }}{{ site.contact.hours }}{{ else }}{{ data.copy.hoursFallback }}{{/ if }}</dd>
      </div>
      <div class="border-b border-[#1c1a17]/20 py-7 md:border-b-0 md:border-r md:px-8">
        <dt class="text-[0.66rem] font-semibold uppercase tracking-[0.26em] text-[#57514a]">Admission</dt>
        <dd class="mt-3 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.6rem] font-medium leading-snug">{{ data.copy.admissionLine }}</dd>
      </div>
      <div class="py-7 md:pl-8">
        <dt class="text-[0.66rem] font-semibold uppercase tracking-[0.26em] text-[#57514a]">Getting here</dt>
        <dd class="mt-3 [font-family:Cormorant_Garamond,Georgia,serif] text-[1.6rem] font-medium leading-snug">{{# if site.contact.address }}{{ site.contact.address }}{{ else }}{{ data.copy.travelLine }}{{/ if }}</dd>
        {{# if site.contact.address }}<dd class="mt-2 text-[0.95rem] text-[#57514a]">{{ data.copy.travelLine }}</dd>{{/ if }}
      </div>
    </dl>
    <div class="flex flex-col gap-4 border-t border-[#1c1a17] pt-6 sm:flex-row sm:items-center sm:justify-between">
      <p class="flex items-center gap-3 text-[0.95rem] text-[#57514a]"><span aria-hidden="true" class="size-1.5 rotate-45 bg-brand"></span>{{ data.copy.accessLine }}</p>
      <a href="/visit.html" class="group inline-flex min-h-12 items-center justify-between gap-6 bg-brand px-6 text-[0.75rem] font-semibold uppercase tracking-[0.16em] text-white no-underline transition-colors hover:bg-[#1c1a17]">Everything about visiting <span aria-hidden="true" class="transition-transform group-hover:translate-x-1">→</span></a>
    </div>
  </div>
</section>
