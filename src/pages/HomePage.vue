<template>
  <main class="scroll-smooth">

    <!-- Bagian Profil -->
    <section
      class="container-side-boundaries grid grid-cols-1 md:grid-cols-[48%_52%] md:min-h-[88vh]"
    >
      <!-- LEFT: PROFILE INFORMATION -->
      <div class="flex items-center justify-center">
        <div class="w-full text-left px-5 py-14 md:py-20 animate-fade-up">
          <!-- Introduction -->
          <p class="mb-4 text-xs md:text-sm font-semibold uppercase tracking-[0.25em] text-accent">Hey, i'am</p>

          <!-- Name -->
          <h1
            class="font-display text-4xl sm:text-5xl md:text-[56px] font-semibold tracking-tight text-ink leading-[1.1]"
          >
            Maulana Ifandika
          </h1>

          <!-- Profession -->
          <p class="mt-4 text-base md:text-lg font-medium tracking-wide text-primary">
            Computer Science | Mathematics | Electronics
          </p>

          <div class="mt-6 h-[3px] w-16 rounded-full bg-gold"></div>

          <!-- Description -->
          <p class="mt-6 max-w-xl text-base md:text-[17px] leading-[1.8] text-slate-600">
            Welcome to my personal website. I love science, technology, and
            mathematics, especially in the field of software development. I
            prefer systems or back-end work, especially those related to logic.
            Some of my interests include Software Development (Mobile, Web),
            IoT, Artificial Intelligence, Linux, Computer Networks, Graphic
            Design, Video Editing, and more. I'm open to new things and always
            want to improve and be useful.
          </p>

          <!-- Social Media -->
          <div class="flex items-center gap-3 mt-8">
            <a
              v-for="social in socials"
              :key="social.name"
              :href="social.url"
              target="_blank"
              rel="noopener noreferrer"
              :aria-label="social.name"
              class="flex h-11 w-11 items-center justify-center rounded-full border border-line bg-white text-slate-600 transition duration-300 hover:-translate-y-0.5 hover:border-primary hover:bg-primary hover:text-white"
            >
              <Icon :icon="social.icon" class="w-5 h-5" />
            </a>
          </div>

          <!-- Download CV -->
          <div class="mt-10">
            <a
              href="/cv/cv.pdf"
              download
              class="inline-flex items-center justify-center rounded-md bg-primary px-8 py-3 text-sm font-semibold tracking-wide text-white shadow-sm transition duration-300 hover:bg-ink hover:shadow-md"
            >
              Download My CV
            </a>
          </div>

          <!-- Email -->
          <p class="mt-6 text-sm md:text-base text-slate-600">
            Contact me at

            <a
              href="mailto:maulana.ifandika@gmail.com"
              class="font-medium text-primary underline decoration-gold decoration-2 underline-offset-4 transition hover:text-accent"
            >
              maulana.ifandika@gmail.com
            </a>
          </p>
        </div>
      </div>

      <!-- RIGHT: PROFILE IMAGE -->
      <div class="relative flex items-end justify-center px-8 pt-6 md:px-0 md:pt-12">
        <img
          src="../assets/images/img_profile_ifandika.png"
          alt="Maulana Ifandika"
          class="relative z-10 w-full object-contain object-bottom"
        />
      </div>
    </section>

    <!-- Bagian Pendidikan -->
    <section class="section-educations py-20 md:py-28">
      <div class="container-side-boundaries px-5 flex flex-col">
        <p class="section-eyebrow" aria-hidden="true">01</p>
        <h1 class="section-title mb-4">
          My Educations
        </h1>

        <div class="entry-card">
          <h4 class="entry-meta">2024 - Present</h4>
          <h1 class="entry-title">Universitas Muhammadiyah Purworejo</h1>
          <h4 class="entry-sub font-medium text-slate-700">B.Sc. | Bachelor of Technology - BTech, Information Technology</h4>
          <h4 class="entry-sub">Grade 3.98/4.00</h4>
          <h4 class="entry-sub">Activities and societies: Software Engineering, Mathematics, Visual Communication Design</h4>
          <h4><a href="" class="entry-link">Detail...</a></h4>
        </div>

        <div class="entry-card">
          <h4 class="entry-meta">2021 - 2024</h4>
          <h1 class="entry-title">SMK TKM Teknik Purworejo</h1>
          <h4 class="entry-sub font-medium text-slate-700">Network and System Administration/Administrator</h4>
          <h4 class="entry-sub">Grade -</h4>
          <h4 class="entry-sub">Activities and societies: Linux (Debian), Mikrotik, Computer Networking, Fiber Optic</h4>
          <h4><a href="" class="entry-link">Detail...</a></h4>
        </div>
      </div>
    </section>

    <!-- Bagian Experiences -->
    <section class="section-experiences py-20 md:py-28">
      <div class="container-side-boundaries px-5 flex flex-col">
        <p class="section-eyebrow" aria-hidden="true">02</p>
        <h1 class="section-title mb-4">
          And Then Experiences
        </h1>

        <div class="entry-card">
          <h6 class="entry-meta">May 2025 - Apr 2026 · 1 yr</h6>
          <h1 class="entry-title">Head of the RPK (Research and Scientific Development) Division PK IMM AR Fachruddin</h1>
          <h6 class="entry-sub font-medium text-slate-700">Universitas Muhammadiyah Purworejo · Contract</h6>
          <h6 class="entry-sub !mt-0.5">Purworejo Regency, Central Java, Indonesia · Hybrid</h6>
          <div>
            <ul class="entry-list">
              <li>Management of field members in the routine work program of the RPK field
              </li>
              <li>Running field work programs (national film screenings, creation of field social media, RPK library website, essay training, PPK Ormawa)</li>
            </ul>
          </div>
          <h4><a href="" class="entry-link">Detail...</a></h4>
        </div>

        <div class="entry-card">
          <h6 class="entry-meta">May 2025 - Apr 2026 · 1 yr</h6>
          <h1 class="entry-title">Head of the RPK (Research and Scientific Development) Division PK IMM AR Fachruddin</h1>
          <h6 class="entry-sub font-medium text-slate-700">Universitas Muhammadiyah Purworejo · Contract</h6>
          <h6 class="entry-sub !mt-0.5">Purworejo Regency, Central Java, Indonesia · Hybrid</h6>
          <div>
            <ul class="entry-list">
              <li>Management of field members in the routine work program of the RPK field
              </li>
              <li>Running field work programs (national film screenings, creation of field social media, RPK library website, essay training, PPK Ormawa)</li>
            </ul>
          </div>
          <h4><a href="" class="entry-link">Detail...</a></h4>
        </div>

      </div>
    </section>

    <!-- Bagian Articles -->
    <section class="section-educations py-20 md:py-28">
      <div class="container-side-boundaries px-5 flex flex-col">
        <p class="section-eyebrow" aria-hidden="true">03</p>
        <h1 class="section-title mb-4">
          The article I wrote
        </h1>

        <div class="entry-card">
          <h4 class="entry-meta">October 2026</h4>
          <h1 class="entry-title">Determining the Head of a Laboratory Based on Candidate Data and Criterion Weights Using the SAW (Simple Additive Weighting) Method</h1>
          <h4 class="entry-sub">Article No-13 | At a university, an selection for a laboratory head is being held, with six candidates nominated. Each candidate possesses unique strengths or qualifications.</h4>
          <h4><a href="" class="entry-link">Read at Medium...</a></h4>
        </div>

        <div class="entry-card">
          <h4 class="entry-meta">October 2026</h4>
          <h1 class="entry-title">Determining the Head of a Laboratory Based on Candidate Data and Criterion Weights Using the SAW (Simple Additive Weighting) Method</h1>
          <h4 class="entry-sub">Article No-13 | At a university, an selection for a laboratory head is being held, with six candidates nominated. Each candidate possesses unique strengths or qualifications.</h4>
          <h4><a href="" class="entry-link">Read at Medium...</a></h4>
        </div>

        <div class="entry-card">
          <h4 class="entry-meta">October 2026</h4>
          <h1 class="entry-title">Determining the Head of a Laboratory Based on Candidate Data and Criterion Weights Using the SAW (Simple Additive Weighting) Method</h1>
          <h4 class="entry-sub">Article No-13 | At a university, an selection for a laboratory head is being held, with six candidates nominated. Each candidate possesses unique strengths or qualifications.</h4>
          <h4><a href="" class="entry-link">Read at Medium...</a></h4>
        </div>

        <div class="entry-card">
          <h4 class="entry-meta">October 2026</h4>
          <h1 class="entry-title">Determining the Head of a Laboratory Based on Candidate Data and Criterion Weights Using the SAW (Simple Additive Weighting) Method</h1>
          <h4 class="entry-sub">Article No-13 | At a university, an selection for a laboratory head is being held, with six candidates nominated. Each candidate possesses unique strengths or qualifications.</h4>
          <h4><a href="" class="entry-link">Read at Medium...</a></h4>
        </div>

        <h4 class="mt-12 w-full text-center"><a class="link-more" href="">Vie more in Medium...</a></h4>

      </div>
    </section>

    <!-- Bagian Certificates -->
    <section class="section-experiences py-20 md:py-28">
      <div class="container-side-boundaries px-5 flex flex-col">
        <p class="section-eyebrow" aria-hidden="true">04</p>
        <h1 class="section-title mb-4">
          Some of my Projects
        </h1>

        <div class="entry-card">
          <h6 class="entry-meta">December 2026</h6>
          <h1 class="entry-title">Project Aplikasi Desktop dengan JavaFX</h1>
          <h6 class="entry-sub font-medium text-slate-700">Desktop App | JavaFX | Java</h6>
          <div>
            <ul class="entry-list">
              <li>Projek ini adalah salah satu big project ketika saya kuliah S1</li>
              <li>Membuat aplikasi desktop menggunakan bahasa pemrograman JavaFX</li>
            </ul>
          </div>
          <h4><a href="" class="entry-link">Baca lebih lanjut....</a></h4>
        </div>

        <div class="entry-card">
          <h6 class="entry-meta">December 2026</h6>
          <h1 class="entry-title">Project Aplikasi Desktop dengan JavaFX</h1>
          <h6 class="entry-sub font-medium text-slate-700">Desktop App | JavaFX | Java</h6>
          <div>
            <ul class="entry-list">
              <li>Projek ini adalah salah satu big project ketika saya kuliah S1</li>
              <li>Membuat aplikasi desktop menggunakan bahasa pemrograman JavaFX</li>
            </ul>
          </div>
          <h4><a href="" class="entry-link">Baca lebih lanjut....</a></h4>
        </div>

        <h4 class="mt-12 w-full text-center"><a class="link-more" href="">Vie more my Projects...</a></h4>

      </div>
    </section>

    <!-- Bagian Sertifikat -->
    <section class="section-educations py-20 md:py-28">
      <div class="container-side-boundaries px-5 flex flex-col">
        <p class="section-eyebrow" aria-hidden="true">05</p>
        <h1 class="section-title mb-4">
          List of my Certificates
        </h1>

        <ul class="mt-6 divide-y divide-line overflow-hidden rounded-lg border border-line border-l-4 border-l-gold bg-white">
          <li class="px-6 py-4 text-[15px] md:text-base leading-relaxed text-slate-700 transition hover:bg-paper">
            2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="font-semibold text-primary underline decoration-gold decoration-2 underline-offset-4 transition hover:text-accent">View</a>
          </li>
          <li class="px-6 py-4 text-[15px] md:text-base leading-relaxed text-slate-700 transition hover:bg-paper">
            2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="font-semibold text-primary underline decoration-gold decoration-2 underline-offset-4 transition hover:text-accent">View</a>
          </li>
          <li class="px-6 py-4 text-[15px] md:text-base leading-relaxed text-slate-700 transition hover:bg-paper">
            2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="font-semibold text-primary underline decoration-gold decoration-2 underline-offset-4 transition hover:text-accent">View</a>
          </li>
          <li class="px-6 py-4 text-[15px] md:text-base leading-relaxed text-slate-700 transition hover:bg-paper">
            2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="font-semibold text-primary underline decoration-gold decoration-2 underline-offset-4 transition hover:text-accent">View</a>
          </li>
          <li class="px-6 py-4 text-[15px] md:text-base leading-relaxed text-slate-700 transition hover:bg-paper">
            2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="font-semibold text-primary underline decoration-gold decoration-2 underline-offset-4 transition hover:text-accent">View</a>
          </li>
          <li class="px-6 py-4 text-[15px] md:text-base leading-relaxed text-slate-700 transition hover:bg-paper">
            2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="font-semibold text-primary underline decoration-gold decoration-2 underline-offset-4 transition hover:text-accent">View</a>
          </li>
          <li class="px-6 py-4 text-[15px] md:text-base leading-relaxed text-slate-700 transition hover:bg-paper">
            2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="font-semibold text-primary underline decoration-gold decoration-2 underline-offset-4 transition hover:text-accent">View</a>
          </li>
          <li class="px-6 py-4 text-[15px] md:text-base leading-relaxed text-slate-700 transition hover:bg-paper">
            2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="font-semibold text-primary underline decoration-gold decoration-2 underline-offset-4 transition hover:text-accent">View</a>
          </li>
          <li class="px-6 py-4 text-[15px] md:text-base leading-relaxed text-slate-700 transition hover:bg-paper">
            2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="font-semibold text-primary underline decoration-gold decoration-2 underline-offset-4 transition hover:text-accent">View</a>
          </li>
          <li class="px-6 py-4 text-[15px] md:text-base leading-relaxed text-slate-700 transition hover:bg-paper">
            2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="font-semibold text-primary underline decoration-gold decoration-2 underline-offset-4 transition hover:text-accent">View</a>
          </li>
        </ul>

      </div>
    </section>

  </main>
</template>

<script setup>
import { Icon } from "@iconify/vue";

/**
 * Variabel ini menyimpan data untuk icon sosial media dibawah deskripsi atau bio pada bagian profil
 */
const socials = [
  {
    name: "Instagram",
    icon: "simple-icons:instagram",
    url: "https://instagram.com/",
  },
  {
    name: "GitHub",
    icon: "simple-icons:github",
    url: "https://github.com/",
  },
  {
    name: "Threads",
    icon: "simple-icons:threads",
    url: "https://www.threads.net/",
  },
  {
    name: "Pinterest",
    icon: "simple-icons:pinterest",
    url: "https://pinterest.com/",
  },
  {
    name: "LinkedIn",
    icon: "simple-icons:linkedin",
    url: "https://linkedin.com/",
  },
];
</script>