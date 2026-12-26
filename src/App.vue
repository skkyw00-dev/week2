<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";

//設定API網址
const API_BASE = import.meta.env.VITE_API_BASE;
const API_PATH = import.meta.env.VITE_API_PATH;

//使用者輸入帳號密碼
const formData = ref({
  username: "",
  password: "",
});
//是否已登入
const isAuth = ref(false);
//產品列表
const products = ref([]);
//已選取產品
const selectedProduct = ref(null);

//登入功能
const handleSubmit = async () => {
  try {
    const response = await axios.post(
      `${API_BASE}/admin/signin`,
      formData.value,
    );

    //取得token
    const { token, expired } = response.data;
    //儲存token
    document.cookie = `hexToken=${token}; path=/; expires=${new Date(expired).toUTCString()};`;
    //設定預設token
    axios.defaults.headers.common.Authorization = token;

    //取得商品
    await getProducts();
    //修改登入狀態
    isAuth.value = true;
  } catch (err) {
    alert(`登入失敗${err.response?.data?.message}`);
  }
};

//取得產品資料
const getProducts = async () => {
  try {
    //發送取得產品請求
    const response = await axios.get(
      `${API_BASE}/api/${API_PATH}/admin/products`,
    );
    //接收產品資料並渲染
    products.value = response.data.products;
  } catch (err) {
    alert(`取得產品資料失敗${err.response?.data?.message}`);
  }
};

//已選中產品
const getProduct = (product)=>{
  //接收點選的商品並渲染
  selectedProduct.value = product;
}


// 保持登入檢查token
const checkLogin = async () => {
  //從cookie取得token
  const token = document.cookie
    .split("; ")
    .find((row) => row.startsWith("hexToken="))
    ?.split("=")[1];
  
    //檢查token
  if(!token) return;

  //設定token
  axios.defaults.headers.common.Authorization = token;

  try{
    //向api驗證token
    await axios.post(`${API_BASE}/api/user/check`);
    //重新取得商品
    await getProducts();
    //修改登入狀態
    isAuth.value = true;
  }catch (err) {
    alert(err.response?.data?.message);
  }
};


//當vue元件掛載完成檢查登入狀態
onMounted(() => {
  checkLogin();
});
</script>

<!-- 登入頁 -->
<template>
  <div v-if="!isAuth" class="container login">
    <div class="row justify-content-center">
      <h1 class="h3 mb-3 font-weight-normal">請先登入</h1>
      <div class="col-8">
        <form id="form" class="form-signin" @submit.prevent="handleSubmit">
          <div class="form-floating mb-3">
            <input
              type="email"
              class="form-control"
              id="username"
              placeholder="name@example.com"
              v-model="formData.username"
              required
              autofocus
            />
            <label for="username">Email address</label>
          </div>
          <div class="form-floating">
            <input
              type="password"
              class="form-control"
              id="password"
              placeholder="Password"
              v-model="formData.password"
              required
            />
            <label for="password">Password</label>
          </div>
          <button class="btn btn-lg btn-primary w-100 mt-3" type="submit">
            登入
          </button>
        </form>
      </div>
    </div>
    <p class="mt-5 mb-3 text-muted">&copy; 2026~∞ - 六角學院</p>
  </div>

  <!-- 產品頁 -->
  <template v-else>
    <div class="container">
      <div class="row py-3">
        <div class="col-md-6">
          <h2>產品列表</h2>
          <table class="table table-hover mt-4">
            <thead>
              <tr>
                <th width="150">產品名稱</th>
                <th width="120">原價</th>
                <th width="120">售價</th>
                <th width="150">是否啟用</th>
                <th width="120">查看細節</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="product in products" :key="product.id">
                <td width="150">{{ product.title}}</td>
                <td width="120">{{ product.origin_price}}</td>
                <td width="120">{{ product.price}}</td>
                <td width="150">
                  <span class="text-success" v-if="product.is_enabled">啟用</span>
                  <span v-else>未啟用</span>
                </td>
                <td width="120">
                  <button @click="getProduct(product)" type="button" class="btn btn-primary">
                    查看細節
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
          <p>目前有 <span>{{ products.length}}</span> 項產品</p>
        </div>
        <div class="col-md-6">
          <h2>單一產品細節</h2>
          <template v-if="selectedProduct">
            <div class="card mb-3">
              <img :src="selectedProduct.imageUrl" class="card-img-top primary-image" alt="主圖" />
              <div class="card-body">
                <h5 class="card-title">
                  {{ selectedProduct.title }}
                  <span class="badge bg-primary ms-2">{{ selectedProduct.category}}</span>
                </h5>
                <p class="card-text">商品描述：{{ selectedProduct.description }}</p>
                <p class="card-text">商品內容：{{ selectedProduct.content }}</p>
                <div class="d-flex">
                  <p class="card-text me-2">{{ selectedProduct.price }}</p>
                  <p class="card-text text-secondary">
                    <del>{{ selectedProduct.origin_price }}</del>
                  </p>
                  元 / {{selectedProduct.unit}}
                </div>
              </div>
            </div>
            <template v-for="url in selectedProduct.imagesUrl" :key="url">
              <img :src="url" alt="副圖" class="images m-2" />
            </template>
          </template>
          <p v-else class="text-secondary">請選擇一個商品查看</p>
        </div>
      </div>
    </div>
  </template>
</template>
