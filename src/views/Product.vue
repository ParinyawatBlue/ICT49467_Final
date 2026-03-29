<template>
  <div class="container py-5">

    <div class="text-center mb-5">
      <div class="display-4 mb-2">📦</div>
      <h2 class="fw-bolder text-dark">ระบบแสดงรายการสินค้า</h2>
      <span class="badge rounded-pill border border-secondary text-secondary bg-white px-3 py-2 fw-normal shadow-sm">
        🟢 ซิงค์ข้อมูลจาก n8n Webhook API
      </span>
    </div>

    <div class="card shadow-sm border-0 rounded-4 overflow-hidden">
      <div class="card-body p-4 p-md-5">

        <div class="row g-3 align-items-center mb-4">
          <div class="col-md-5">
            <h5 class="mb-0 fw-bold text-secondary d-flex align-items-center">
              <span class="fs-4 me-2">📊</span> รายการสินค้าทั้งหมด
              <span class="badge bg-success rounded-pill ms-3" v-if="!loading">{{ filteredProducts.length }}</span>
            </h5>
          </div>

          <div class="col-md-4">
            <div class="input-group shadow-sm rounded-3">
              <span class="input-group-text bg-white border-end-0 text-muted">🔍</span>
              <input
                v-model="search"
                type="text"
                class="form-control border-start-0 border-end-0 ps-0"
                placeholder="ค้นหาชื่อสินค้า หรือ รหัสสินค้า..."
              />
              <button 
                v-if="search" 
                @click="search = ''" 
                class="btn btn-outline-secondary border-start-0 bg-white border" 
                type="button"
              >
                ❌
              </button>
            </div>
          </div>

          <div class="col-md-3 text-md-end">
            <button 
              class="btn btn-success w-100 fw-bold shadow-sm rounded-3 py-2 d-flex justify-content-center align-items-center" 
              @click="fetchData"
              :disabled="loading"
            >
              <div v-if="loading" class="spinner-border spinner-border-sm me-2" role="status"></div>
              <span v-else class="me-2">🔄</span>
              {{ loading ? 'กำลังโหลด...' : 'โหลดข้อมูลใหม่' }}
            </button>
          </div>
        </div>

        <div v-if="loading" class="text-center py-5 my-5">
          <div class="spinner-grow text-success" style="width: 3rem; height: 3rem;" role="status"></div>
          <p class="mt-3 text-muted fw-semibold">กำลังดึงข้อมูลสินค้าล่าสุด...</p>
        </div>

        <div v-if="filteredProducts.length && !loading" class="table-responsive">
          <table class="table table-hover table-borderless align-middle mb-0">
            <thead class="border-bottom">
              <tr class="text-muted small text-uppercase">
                <th class="py-3 ps-3">#</th>
                <th class="py-3">รหัสสินค้า</th>
                <th class="py-3">ชื่อสินค้า</th>
                <th class="py-3 text-center">จำนวน</th>
                <th class="py-3 text-end pe-3">ราคา</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(item, index) in filteredProducts" :key="index" class="border-bottom">
                <td class="ps-3 text-muted fw-bold">
                  {{ index + 1 }}
                </td>
                <td>
                  <span class="fw-bold text-dark">{{ item.idpd }}</span>
                </td>
                <td>
  <span class="fw-semibold text-dark">{{ item.namepd }}</span>
</td>
                <td class="text-center">
                  <span class="badge bg-light text-success border border-success-subtle px-3 py-2 rounded-pill">
                    {{ item.qtpd }} ชิ้น
                  </span>
                </td>
                <td class="text-end pe-3">
                  <span class="text-dark fw-bold">
                    {{ item.prqd }} ฿
                  </span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-if="!filteredProducts.length && !loading" class="text-center py-5 my-4 bg-light rounded-4">
          <div class="display-1 text-muted opacity-50 mb-3">📭</div>
          <h5 class="fw-bold text-dark">ไม่พบข้อมูลสินค้า</h5>
          <p class="text-muted mb-4">ลองเปลี่ยนคำค้นหา หรือกดปุ่มโหลดข้อมูลอีกครั้ง</p>
          <button v-if="search" class="btn btn-outline-success" @click="search = ''">
            ล้างการค้นหา
          </button>
        </div>

      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const products = ref([])
const loading = ref(false)
const search = ref('')

const fetchData = async () => {
  loading.value = true
  try {
    // ปรับ URL ไปที่ webhook ของ product
    const response = await fetch('http://localhost:5678/webhook-test/product')
    const data = await response.json()
    products.value = data
  } catch (error) {
    console.error('เกิดข้อผิดพลาดในการดึงข้อมูล:', error)
  }
  loading.value = false
}

// 🔍 filter สำหรับค้นหาจากชื่อสินค้า หรือ รหัสสินค้า
const filteredProducts = computed(() => {
  if (!search.value) return products.value
  
  const searchLower = search.value.toLowerCase()
  
  return products.value.filter(p => {
    // ป้องกันกรณีค่า null หรือ undefined
    const nameStr = p.namepd ? p.namepd.toLowerCase() : ''
    const idStr = p.idpd ? p.idpd.toString().toLowerCase() : ''
    
    return nameStr.includes(searchLower) || idStr.includes(searchLower)
  })
})

onMounted(() => {
  fetchData()
})
</script>