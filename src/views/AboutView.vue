<template>
  <div class="container py-5">

    <div class="text-center mb-5">
      <div class="display-4 mb-2">📋</div>
      <h2 class="fw-bolder text-dark">ระบบแสดงรายชื่อผู้ลงทะเบียน</h2>
      <span class="badge rounded-pill border border-secondary text-secondary bg-white px-3 py-2 fw-normal shadow-sm">
        🟢 ซิงค์ข้อมูลจาก n8n Webhook API
      </span>
    </div>

    <div class="card shadow-sm border-0 rounded-4 overflow-hidden">
      <div class="card-body p-4 p-md-5">

        <div class="row g-3 align-items-center mb-4">
          <div class="col-md-5">
            <h5 class="mb-0 fw-bold text-secondary d-flex align-items-center">
              <span class="fs-4 me-2">📊</span> รายการข้อมูลทั้งหมด
              <span class="badge bg-primary rounded-pill ms-3" v-if="!loading">{{ filteredUsers.length }}</span>
            </h5>
          </div>

          <div class="col-md-4">
            <div class="input-group shadow-sm rounded-3">
              <span class="input-group-text bg-white border-end-0 text-muted">🔍</span>
              <input
                v-model="search"
                type="text"
                class="form-control border-start-0 border-end-0 ps-0"
                placeholder="ค้นหาชื่อ-นามสกุล..."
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
              class="btn btn-primary w-100 fw-bold shadow-sm rounded-3 py-2 d-flex justify-content-center align-items-center" 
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
          <div class="spinner-grow text-primary" style="width: 3rem; height: 3rem;" role="status"></div>
          <p class="mt-3 text-muted fw-semibold">กำลังดึงข้อมูลล่าสุด...</p>
        </div>

        <div v-if="filteredUsers.length && !loading" class="table-responsive">
          <table class="table table-hover table-borderless align-middle mb-0">
            <thead class="border-bottom">
              <tr class="text-muted small text-uppercase">
                <th class="py-3 ps-3">#</th>
                <th class="py-3">รหัสนักศึกษา</th>
                <th class="py-3">ชื่อ-นามสกุล</th>
                <th class="py-3 text-center">แผนก</th>
                <th class="py-3 text-center">ประทับเวลา</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(item, index) in filteredUsers" :key="index" class="border-bottom">
                <td class="ps-3 text-muted fw-bold">
                  {{ index + 1 }}
                </td>
                <td>
                  <span class="fw-bold text-dark">{{ item.id }}</span>
                </td>
                <td>
                  <div class="d-flex align-items-center">
                    <div class="bg-primary text-white rounded-circle d-flex justify-content-center align-items-center me-3 shadow-sm" style="width: 40px; height: 40px; font-weight: bold;">
                      {{ item.fullname.charAt(0) }}
                    </div>
                    <span class="fw-semibold text-dark">{{ item.fullname }}</span>
                  </div>
                </td>
                <td class="text-center">
                  <span class="badge bg-light text-primary border border-primary-subtle px-3 py-2 rounded-pill">
                    {{ item.department }}
                  </span>
                </td>
                <td class="text-end pe-3">
                  <small class="text-secondary fw-semibold">
                    🕒 {{ item.t_date }}
                  </small>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-if="!filteredUsers.length && !loading" class="text-center py-5 my-4 bg-light rounded-4">
          <div class="display-1 text-muted opacity-50 mb-3">📭</div>
          <h5 class="fw-bold text-dark">ไม่พบข้อมูลผู้ลงทะเบียน</h5>
          <p class="text-muted mb-4">ลองเปลี่ยนคำค้นหา หรือกดปุ่มโหลดข้อมูลอีกครั้ง</p>
          <button v-if="search" class="btn btn-outline-primary" @click="search = ''">
            ล้างการค้นหา
          </button>
        </div>

      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const users = ref([])
const loading = ref(false)
const search = ref('')

const fetchData = async () => {
  loading.value = true
  try {
    const response = await fetch('http://localhost:5678/webhook-test/data')
    const data = await response.json()
    users.value = data
  } catch (error) {
    console.error('Error:', error)
  }
  loading.value = false
}

// 🔍 filter
const filteredUsers = computed(() => {
  if (!search.value) return users.value
  return users.value.filter(u =>
    u.fullname.toLowerCase().includes(search.value.toLowerCase()) || 
    u.id.toString().includes(search.value) // เพิ่มให้ค้นหาจากรหัสนักศึกษาได้ด้วย
  )
})

onMounted(() => {
  fetchData()
})
</script>

<style>
/* พื้นหลังแบบ Modern Gradient */
body {
  background: linear-gradient(120deg, #fdfbfb 0%, #ebedee 100%);
  min-height: 100vh;
}

/* เพิ่มความนุ่มนวลให้ตอน Hover ที่ Table */
.table-hover tbody tr {
  transition: background-color 0.2s ease;
}
.table-hover tbody tr:hover {
  background-color: #f8f9fc !important;
}

/* เอาเส้นขอบ Focus สีน้ำเงินจ้าๆ ของ Bootstrap ออก แล้วแทนด้วยสีที่นุ่มขึ้น */
.form-control:focus, .btn:focus {
  box-shadow: 0 0 0 0.25rem rgba(13, 110, 253, 0.15);
  border-color: #86b7fe;
}
</style>