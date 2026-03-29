<template>
  <nav class="navbar navbar-expand-lg navbar-light bg-white shadow-sm sticky-top">
    <div class="container">
      
      <router-link class="navbar-brand fw-bolder text-primary d-flex align-items-center gap-2" to="/">
        <span class="fs-4">✨</span> Project n8n
      </router-link>

      <button 
        class="navbar-toggler border-0 shadow-none" 
        type="button" 
        data-bs-toggle="collapse" 
        data-bs-target="#navbarNav" 
        aria-controls="navbarNav" 
        aria-expanded="false" 
        aria-label="Toggle navigation"
      >
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav ms-auto gap-2">
          <li class="nav-item">
            <router-link 
              to="/" 
              class="nav-link fw-semibold px-3 rounded"
              exact-active-class="active bg-primary-subtle text-primary"
            >
              🏠 หน้าหลัก (Home)
            </router-link>
          </li>
          <li class="nav-item">
            <router-link 
              to="/about" 
              class="nav-link fw-semibold px-3 rounded"
              exact-active-class="active bg-primary-subtle text-primary"
            >
              ℹ️ เกี่ยวกับเรา (About)
            </router-link>
          </li>
          <li class="nav-item">
            <router-link 
              to="/Newproduct" 
              class="nav-link fw-semibold px-3 rounded"
              exact-active-class="active bg-primary-subtle text-primary"
            >
              เพิ่มสินค้า (Newproduct)
            </router-link>
          </li>
           <li class="nav-item">
            <router-link 
              to="/product" 
              class="nav-link fw-semibold px-3 rounded"
              exact-active-class="active bg-primary-subtle text-primary"
            >
              สินค้า (Product)
            </router-link>
          </li>
        </ul>
      </div>

    </div>
  </nav>

  <main class="container py-5">
    <router-view v-slot="{ Component }">
      <transition name="fade" mode="out-in">
        <component :is="Component" />
      </transition>
    </router-view>
  </main>
</template>

<style>
/* ปรับแต่งพื้นฐานเล็กน้อย นอกเหนือจากนั้นปล่อยให้ Bootstrap จัดการ 
*/
body {
  background-color: #f8f9fa; /* สีพื้นหลังเทาอ่อนๆ ให้ดูสบายตา */
  font-family: 'Sarabun', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* เอฟเฟกต์ Hover ของเมนู */
.nav-link {
  transition: all 0.2s ease-in-out;
}
.nav-link:hover {
  background-color: #f1f3f5;
  color: #0d6efd;
}

/* แอนิเมชันตอนเปลี่ยนหน้า (Router Transition) */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(10px);
}
</style>