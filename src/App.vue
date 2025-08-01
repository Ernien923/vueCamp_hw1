<script setup>
import { ref } from 'vue'
const productAry = ref([
  {
    id: 1,
    name: '珍珠奶茶',
    description: '香濃奶茶搭配QQ珍珠',
    price: 50,
    qty: 20,
    isClick: false,
  },
  {
    id: 2,
    name: '冬瓜檸檬',
    description: '清新冬瓜配上新鮮檸檬',
    price: 45,
    qty: 18,
    isClick: false,
  },
  {
    id: 3,
    name: '翡翠檸檬',
    description: '綠茶與檸檬的完美結合',
    price: 55,
    qty: 34,
    isClick: false,
  },
  {
    id: 4,
    name: '四季春茶',
    description: '香醇四季春茶，回甘無比',
    price: 45,
    qty: 10,
    isClick: false,
  },
  {
    id: 5,
    name: '阿薩姆奶茶',
    description: '阿薩姆紅茶搭配香醇鮮奶',
    price: 50,
    qty: 25,
    isClick: false,
  },
  {
    id: 6,
    name: '檸檬冰茶',
    description: '檸檬與冰茶的清新組合',
    price: 45,
    qty: 20,
    isClick: false,
  },
  {
    id: 7,
    name: '芒果綠茶',
    description: '芒果與綠茶的獨特風味',
    price: 55,
    qty: 18,
    isClick: false,
  },
  { id: 8, name: '抹茶拿鐵', description: '抹茶與鮮奶的絕配', price: 60, qty: 20, isClick: false },
])

const id = productAry.value.length
const name = ref('')
let nameSave = ''
const desc = ref('')
let descSave = ''
const price = ref(0)
let priceSave = 0
const qty = ref(1)
let qtySave = 0

const editProduct = (item) => {
  //判斷是否已經按編輯按鈕
  item.isClick = !item.isClick
}

const addProduct = () => {
  nameSave = name.value
  descSave = desc.value
  priceSave = price.value
  qtySave = qty.value
  productAry.value.push({
    id: id,
    name: nameSave,
    description: descSave,
    price: priceSave,
    qty: qtySave,
    isClick: false,
  })
  name.value = ''
  nameSave = ''
  desc.value = ''
  descSave = ''
  price.value = 0
  priceSave = 0
  qty.value = 0
  qtySave = 0
}

const plus = (item) => {
  //產品數量+1
  item.qty++
}

const minus = (item) => {
  //產品數量-1
  item.qty--
}
</script>

<template>
  <div>
    <table>
      <thead>
        <tr>
          <th scope="col" class="fw-bold">品項</th>
          <th scope="col" class="fw-bold">描述</th>
          <th scope="col" class="fw-bold">價格</th>
          <th scope="col" class="fw-bold">庫存</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in productAry" :key="item.id">
          <td>
            <input :style="item.isClick ? 'display:block' : 'display:none'" v-model="item.name" />
            <p class="fs-5 px-3" :style="item.isClick ? 'display:none' : 'display:block'">
              {{ item.name }}
            </p>
          </td>
          <td class="fs-4">{{ item.description }}</td>
          <td class="px-3 fs-5">{{ item.price }}</td>
          <td>
            <button type="button" @click="minus(item)" class="ms-3 me-3">-</button>{{ item.qty
            }}<button type="button" @click="plus(item)" class="ms-3 me-3">+</button>
          </td>
          <td>
            <button type="button" @click="editProduct(item)" class="ms-3">
              {{ item.isClick ? '完成' : '編輯' }}
            </button>
          </td>
        </tr>
      </tbody>
    </table>
    <hr />
    <div class="mt-3">
      <label for="name" class="me-3">請輸入產品</label>
      <input type="text" id="name" v-model="name" />
      <br />
      <label for="desc" class="me-3">請輸入描述</label>
      <input type="text" id="desc" v-model="desc" />
      <br />
      <label for="desc" class="me-3">請輸入價格</label>
      <input type="text" id="price" v-model="price" />
      <br />
      <label for="qty" class="me-3">請輸入庫存</label>
      <input type="number" id="qty" v-model="qty" />
      <br />
      <button type="button" @click="addProduct">新增產品</button>
    </div>
  </div>
</template>

<style scoped>
.mt-3 {
  margin-top: 12px;
}
.mb-3 {
  margin-bottom: 12px;
}
.ms-3 {
  margin-left: 12px;
}
.me-3 {
  margin-right: 12px;
}
.px-3 {
  padding-left: 12px;
  padding-right: 12px;
}
.fs-4 {
  font-size: 16px;
}
.fs-5 {
  font-size: 20px;
}
.fw-bold {
  font-weight: bold;
}
</style>
