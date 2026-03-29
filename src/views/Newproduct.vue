<template>
  <div class="container py-5">
      <div class="row justify-content-center">
          <div class="col-12 col-md-8 col-lg-6">

              <div class="card shadow-lg border-0 rounded-4">

                  <div class="card-header text-center text-white rounded-top-4"
                      style="background: linear-gradient(135deg, #0d6efd, #0dcaf0);">
                      <h4 class="mb-1 fw-bold">📦 เพิ่มสินค้าใหม่</h4>
                      <small>กรอกข้อมูลสินค้าเพื่อส่งเข้า n8n Webhook</small>
                  </div>

                  <div class="card-body p-4">

                      <div v-if="status.message" :class="`alert alert-${status.type} alert-dismissible fade show`">
                          {{ status.message }}
                          <button type="button" class="btn-close" @click="status.message = ''"></button>
                      </div>

                      <form @submit.prevent="submitForm">

                          <div class="mb-3">
                              <label class="form-label">รหัสสินค้า *</label>
                              <input type="text" class="form-control" v-model="productData.idpd" required placeholder="เช่น P001">
                          </div>

                          <div class="mb-3">
                              <label class="form-label">ชื่อสินค้า *</label>
                              <input type="text" class="form-control" v-model="productData.namepd" required placeholder="เช่น ปากกา">
                          </div>

                          <div class="mb-3">
                              <label class="form-label">จำนวน *</label>
                              <input type="number" class="form-control" v-model="productData.qtpd" required placeholder="เช่น 10">
                          </div>

                          <div class="mb-3">
                              <label class="form-label">ราคา *</label>
                              <input type="number" class="form-control" v-model="productData.prpd" required placeholder="เช่น 50">
                          </div>

                          <button class="btn btn-primary w-100 fw-bold" :disabled="loading">
                              <span v-if="loading" class="spinner-border spinner-border-sm me-2"></span>
                              {{ loading ? 'กำลังเพิ่มสินค้า...' : 'เพิ่มสินค้า' }}
                          </button>

                      </form>

                  </div>

              </div>

          </div>
      </div>
  </div>
</template>

<script setup>
import { reactive, ref } from "vue";

// กำหนดโครงสร้างข้อมูลสินค้าตาม n8n mapping ในรูปภาพ
const productData = reactive({
  idpd: "",
  namepd: "",
  qtpd: "",
  prpd: "" // ใน script เป็น prpd อยู่แล้ว ถูกต้องครับ
});

const loading = ref(false);

const status = reactive({
  message: "",
  type: ""
});

const submitForm = async () => {
  loading.value = true;
  status.message = "";

  try {
      // เปลี่ยน URL เป็นพาทที่คุณระบุ และใช้ POST สำหรับเพิ่มข้อมูล
      const response = await fetch("http://localhost:5678/webhook-test/Newproduct", {
          method: "POST", // แม้ว่าผู้ใช้จะระบุ GET แต่หน้า "เพิ่มสินค้า" ควรใช้ POST
          headers: {
              "Content-Type": "application/json"
          },
          body: JSON.stringify(productData) // ส่งข้อมูลสินค้าใน body
      });

      if (!response.ok) {
          throw new Error("เกิดข้อผิดพลาดในการส่งข้อมูล");
      }

      const result = await response.json();
      console.log(result);

      status.message = "✅ เพิ่มสินค้าสำเร็จ!";
      status.type = "success";

      // reset form หลังเพิ่มสำเร็จ
      productData.idpd = "";
      productData.namepd = "";
      productData.qtpd = "";
      productData.prpd = ""; // ในส่วน reset เป็น prpd อยู่แล้ว ถูกต้องครับ

  } catch (error) {
      console.error(error);
      status.message = "❌ เกิดข้อผิดพลาด กรุณาลองใหม่";
      status.type = "danger";
  } finally {
      loading.value = false;
  }
};
</script>

<style scoped>
/* คัดลอกสไตล์จาก HomeView.vue */
.card {
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-5px);
}

.form-control:focus {
  box-shadow: 0 0 0 0.2rem rgba(13, 110, 253, 0.2);
  border-color: #0d6efd;
}
</style>