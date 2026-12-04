<template>
  <main class="overflow-y-auto snap-y snap-mandatory scroll-smooth">

    <!-- Bagian Profil -->
    <section
      class="container-side-boundaries grid grid-cols-1 md:grid-cols-[45%_55%] min-h-[95vh]"
    >
      <!-- LEFT: PROFILE INFORMATION -->
      <div class="flex items-center justify-center">
        <div class="w-full text-left p-5">
          <!-- Introduction -->
          <p class="text-base md:text-lg text-black mb-3">Hey, i'am</p>

          <!-- Name -->
          <h1
            class="text-4xl sm:text-5xl md:text-[55px] font-extrabold tracking-tight text-black leading-tight"
          >
            Maulana Ifandika
          </h1>

          <!-- Profession -->
          <p class="text-base md:text-lg text-black mt-3">
            Computer Science | Mathematics | Electronics
          </p>

          <!-- Description -->
          <p class="text-base md:text-[18px] text-black leading-[1.5] mt-6">
            Welcome to my personal website. I love science, technology, and
            mathematics, especially in the field of software development. I
            prefer systems or back-end work, especially those related to logic.
            Some of my interests include Software Development (Mobile, Web),
            IoT, Artificial Intelligence, Linux, Computer Networks, Graphic
            Design, Video Editing, and more. I'm open to new things and always
            want to improve and be useful.
          </p>

          <!-- Social Media -->
          <div class="flex items-center gap-5 mt-7">
            <a
              v-for="social in socials"
              :key="social.name"
              :href="social.url"
              target="_blank"
              rel="noopener noreferrer"
              :aria-label="social.name"
              class="text-black hover:text-gray-500 transition duration-300 hover:-translate-y-1"
            >
              <Icon :icon="social.icon" class="w-7 h-7" />
            </a>
          </div>

          <!-- Download CV -->
          <div class="mt-12">
            <a
              href="/cv/cv.pdf"
              download
              class="inline-flex items-center justify-center bg-[#F99417] hover:bg-[#eca44c] text-black font-bold text-lg px-8 py-3 rounded-lg transition duration-300"
            >
              Download My CV
            </a>
          </div>

          <!-- Email -->
          <p class="text-base md:text-lg text-black mt-5">
            Contact me at

            <a
              href="mailto:maulana.ifandika@gmail.com"
              class="underline underline-offset-2 hover:text-gray-500 transition"
            >
              maulana.ifandika@gmail.com
            </a>
          </p>
        </div>
      </div>

      <!-- RIGHT: PROFILE IMAGE -->
      <div class="flex items-bottom justify-center">
        <div>
          <img
            src="/src/assets/images/img_profile_ifandika.png"
            alt="Maulana Ifandika"
            class="h-full w-full object-contain object-bottom"
          />
        </div>
      </div>
    </section>

    <!-- Bagian Pendidikan -->
    <section class="section-educations min-h-[100vh] pt-10 pb-10">
      <div class="container-side-boundaries pl-5 pr-5 flex flex-col">
        <h1
          class="text-[28px] sm:text-5xl md:text-[55px] font-extrabold tracking-tight text-[#F99417]"
        >
          My Educations
        </h1>

        <div
          class="border-l-[4px] border-l-[#F99417] rounded-[10px] mt-10 p-5 inline-block bg-white"
        >
          <h4>2024 - Present</h4>
          <h1 class="text-[20px] md:text-[30px] font-bold">Universitas Muhammadiyah Purworejo</h1>
          <h4>B.Sc. | Bachelor of Technology - BTech, Information Technology</h4>
          <h4>Grade 3.98/4.00</h4>
          <h4>Activities and societies: Software Engineering, Mathematics, Visual Communication Design</h4>
          <h4><a href="" class="font-bold underline decoration-2">Detail...</a></h4>
        </div>

        <div
          class="border-l-[4px] border-l-[#F99417] rounded-[10px] mt-10 p-5 inline-block bg-white"
        >
          <h4>2021 - 2024</h4>
          <h1 class="text-[20px] md:text-[30px] font-bold">SMK TKM Teknik Purworejo</h1>
          <h4>Network and System Administration/Administrator</h4>
          <h4>Grade -</h4>
          <h4>Activities and societies: Linux (Debian), Mikrotik, Computer Networking, Fiber Optic</h4>
          <h4><a href="" class="font-bold underline decoration-2">Detail...</a></h4>
        </div>
      </div>
    </section>

    <!-- Bagian Experiences -->
    <section class="section-experiences min-h-[100vh] pt-10 pb-10">
      <div class="container-side-boundaries pl-5 pr-5 flex flex-col">
        <h1
          class="text-[28px] sm:text-5xl md:text-[55px] font-extrabold tracking-tight text-[#1a191e] text-right"
        >
          And Then Experiences
        </h1>

        <div
          class="text-white border-l-[4px] border-l-[#F99417] rounded-[10px] mt-10 p-5 inline-block bg-[#1a191e]"
        >
          <h6>May 2025 - Apr 2026 · 1 yr</h6>
          <h1 class="text-[20px] md:text-[28px] font-bold">Head of the RPK (Research and Scientific Development) Division PK IMM AR Fachruddin</h1>
          <h6>Universitas Muhammadiyah Purworejo · Contract</h6>
          <h6>Purworejo Regency, Central Java, Indonesia · Hybrid</h6>
          <br>
          <div>
            <ul>
              <li>- Management of field members in the routine work program of the RPK field
              </li>
              <li>- Running field work programs (national film screenings, creation of field social media, RPK library website, essay training, PPK Ormawa)</li>
            </ul>
          </div>
          <h4><a href="" class="font-bold underline decoration-2">Detail...</a></h4>
        </div>

        <div
          class="text-white border-l-[4px] border-l-[#F99417] rounded-[10px] mt-10 p-5 inline-block bg-[#1a191e]"
        >
          <h6>May 2025 - Apr 2026 · 1 yr</h6>
          <h1 class="text-[20px] md:text-[28px] font-bold">Head of the RPK (Research and Scientific Development) Division PK IMM AR Fachruddin</h1>
          <h6>Universitas Muhammadiyah Purworejo · Contract</h6>
          <h6>Purworejo Regency, Central Java, Indonesia · Hybrid</h6>
          <br>
          <div>
            <ul>
              <li>- Management of field members in the routine work program of the RPK field
              </li>
              <li>- Running field work programs (national film screenings, creation of field social media, RPK library website, essay training, PPK Ormawa)</li>
            </ul>
          </div>
          <h4><a href="" class="font-bold underline decoration-2">Detail...</a></h4>
        </div>

      </div>
    </section>

    <!-- Bagian Articles -->
    <section class="section-educations min-h-[100vh] pt-10 pb-10">
      <div class="container-side-boundaries pl-5 pr-5 flex flex-col">
        <h1
          class="text-[28px] sm:text-5xl md:text-[55px] font-extrabold tracking-tight text-[#F99417]"
        >
          The article I wrote
        </h1>

        <div
          class="border-l-[4px] border-l-[#F99417] rounded-[10px] mt-10 p-5 inline-block bg-white"
        >
          <h4>October 2026</h4>
          <h1 class="text-[20px] md:text-[30px] font-bold">Determining the Head of a Laboratory Based on Candidate Data and Criterion Weights Using the SAW (Simple Additive Weighting) Method</h1>
          <h4>Article No-13 | At a university, an selection for a laboratory head is being held, with six candidates nominated. Each candidate possesses unique strengths or qualifications.</h4>
          <h4><a href="" class="font-bold underline decoration-2">Read at Medium...</a></h4>
        </div>
        
        <div
          class="border-l-[4px] border-l-[#F99417] rounded-[10px] mt-10 p-5 inline-block bg-white"
        >
          <h4>October 2026</h4>
          <h1 class="text-[20px] md:text-[30px] font-bold">Determining the Head of a Laboratory Based on Candidate Data and Criterion Weights Using the SAW (Simple Additive Weighting) Method</h1>
          <h4>Article No-13 | At a university, an selection for a laboratory head is being held, with six candidates nominated. Each candidate possesses unique strengths or qualifications.</h4>
          <h4><a href="" class="font-bold underline decoration-2">Read at Medium...</a></h4>
        </div>
        <div
          class="border-l-[4px] border-l-[#F99417] rounded-[10px] mt-10 p-5 inline-block bg-white"
        >
          <h4>October 2026</h4>
          <h1 class="text-[20px] md:text-[30px] font-bold">Determining the Head of a Laboratory Based on Candidate Data and Criterion Weights Using the SAW (Simple Additive Weighting) Method</h1>
          <h4>Article No-13 | At a university, an selection for a laboratory head is being held, with six candidates nominated. Each candidate possesses unique strengths or qualifications.</h4>
          <h4><a href="" class="font-bold underline decoration-2">Read at Medium...</a></h4>
        </div>

        <div
          class="border-l-[4px] border-l-[#F99417] rounded-[10px] mt-10 p-5 inline-block bg-white"
        >
          <h4>October 2026</h4>
          <h1 class="text-[20px] md:text-[30px] font-bold">Determining the Head of a Laboratory Based on Candidate Data and Criterion Weights Using the SAW (Simple Additive Weighting) Method</h1>
          <h4>Article No-13 | At a university, an selection for a laboratory head is being held, with six candidates nominated. Each candidate possesses unique strengths or qualifications.</h4>
          <h4><a href="" class="font-bold underline decoration-2">Read at Medium...</a></h4>
        </div>

        <h4 class="mt-10 text-white w-full text-center"><a class="underline" href="">Vie more in Medium...</a></h4>

      </div>
    </section>

    <!-- Bagian Certificates -->
    <section class="section-experiences min-h-[100vh] pt-10 pb-10">
      <div class="container-side-boundaries pl-5 pr-5 flex flex-col">
        <h1
          class="text-[28px] sm:text-5xl md:text-[55px] font-extrabold tracking-tight text-[#1a191e] text-right"
        >
          Some of my Projects
        </h1>

        <div
          class="text-white border-l-[4px] border-l-[#F99417] rounded-[10px] mt-10 p-5 inline-block bg-[#1a191e]"
        >
          <h6>December 2026</h6>
          <h1 class="text-[20px] md:text-[28px] font-bold">Project Aplikasi Desktop dengan JavaFX</h1>
          <h6>Desktop App | JavaFX | Java</h6>
          <div>
            <ul>
              <li>- Projek ini adalah salah satu big project ketika saya kuliah S1</li>
              <li>- Membuat aplikasi desktop menggunakan bahasa pemrograman JavaFX</li>
            </ul>
          </div>
          <br>
          <h4><a href="" class="font-bold underline decoration-2">Baca lebih lanjut....</a></h4>
        </div>

        <div
          class="text-white border-l-[4px] border-l-[#F99417] rounded-[10px] mt-10 p-5 inline-block bg-[#1a191e]"
        >
          <h6>December 2026</h6>
          <h1 class="text-[20px] md:text-[28px] font-bold">Project Aplikasi Desktop dengan JavaFX</h1>
          <h6>Desktop App | JavaFX | Java</h6>
          <div>
            <ul class="list-disc">
              <li>Projek ini adalah salah satu big project ketika saya kuliah S1</li>
              <li>Membuat aplikasi desktop menggunakan bahasa pemrograman JavaFX</li>
            </ul>
          </div>
          <br>
          <h4><a href="" class="font-bold underline decoration-2">Baca lebih lanjut....</a></h4>
        </div>
        
        <h4 class="mt-10 w-full text-center"><a class="underline" href="">Vie more my Projects...</a></h4>

      </div>
    </section>

    <section class="section-educations min-h-[100vh] pt-10 pb-10">
      <div class="container-side-boundaries pl-5 pr-5 flex flex-col">
        <h1
          class="text-[28px] sm:text-5xl md:text-[55px] font-extrabold tracking-tight text-[#F99417]"
        >
          List of my Certificates
        </h1>

        <div class="mt-10 ml-5">
          <ul class="list-disc text-[20px] text-white">
            <li class="mb-3">2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="underline">View</a></li>
            <li class="mb-3">2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="underline">View</a></li>
            <li class="mb-3">2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="underline">View</a></li>
            <li class="mb-3">2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="underline">View</a></li>
            <li class="mb-3">2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="underline">View</a></li>
            <li class="mb-3">2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="underline">View</a></li>
            <li class="mb-3">2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="underline">View</a></li>
            <li class="mb-3">2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="underline">View</a></li>
            <li class="mb-3">2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="underline">View</a></li>
            <li class="mb-3">2026 / APPRECIATE / PEKAN SAINTEK UMPWR: Lomba Essay Smart Word, Smart Minds : Sains dan Teknologi Untuk Peradaban Modern - <a href="" class="underline">View</a></li>
          </ul>
        </div>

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
