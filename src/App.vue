<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import { Modal } from "bootstrap";
const timKiem=ref('');
const products=ref([])
const modalDetailEl = ref(null);
let modelDetailInstance = null;
const modalCreateEl=ref(null);
let modelCreateInstance=null;
const chucNang=ref('sua')

const them =()=>{
  chucNang.value='them'
}
const suasp =()=>{
  chucNang.value='sua'
}
const detail = ref({
  id: "",
  name: "",
  description: "",
  price: 0,
  category: "",
  stock: 0,
  imageUrl: "",
});
const newProduct = ref({
  id: "",
  name: "",
  description: "",
  price: 0,
  category: "",
  stock: 0,
  imageUrl: "",
});
const error=ref({
  id:'',
  name:'',
  price:'',
  stock:'',
  imageUrl:''
})
const loadData=async()=>{
  try{
    const response=await axios.get("http://localhost:3000/products");
    products.value=response.data;
  }
  catch(error)
  {
    console.log("Lỗi: ", error)
  }
}
const validation = (product, errorObj) => {
  let check = true;
  errorObj.value = {id:'', name:'', price:'', stock:'', imageUrl:'' };
  const oldId=product.value;
  const isDuplicate = products.value.some(item=>{
    if(chucNang.value=='sua'){
      return item.id==product.value.id && item.id!=oldId;
    }
    else{
      return item.id==product.value.id;
    }
  })

  if (!product.value.id) {
    errorObj.value.id = "ID không được để trống";
    check = false;
  }
  if (isDuplicate) {
    errorObj.value.id = "ID đã tồn tại";
    check = false;
  }

  if(!product.value.name){
    errorObj.value.name = "Tên sản phẩm không được để trống";
    check = false;
  } else if(product.value.name.length < 3){
    errorObj.value.name = "Tên sản phẩm ít nhất 3 ký tự";
    check = false;
  }

  if(!product.value.price){
    errorObj.value.price = "Giá không được để trống";
    check = false;
  } else if(isNaN(product.value.price) || product.value.price <= 0){
    errorObj.value.price = "Giá phải là số và lớn hơn 0";
    check = false;
  }

  if(!product.value.stock){
    errorObj.value.stock = "Stock không được để trống";
    check = false;
  } else if(isNaN(product.value.stock) || product.value.stock < 0){
    errorObj.value.stock = "Stock phải là số >= 0";
    check = false;
  }

  if(!product.value.imageUrl){
    errorObj.value.imageUrl = "Link ảnh không được để trống";
    check = false;
  }
  return check;
}
const handleOpen=()=>{
  modelCreateInstance?.show();
}
const themSP=async()=>{
  if(!validation(newProduct, error)) return;
  const response=await axios.post("http://localhost:3000/products", newProduct.value);
  if(response){
    alert("Thêm sản phẩm thành công!");
    newProduct.value={
      id:'',
      name:'',
      description:'',
      price:'',
      category:'',
      stock:'',
      imageUrl:''
    }
  }
  loadData()
}
const xoaSP=async(id)=>{
  const xacNhan=confirm('Bạn có chắc muốn xóa sản phẩm có id là: ' +id+ ' này không');
  if(xacNhan){
    const response=await axios.delete(`http://localhost:3000/products/${id}`);
    alert("Xóa sản phẩm thành công")
    await loadData();
  }
}
const layDuLieu=(id)=>{
  modelDetailInstance?.show();
  const sp = products.value.find((x) => x.id == id);
  detail.value={
    id: sp.id,
    name: sp.name,
    description: sp.description,
    category: sp.category,
    price: sp.price,
    stock: sp.stock,
    imageUrl: sp.imageUrl
  }
}
const suaSP=async()=>{
  if(!validation(detail, error)) return;
  const xacNhan=confirm("Bạn có thực sự muốn sửa sản phẩm?");
  if(xacNhan){
    try{
      await axios.put(`http://localhost:3000/products/${detail.value.id}`, detail.value);
      alert("Cập nhật thành công!");
      await loadData();
    }
    catch(error){
      console.log("Lỗi cập nhật:", error);
    }
  }
}
const timKiemSP = async () => {
  try {
    const res = await axios.get("http://localhost:3000/products");
    const allProducts = res.data;
    if (!timKiem.value) {
      products.value = allProducts;
      return;
    }
    products.value = allProducts.filter(p =>
      p.name.toLowerCase().includes(timKiem.value.toLowerCase())
    );
  } catch (err) {
    console.log(err);
  }
};
const minPrice = ref(null);
const maxPrice = ref(null);

const locTheoGia = async () => {
  try {
    const res = await axios.get("http://localhost:3000/products");
    const allProducts = res.data;

    products.value = allProducts.filter(p => {
      let matchName = true;
      let matchPrice = true;

      if (timKiem.value) {
        matchName = p.name.toLowerCase().includes(timKiem.value.toLowerCase());
      }

      if (minPrice.value != null) {
        matchPrice = p.price >= minPrice.value;
      }
      if (maxPrice.value != null) {
        matchPrice = matchPrice && p.price <= maxPrice.value;
      }

      return matchName && matchPrice;
    });
  } catch (err) {
    console.log(err);
  }
};

onMounted(() => {
  if (modalDetailEl.value) {
    modelDetailInstance = new Modal(modalDetailEl.value);
  }
  if (modalCreateEl.value) {
    modelCreateInstance = new Modal(modalCreateEl.value);
  }
  loadData();
})
</script>

<template>
  <h1 class="text-center mt-3">Danh sách sản phẩm</h1>
  <input v-model="timKiem" placeholder="Tìm kiếm theo tên" class="form-control mb-3" />
  <button @click="timKiemSP">Tìm kiếm</button><br></br>
  <input v-model.number="minPrice" type="number" placeholder="Giá min" />
  <input v-model.number="maxPrice" type="number" placeholder="Giá max" />
  <button @click="locTheoGia">Lọc</button><br></br>
  <button class="btn btn-primary mb-2" @click="() => { handleOpen(); them(); }">+Add</button>
  <div class="row mt-4 g-4">
    <div v-for="item in products" :key="item.id" class="col-md-3">
      <div class="card h-100">
        <img :src="item.imageUrl" :alt="item.name" class="card-img-top" />
        <div class="card-body d-flex flex-column">
          <h5 class="card-title">{{ item.name }}</h5>
          <p class="card-text">{{ item.description }}</p>
          <p><strong>Category:</strong> {{ item.category }}</p>
          <p><strong>Price:</strong> ${{ item.price.toFixed(2) }}</p>
          <p><strong>Stock:</strong> {{ item.stock }}</p>
          <div class="mt-auto d-flex justify-content-between">
            <button @click="() => { layDuLieu(item.id); sua(); }" class="btn btn-primary btn-sm">Detail</button>
            <button @click="xoaSP(item.id)" class="btn btn-danger btn-sm">Remove</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- them -->
   <div class="modal" ref="modalCreateEl" tabindex="-1" role="dialog">
    <div class="modal-dialog" role="document">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">Chi tiết sản phẩm</h5>
          <button type="button" class="close" data-dismiss="modal"aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>
        <div class="modal-body">
          <div>
            <div class="mb-2">
              <label>id</label>
              <input v-model="newProduct.id" type="text" placeholder="ID" class="form-control"/>
              <small v-if="error.id" class="text-danger">{{ error.id }}</small>
            </div>
            <div class="mb-2">
              <label>name</label>
              <input v-model="newProduct.name" type="text" placeholder="name" class="form-control"/>
              <small v-if="error.name" class="text-danger">{{ error.name }}</small>
            </div>
            <div class="mb-2">
              <label>description</label>
              <textarea v-model="newProduct.description" type="text" placeholder="description" class="form-control"></textarea>
            </div>
            <div class="mb-2">
              <lable>category</lable>
              <textarea v-model="newProduct.category" type="text" placeholder="description" class="form-control"></textarea>
            </div>
            <div class="mb-2">
              <label>price</label>
              <input v-model="newProduct.price" type="number" placeholder="price" class="form-control"/>
              <small v-if="error.price" class="text-danger">{{ error.price }}</small>
            </div>
            <div class="mb-2">
              <label>stock</label>
              <input v-model="newProduct.stock" type="number" placeholder="stock" class="form-control"/>
              <small v-if="error.stock" class="text-danger">{{ error.stock }}</small>
            </div>
            <div class="mb-2">
              <label>Hình ảnh</label>
              <input v-model="newProduct.imageUrl" type="text" placeholder="img url" class="form-control"/>
              <small v-if="error.imageUrl" class="text-danger">{{ error.imageUrl }}</small>
            </div>
            <button @click="themSP" class="btn btn-success mt-2">
              Create
            </button>
          </div>
        </div>
        <div class="modal-footer">
          <button type="button" class="btn btn-primary">Save changes</button>
          <button type="button" class="btn btn-secondary" data-dismiss="modal">
            Close
          </button>
        </div>
      </div>
    </div>
  </div>
<!-- sua -->
  <div class="modal" ref="modalDetailEl" tabindex="-1" role="dialog">
    <div class="modal-dialog" role="document">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title">Chi tiết sản phẩm</h5>
          <button type="button" class="close" data-dismiss="modal"aria-label="Close">
            <span aria-hidden="true">&times;</span>
          </button>
        </div>
        <div class="modal-body">
          <div>
            <div class="mb-2">
              <label>id</label>
              <input v-model="detail.id" type="text" placeholder="ID" class="form-control"/>
              <small v-if="error.name" class="text-danger">{{ error.name }}</small>
            </div>
            <div class="mb-2">
              <label>name</label>
              <input v-model="detail.name" type="text" placeholder="name" class="form-control"/>
              <small v-if="error.name" class="text-danger">{{ error.name }}</small>
            </div>
            <div class="mb-2">
              <label>description</label>
              <textarea v-model="detail.description" type="text" placeholder="description" class="form-control"></textarea>
            </div>
            <div class="mb-2">
              <lable>category</lable>
              <textarea v-model="detail.category" type="text" placeholder="description" class="form-control"></textarea>
            </div>
            <div class="mb-2">
              <label>price</label>
              <input v-model="detail.price" type="number" placeholder="price" class="form-control"/>
              <small v-if="error.price" class="text-danger">{{ error.price }}</small>
            </div>
            <div class="mb-2">
              <label>stock</label>
              <input v-model="detail.stock" type="number" placeholder="stock" class="form-control"/>
              <small v-if="error.stock" class="text-danger">{{ error.stock }}</small>
            </div>
            <div class="mb-2">
              <label>Hình ảnh</label>
              <input v-model="detail.imageUrl" type="text" placeholder="img url" class="form-control"/>
              <small v-if="error.imageUrl" class="text-danger">{{ error.imageUrl }}</small>
            </div>
            <button @click="suaSP" class="btn btn-success mt-2">
              Edit
            </button>
          </div>
        </div>
        <div class="modal-footer">
          <button type="button" class="btn btn-primary">Save changes</button>
          <button type="button" class="btn btn-secondary" data-dismiss="modal">
            Close
          </button>
        </div>
      </div>
    </div>
  </div>
  
</template>

<style scoped>
.cards {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.card {
  width: 250px;
  padding: 15px;
  border: 1px solid #ccc;
  border-radius: 10px;
  text-align: center;
}

.card img {
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 5px;
  margin-bottom: 10px;
}
</style>
