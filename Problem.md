## Project: **CampusKart — Student Buy/Sell Marketplace**

Build a React app where college students can browse, list, search, filter, and manage second-hand items inside campus.

This should feel like a mini **OLX for college students**.

---

## Detailed Problem Statement

In a college campus, students often want to sell or buy used items like books, headphones, calculators, keyboards, lab coats, bicycles, room decor, and hostel essentials.

Your task is to build **CampusKart**, a React-based marketplace where students can:

* View available second-hand products
* Search products by name, seller, or location
* Filter products by category
* Sort products by price
* Add a new product listing
* Mark products as sold
* See marketplace statistics

The app should be clean, responsive, and product-like.

---

## APIs You Can Use

Use **DummyJSON Products API** for initial product data.

DummyJSON provides free fake product data for frontend development and prototyping. Its products API supports product listing, categories, search, pagination, and more. ([DummyJSON][1])

### Main API

```txt
GET https://dummyjson.com/products
```

### Search Products

```txt
GET https://dummyjson.com/products/search?q=phone
```

### Get Categories

```txt
GET https://dummyjson.com/products/categories
```

### Limit Products

```txt
GET https://dummyjson.com/products?limit=12
```

Alternative APIs:

* **Fake Store API** — useful for basic e-commerce product data. ([PublicAPI][2])
* **Platzi Fake Store API** — supports products, users, categories, auth, and pagination. ([Platzi Fake Store API][3])

---

# Core Features

## 1. Product Listing

Fetch products from the API and display them as marketplace cards.

Each card should show:

* Product image
* Product title
* Category
* Price
* Rating
* Availability status
* Seller name
* Campus location
* Mark as Sold button

Since the API does not provide seller and campus location, you can add those manually while transforming the API data.

Example transformed data:

```js
{
  id: 1,
  title: "Wireless Headphones",
  category: "electronics",
  price: 1200,
  rating: 4.5,
  image: "image-url",
  seller: "Ananya Sharma",
  location: "Tower 3 Hostel",
  isSold: false
}
```

---

## 2. Add New Product

Create a form where users can add a new item.

Fields:

* Product title
* Category
* Price
* Condition: New / Good / Used
* Seller name
* Campus location
* Image URL

After submitting, the new product should appear at the top of the list.

---

## 3. Search

Users should be able to search by:

* Product title
* Seller name
* Campus location
* Category

Example:

Searching `"hostel"` should show items listed from hostel locations.

---

## 4. Category Filter

Add category buttons or dropdown:

```txt
All
Electronics
Books
Fashion
Hostel Essentials
Sports
Stationery
```

Only matching products should be visible.

---

## 5. Sort Products

Add sorting options:

```txt
Default
Price: Low to High
Price: High to Low
Rating: High to Low
```

---

## 6. Mark as Sold

Every product should have a **Mark as Sold** button.

When clicked:

* `isSold` becomes `true`
* Button becomes disabled
* Card should visually look different
* Badge changes from `Available` to `Sold`

---

## 7. Marketplace Stats

Show a dashboard section with:

* Total listed items
* Available items
* Sold items
* Total marketplace value

---

# Suggested Component Structure

```txt
src/
 ├── App.jsx
 ├── components/
 │    ├── Header.jsx
 │    ├── ProductForm.jsx
 │    ├── ProductStats.jsx
 │    ├── SearchBar.jsx
 │    ├── CategoryFilter.jsx
 │    ├── SortDropdown.jsx
 │    ├── ProductList.jsx
 │    └── ProductCard.jsx
 └── data/
      └── campusData.js
```

---

# Solution Approach

## Step 1: Create the React App

```bash
npm create vite@latest campuskart
cd campuskart
npm install
npm run dev
```

---

## Step 2: Fetch Products

In `App.jsx`, fetch products when the app loads.

```js
useEffect(() => {
  async function fetchProducts() {
    const res = await fetch("https://dummyjson.com/products?limit=12");
    const data = await res.json();

    const updatedProducts = data.products.map((product, index) => ({
      id: product.id,
      title: product.title,
      category: product.category,
      price: product.price,
      rating: product.rating,
      image: product.thumbnail,
      seller: sellers[index % sellers.length],
      location: locations[index % locations.length],
      condition: "Good",
      isSold: false,
    }));

    setProducts(updatedProducts);
  }

  fetchProducts();
}, []);
```

---

## Step 3: Maintain State

You will need these states:

```js
const [products, setProducts] = useState([]);
const [searchText, setSearchText] = useState("");
const [selectedCategory, setSelectedCategory] = useState("All");
const [sortBy, setSortBy] = useState("default");
```

---

## Step 4: Add Product

Create a form and update the product list.

```js
function addProduct(newProduct) {
  setProducts([
    {
      id: Date.now(),
      ...newProduct,
      price: Number(newProduct.price),
      rating: 0,
      isSold: false,
    },
    ...products,
  ]);
}
```

---

## Step 5: Mark Product as Sold

```js
function markAsSold(id) {
  setProducts(
    products.map((product) =>
      product.id === id ? { ...product, isSold: true } : product
    )
  );
}
```

---

## Step 6: Filter, Search, and Sort

```js
let filteredProducts = products.filter((product) => {
  const matchesSearch =
    product.title.toLowerCase().includes(searchText.toLowerCase()) ||
    product.seller.toLowerCase().includes(searchText.toLowerCase()) ||
    product.location.toLowerCase().includes(searchText.toLowerCase());

  const matchesCategory =
    selectedCategory === "All" || product.category === selectedCategory;

  return matchesSearch && matchesCategory;
});

if (sortBy === "low-to-high") {
  filteredProducts.sort((a, b) => a.price - b.price);
}

if (sortBy === "high-to-low") {
  filteredProducts.sort((a, b) => b.price - a.price);
}

if (sortBy === "rating") {
  filteredProducts.sort((a, b) => b.rating - a.rating);
}
```

---

## Step 7: Calculate Stats

```js
const totalItems = products.length;
const soldItems = products.filter((item) => item.isSold).length;
const availableItems = totalItems - soldItems;
const totalValue = products.reduce((sum, item) => sum + item.price, 0);
```

---

# Stretch Features

* Save products in `localStorage`
* Add edit product feature
* Add delete product feature
* Add “Only Available” toggle
* Add product detail modal
* Add pagination
* Add cart or wishlist
* Add contact seller button

---

## Evaluation Criteria

| Criteria                 | Marks |
| ------------------------ | ----: |
| Product listing from API |    20 |
| Add product form         |    20 |
| Search and filter        |    20 |
| Sort functionality       |    10 |
| Mark as sold             |    10 |
| Stats dashboard          |    10 |
| UI and code structure    |    10 |

**Total: 100 marks**

