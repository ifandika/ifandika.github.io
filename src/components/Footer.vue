<script setup>
// Tahun otomatis untuk bagian hak cipta
const year = new Date().getFullYear()
</script>

<template>
  <div class="w-full">
    <section
      class="section-experiences flex items-center justify-center py-24 md:py-32 text-center"
    >
      <div class="container-side-boundaries flex flex-col items-center px-5">
        <div class="mb-10 h-[3px] w-16 rounded-full bg-gold"></div>

        <h1
          dir="rtl"
          lang="ar"
          class="font-arabic text-[40px] md:text-[72px] font-bold leading-[1.5] text-ink"
        >
          خَيْرُ النَّاسِ أَنْفَعُهُمْ لِلنَّاسِ
        </h1>
        <h1
          class="mt-6 max-w-3xl font-display text-[16px] md:text-[24px] font-medium italic leading-relaxed text-slate-600"
        >
          “Sebaik-baik manusia adalah yang paling bermanfaat bagi manusia.”
          <br>
          <span class="mt-3 inline-block text-[12px] md:text-sm font-semibold not-italic uppercase tracking-[0.18em] text-accent">
            (HR.Ahmad, ath-Thabrani, ad-Daruqutni)
          </span>
        </h1>
      </div>
    </section>

    <div class="py-6 text-center text-xs tracking-wide text-slate-500">
      © {{ year }} Maulana Ifandika
    </div>
  </div>
</template>