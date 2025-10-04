<template>
  <div>
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary sticky-top shadow-sm">
      <div class="container-fluid">
        <NuxtLink class="navbar-brand d-flex align-items-center gap-2" to="/">
          <i class="bi bi-lightning-charge-fill"></i>
          <span>Curso Vue </span>
        </NuxtLink>

        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#mainNavbar" aria-controls="mainNavbar" aria-expanded="false" aria-label="Toggle navigation">
          <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="mainNavbar">
          <ul class="navbar-nav me-auto mb-2 mb-lg-0">
            <li class="nav-item dropdown">
              <a class="nav-link dropdown-toggle d-flex align-items-center gap-1" href="#" id="leccionesDropdown" role="button" data-bs-toggle="dropdown" aria-expanded="false">
                <i class="bi bi-journal-text"></i>
                Lecciones
              </a>
              <ul class="dropdown-menu" aria-labelledby="leccionesDropdown">
                <li v-for="n in 15" :key="n">
                  <NuxtLink class="dropdown-item d-flex align-items-center gap-2" :to="`/lesson/${n}`">
                    <i class="bi bi-check2-square"></i>
                    Lección {{ n }}
                  </NuxtLink>
                </li>
              </ul>
            </li>
          </ul>

          <div class="d-flex gap-2">
            <a class="btn btn-outline-light btn-sm" href="https://vuejs.org/tutorial/" target="_blank" rel="noopener">
              <i class="bi bi-box-arrow-up-right"></i>
              Tutorial
            </a>
            <a class="btn btn-light btn-sm" href="https://nuxt.com" target="_blank" rel="noopener">
              <i class="bi bi-link-45deg"></i>
              Nuxt
            </a>
          </div>
        </div>
      </div>
    </nav>

    <main class="container py-4">
      <slot />
    </main>

    <footer class="border-top mt-5 py-3">
      <div class="container small text-muted d-flex justify-content-between">
        <span>Gerardo</span>
        <span class="d-none d-sm-inline">MI TRABAJO xd</span>
      </div>
    </footer>
  </div>
</template>