# Complete MongoDB Course - From Basics to Advanced

## Table of Contents
1. [[Setup & Installation](https://claude.ai/chat/8f73a845-e707-4f6d-b7bb-14a312d4fddb#setup--installation)](#setup--installation)
2. [[MongoDB Basics](https://claude.ai/chat/8f73a845-e707-4f6d-b7bb-14a312d4fddb#mongodb-basics)](#mongodb-basics)
3. [[Sample Data Setup](https://claude.ai/chat/8f73a845-e707-4f6d-b7bb-14a312d4fddb#sample-data-setup)](#sample-data-setup)
4. [[CRUD Operations](https://claude.ai/chat/8f73a845-e707-4f6d-b7bb-14a312d4fddb#crud-operations)](#crud-operations)
5. [[Query Operators](https://claude.ai/chat/8f73a845-e707-4f6d-b7bb-14a312d4fddb#query-operators)](#query-operators)
6. [[Aggregation Framework](https://claude.ai/chat/8f73a845-e707-4f6d-b7bb-14a312d4fddb#aggregation-framework)](#aggregation-framework)
7. [[Advanced Aggregation](https://claude.ai/chat/8f73a845-e707-4f6d-b7bb-14a312d4fddb#advanced-aggregation)](#advanced-aggregation)
8. [[Indexing & Performance](https://claude.ai/chat/8f73a845-e707-4f6d-b7bb-14a312d4fddb#indexing--performance)](#indexing--performance)
9. [[Practice Problems](https://claude.ai/chat/8f73a845-e707-4f6d-b7bb-14a312d4fddb#practice-problems)](#practice-problems)

---

## Setup & Installation

### Installing MongoDB on Mac

```bash
# Install using Homebrew
brew tap mongodb/brew
brew install mongodb-community

# Start MongoDB
brew services start mongodb-community

# Stop MongoDB
brew services stop mongodb-community
```

### Installing MongoDB on Windows

1. Download MongoDB Community Server from [[mongodb.com](https://www.mongodb.com/try/download/community)](https://www.mongodb.com/try/download/community)
2. Run the installer (.msi file)
3. Choose "Complete" installation
4. Install MongoDB as a Service (recommended)
5. Install MongoDB Compass (GUI tool)

### What is mongod?

`mongod` is the MongoDB database server process. It handles data requests, manages data access, and performs background management operations.

```bash
# Start mongod manually
mongod --dbpath /path/to/data/directory
```

### What is mongosh?

`mongosh` is the MongoDB Shell - an interactive JavaScript interface to MongoDB. Use it to query, update data, and perform admin operations.

```bash
# Connect to MongoDB
mongosh

# Connect to specific database
mongosh "mongodb://localhost:27017/myDatabase"
```

### What is MongoDB Compass?

MongoDB Compass is the official GUI for MongoDB. It provides:
- Visual exploration of data
- Query building without writing code
- Performance monitoring
- Index management

---

## Sample Data Setup

Before starting with operations, let's insert sample data into 5 different collections. This will help us practice joins, aggregations, and complex queries.

### Basic Commands

```javascript
// Show all databases
show dbs

// Create/Switch to database
use ecommerce

// Show current database
db

// Show collections
show collections

// Drop database
db.dropDatabase()
```

### Sample Data - Insert Collections

#### Products Collection

```javascript
db.products.insertMany([
  {
    name: "Laptop",
    brand: "Dell",
    category: "Electronics",
    price: 45000,
    stock: 25,
    tags: ["computer", "business"],
    ratings: { average: 4.5, count: 120 },
    specifications: { ram: "16GB", storage: "512GB SSD", processor: "Intel i7" }
  },
  {
    name: "Wireless Mouse",
    brand: "Logitech",
    category: "Accessories",
    price: 1200,
    stock: 150,
    tags: ["wireless", "office"],
    ratings: { average: 4.3, count: 89 },
    specifications: { connectivity: "Bluetooth", battery: "AA" }
  },
  {
    name: "Gaming Keyboard",
    brand: "Razer",
    category: "Accessories",
    price: 5500,
    stock: 45,
    tags: ["gaming", "rgb", "mechanical"],
    ratings: { average: 4.7, count: 230 },
    specifications: { type: "Mechanical", backlight: "RGB" }
  },
  {
    name: "4K Monitor",
    brand: "Samsung",
    category: "Electronics",
    price: 28000,
    stock: 30,
    tags: ["display", "4k", "professional"],
    ratings: { average: 4.6, count: 156 },
    specifications: { size: "27 inch", resolution: "3840x2160", panelType: "IPS" }
  },
  {
    name: "USB-C Hub",
    brand: "Anker",
    category: "Accessories",
    price: 2500,
    stock: 200,
    tags: ["adapter", "usb-c", "multiport"],
    ratings: { average: 4.4, count: 312 },
    specifications: { ports: "7-in-1", hdmi: true, ethernet: true }
  },
  {
    name: "Smartphone",
    brand: "Samsung",
    category: "Electronics",
    price: 35000,
    stock: 60,
    tags: ["mobile", "5g", "android"],
    ratings: { average: 4.5, count: 450 },
    specifications: { ram: "8GB", storage: "128GB", camera: "48MP" }
  }
])
```

**Note:** After inserting data, you can get the actual `_id` values for customers and use them in orders collection by running:
```javascript
// Get customer IDs
db.customers.find({}, { _id: 1, name: 1 })

// Then update orders with actual customer ObjectIds
db.orders.updateOne(
  { orderId: "ORD001" },
  { $set: { customerId: ObjectId("actual_id_here") } }
)
```

---

## MongoDB Basics

#### Customers Collection

```javascript
db.customers.insertMany([
  {
    name: "Rahul Sharma",
    email: "rahul.sharma@email.com",
    phone: "9876543210",
    address: {
      street: "123 MG Road",
      city: "Mumbai",
      state: "Maharashtra",
      pincode: "400001"
    },
    registeredDate: new Date("2023-05-15"),
    orders: 5,
    totalSpent: 125000
  },
  {
    name: "Priya Patel",
    email: "priya.patel@email.com",
    phone: "9876543211",
    address: {
      street: "456 Park Street",
      city: "Pune",
      state: "Maharashtra",
      pincode: "411001"
    },
    registeredDate: new Date("2023-08-20"),
    orders: 3,
    totalSpent: 68000
  },
  {
    name: "Amit Kumar",
    email: "amit.kumar@email.com",
    phone: "9876543212",
    address: {
      street: "789 Ring Road",
      city: "Delhi",
      state: "Delhi",
      pincode: "110001"
    },
    registeredDate: new Date("2024-01-10"),
    orders: 8,
    totalSpent: 210000
  },
  {
    name: "Sneha Desai",
    email: "sneha.desai@email.com",
    phone: "9876543213",
    address: {
      street: "321 Lake View",
      city: "Bangalore",
      state: "Karnataka",
      pincode: "560001"
    },
    registeredDate: new Date("2023-11-05"),
    orders: 2,
    totalSpent: 52000
  },
  {
    name: "Vikram Singh",
    email: "vikram.singh@email.com",
    phone: "9876543214",
    address: {
      street: "654 Mall Road",
      city: "Jaipur",
      state: "Rajasthan",
      pincode: "302001"
    },
    registeredDate: new Date("2023-06-30"),
    orders: 12,
    totalSpent: 350000
  }
])
```

#### Orders Collection

```javascript
db.orders.insertMany([
  {
    orderId: "ORD001",
    customerId: ObjectId("..."), // Use actual customer _id
    orderDate: new Date("2024-01-15"),
    status: "delivered",
    items: [
      { productName: "Laptop", quantity: 1, price: 45000 },
      { productName: "Wireless Mouse", quantity: 2, price: 1200 }
    ],
    totalAmount: 47400,
    shippingAddress: {
      street: "123 MG Road",
      city: "Mumbai",
      state: "Maharashtra",
      pincode: "400001"
    },
    paymentMethod: "Credit Card"
  },
  {
    orderId: "ORD002",
    customerId: ObjectId("..."),
    orderDate: new Date("2024-01-18"),
    status: "shipped",
    items: [
      { productName: "4K Monitor", quantity: 1, price: 28000 },
      { productName: "USB-C Hub", quantity: 1, price: 2500 }
    ],
    totalAmount: 30500,
    shippingAddress: {
      street: "456 Park Street",
      city: "Pune",
      state: "Maharashtra",
      pincode: "411001"
    },
    paymentMethod: "UPI"
  },
  {
    orderId: "ORD003",
    customerId: ObjectId("..."),
    orderDate: new Date("2024-01-20"),
    status: "processing",
    items: [
      { productName: "Gaming Keyboard", quantity: 1, price: 5500 },
      { productName: "Wireless Mouse", quantity: 1, price: 1200 }
    ],
    totalAmount: 6700,
    shippingAddress: {
      street: "789 Ring Road",
      city: "Delhi",
      state: "Delhi",
      pincode: "110001"
    },
    paymentMethod: "Debit Card"
  },
  {
    orderId: "ORD004",
    customerId: ObjectId("..."),
    orderDate: new Date("2024-01-22"),
    status: "delivered",
    items: [
      { productName: "Smartphone", quantity: 1, price: 35000 }
    ],
    totalAmount: 35000,
    shippingAddress: {
      street: "321 Lake View",
      city: "Bangalore",
      state: "Karnataka",
      pincode: "560001"
    },
    paymentMethod: "Cash on Delivery"
  },
  {
    orderId: "ORD005",
    customerId: ObjectId("..."),
    orderDate: new Date("2024-01-25"),
    status: "cancelled",
    items: [
      { productName: "Laptop", quantity: 1, price: 45000 },
      { productName: "Gaming Keyboard", quantity: 1, price: 5500 }
    ],
    totalAmount: 50500,
    shippingAddress: {
      street: "654 Mall Road",
      city: "Jaipur",
      state: "Rajasthan",
      pincode: "302001"
    },
    paymentMethod: "Net Banking",
    cancellationReason: "Changed mind"
  },
  {
    orderId: "ORD006",
    customerId: ObjectId("..."),
    orderDate: new Date("2024-01-28"),
    status: "delivered",
    items: [
      { productName: "4K Monitor", quantity: 2, price: 28000 },
      { productName: "USB-C Hub", quantity: 2, price: 2500 }
    ],
    totalAmount: 61000,
    shippingAddress: {
      street: "789 Ring Road",
      city: "Delhi",
      state: "Delhi",
      pincode: "110001"
    },
    paymentMethod: "Credit Card"
  }
])
```

#### Reviews Collection

```javascript
db.reviews.insertMany([
  {
    productName: "Laptop",
    customerId: ObjectId("..."),
    customerName: "Rahul Sharma",
    rating: 5,
    comment: "Excellent laptop for work and gaming. Fast performance!",
    verified: true,
    helpful: 23,
    reviewDate: new Date("2024-01-20")
  },
  {
    productName: "Wireless Mouse",
    customerId: ObjectId("..."),
    customerName: "Priya Patel",
    rating: 4,
    comment: "Good mouse, comfortable grip. Battery life could be better.",
    verified: true,
    helpful: 12,
    reviewDate: new Date("2024-01-22")
  },
  {
    productName: "Gaming Keyboard",
    customerId: ObjectId("..."),
    customerName: "Amit Kumar",
    rating: 5,
    comment: "Best keyboard for gaming! RGB lighting is amazing.",
    verified: true,
    helpful: 45,
    reviewDate: new Date("2024-01-25")
  },
  {
    productName: "4K Monitor",
    customerId: ObjectId("..."),
    customerName: "Sneha Desai",
    rating: 5,
    comment: "Crystal clear display. Perfect for video editing work.",
    verified: true,
    helpful: 34,
    reviewDate: new Date("2024-01-26")
  },
  {
    productName: "Smartphone",
    customerId: ObjectId("..."),
    customerName: "Vikram Singh",
    rating: 4,
    comment: "Great phone with good camera quality. Value for money.",
    verified: true,
    helpful: 28,
    reviewDate: new Date("2024-01-27")
  },
  {
    productName: "Laptop",
    customerId: ObjectId("..."),
    customerName: "Amit Kumar",
    rating: 4,
    comment: "Solid performance but gets a bit hot during heavy tasks.",
    verified: true,
    helpful: 15,
    reviewDate: new Date("2024-01-29")
  }
])
```

#### Categories Collection

```javascript
db.categories.insertMany([
  {
    categoryName: "Electronics",
    description: "Electronic devices and gadgets",
    subcategories: ["Laptops", "Smartphones", "Monitors", "Tablets"],
    featured: true,
    productCount: 3,
    imageUrl: "/images/electronics.jpg"
  },
  {
    categoryName: "Accessories",
    description: "Computer and mobile accessories",
    subcategories: ["Mouse", "Keyboards", "Cables", "Hubs", "Cases"],
    featured: true,
    productCount: 3,
    imageUrl: "/images/accessories.jpg"
  },
  {
    categoryName: "Gaming",
    description: "Gaming hardware and peripherals",
    subcategories: ["Gaming Laptops", "Gaming Keyboards", "Gaming Mouse", "Headsets"],
    featured: true,
    productCount: 1,
    imageUrl: "/images/gaming.jpg"
  },
  {
    categoryName: "Audio",
    description: "Audio devices and sound systems",
    subcategories: ["Headphones", "Speakers", "Soundbars", "Microphones"],
    featured: false,
    productCount: 0,
    imageUrl: "/images/audio.jpg"
  },
  {
    categoryName: "Smart Home",
    description: "Smart home devices and automation",
    subcategories: ["Smart Lights", "Smart Speakers", "Security Cameras", "Thermostats"],
    featured: false,
    productCount: 0,
    imageUrl: "/images/smarthome.jpg"
  }
])
```

---

## CRUD Operations

### Create Operations

#### Insert One Document

```javascript
db.products.insertOne({
  name: "Wireless Mouse",
  brand: "Logitech",
  category: "Accessories",
  price: 1200,
  stock: 150,
  tags: ["wireless", "office"],
  ratings: {
    average: 4.3,
    count: 89
  }
})
```

#### Insert Multiple Documents

```javascript
db.products.insertMany([
  {
    name: "Gaming Keyboard",
    brand: "Razer",
    category: "Accessories",
    price: 5500,
    stock: 45,
    tags: ["gaming", "rgb"],
    ratings: { average: 4.7, count: 230 }
  },
  {
    name: "USB-C Cable",
    brand: "Anker",
    category: "Accessories",
    price: 350,
    stock: 500,
    tags: ["cable", "charging"],
    ratings: { average: 4.5, count: 1020 }
  }
])
```

### Read Operations

#### Find All Documents

```javascript
db.products.find()

// Pretty print
db.products.find().pretty()
```

#### Find with Filter

```javascript
// Find products by category
db.products.find({ category: "Electronics" })

// Find by price range
db.products.find({ price: { $gte: 1000, $lte: 5000 } })

// Find by brand
db.products.find({ brand: "Dell" })
```

#### Find One Document

```javascript
db.products.findOne({ name: "Laptop" })
```

#### Projection (Select Specific Fields)

```javascript
// Include only name and price
db.products.find(
  { category: "Electronics" },
  { name: 1, price: 1, _id: 0 }
)

// Exclude specific fields
db.products.find(
  {},
  { specifications: 0, tags: 0 }
)
```

#### Sorting and Limiting

```javascript
// Sort by price (ascending)
db.products.find().sort({ price: 1 })

// Sort by price (descending)
db.products.find().sort({ price: -1 })

// Limit results
db.products.find().limit(5)

// Skip and limit (pagination)
db.products.find().skip(10).limit(5)

// Combine sort and limit
db.products.find().sort({ price: -1 }).limit(3)
```

### Update Operations

#### Update One Document

```javascript
// Update single field
db.products.updateOne(
  { name: "Laptop" },
  { $set: { price: 42000 } }
)

// Update multiple fields
db.products.updateOne(
  { name: "Wireless Mouse" },
  { 
    $set: { 
      price: 1100,
      stock: 200
    }
  }
)
```

#### Update Multiple Documents

```javascript
// Update all products in category
db.products.updateMany(
  { category: "Accessories" },
  { $set: { discount: 10 } }
)

// Increase price by 10%
db.products.updateMany(
  { category: "Electronics" },
  { $mul: { price: 1.1 } }
)
```

#### Update Operators

```javascript
// Increment a value
db.products.updateOne(
  { name: "Laptop" },
  { $inc: { stock: 5 } }
)

// Add to array
db.products.updateOne(
  { name: "Laptop" },
  { $push: { tags: "bestseller" } }
)

// Add to array (no duplicates)
db.products.updateOne(
  { name: "Laptop" },
  { $addToSet: { tags: "featured" } }
)

// Remove from array
db.products.updateOne(
  { name: "Laptop" },
  { $pull: { tags: "business" } }
)

// Rename field
db.products.updateMany(
  {},
  { $rename: { "specifications": "specs" } }
)
```

#### Upsert (Update or Insert)

```javascript
db.products.updateOne(
  { name: "Smart Watch" },
  { 
    $set: {
      name: "Smart Watch",
      brand: "Apple",
      price: 35000,
      stock: 30
    }
  },
  { upsert: true }
)
```

### Delete Operations

#### Delete One Document

```javascript
db.products.deleteOne({ name: "USB-C Cable" })
```

#### Delete Multiple Documents

```javascript
// Delete all products with stock 0
db.products.deleteMany({ stock: 0 })

// Delete all products in category
db.products.deleteMany({ category: "Accessories" })
```

---

## Query Operators

### Comparison Operators

```javascript
// $eq - Equal to
db.products.find({ price: { $eq: 1200 } })

// $ne - Not equal to
db.products.find({ category: { $ne: "Electronics" } })

// $gt - Greater than
db.products.find({ price: { $gt: 5000 } })

// $gte - Greater than or equal
db.products.find({ stock: { $gte: 100 } })

// $lt - Less than
db.products.find({ price: { $lt: 2000 } })

// $lte - Less than or equal
db.products.find({ stock: { $lte: 50 } })

// $in - In array
db.products.find({ brand: { $in: ["Dell", "HP", "Lenovo"] } })

// $nin - Not in array
db.products.find({ category: { $nin: ["Toys", "Books"] } })
```

### Logical Operators

```javascript
// $and
db.products.find({
  $and: [
    { price: { $gte: 1000 } },
    { category: "Electronics" }
  ]
})

// $or
db.products.find({
  $or: [
    { brand: "Dell" },
    { brand: "HP" }
  ]
})

// $nor - Neither condition is true
db.products.find({
  $nor: [
    { price: { $lt: 1000 } },
    { stock: { $eq: 0 } }
  ]
})

// $not
db.products.find({
  price: { $not: { $gt: 5000 } }
})
```

### Element Operators

```javascript
// $exists - Field exists
db.products.find({ discount: { $exists: true } })

// $type - Field type
db.products.find({ price: { $type: "number" } })
```

### Array Operators

```javascript
// $all - Array contains all elements
db.products.find({ tags: { $all: ["wireless", "office"] } })

// $elemMatch - Array element matches condition
db.products.find({
  reviews: {
    $elemMatch: { rating: { $gte: 4 }, verified: true }
  }
})

// $size - Array size
db.products.find({ tags: { $size: 3 } })
```

### String Pattern Matching

```javascript
// $regex - Regular expression
db.products.find({ name: { $regex: /laptop/i } })

// Starts with
db.products.find({ name: { $regex: "^Gaming" } })

// Contains
db.products.find({ name: { $regex: "Mouse" } })
```

---

## Aggregation Framework

### What is Aggregation?

Aggregation processes data records and returns computed results. It groups values from multiple documents together and performs operations to return a single result.

### Basic Aggregation Pipeline

```javascript
db.products.aggregate([
  { $match: { category: "Electronics" } },
  { $group: { _id: "$brand", total: { $sum: 1 } } }
])
```

### $match - Filter Documents

```javascript
// Filter by category
db.products.aggregate([
  { $match: { category: "Electronics" } }
])

// Multiple conditions
db.products.aggregate([
  { 
    $match: { 
      category: "Electronics",
      price: { $gte: 10000 }
    }
  }
])
```

### $project - Select Fields

```javascript
// Include/exclude fields
db.products.aggregate([
  {
    $project: {
      name: 1,
      price: 1,
      category: 1,
      _id: 0
    }
  }
])

// Computed fields
db.products.aggregate([
  {
    $project: {
      name: 1,
      price: 1,
      discountedPrice: { $multiply: ["$price", 0.9] },
      priceWithTax: { $multiply: ["$price", 1.18] }
    }
  }
])

// Rename fields
db.products.aggregate([
  {
    $project: {
      productName: "$name",
      sellingPrice: "$price",
      averageRating: "$ratings.average"
    }
  }
])
```

### $group - Group Documents

```javascript
// Count by category
db.products.aggregate([
  {
    $group: {
      _id: "$category",
      count: { $sum: 1 }
    }
  }
])

// Sum by brand
db.products.aggregate([
  {
    $group: {
      _id: "$brand",
      totalStock: { $sum: "$stock" },
      totalValue: { $sum: { $multiply: ["$price", "$stock"] } }
    }
  }
])

// Average by category
db.products.aggregate([
  {
    $group: {
      _id: "$category",
      avgPrice: { $avg: "$price" },
      maxPrice: { $max: "$price" },
      minPrice: { $min: "$price" }
    }
  }
])

// Group all documents
db.products.aggregate([
  {
    $group: {
      _id: null,
      totalProducts: { $sum: 1 },
      avgPrice: { $avg: "$price" }
    }
  }
])
```

### $sort - Sort Documents

```javascript
// Sort by price
db.products.aggregate([
  { $sort: { price: -1 } }
])

// Multiple sort fields
db.products.aggregate([
  { $sort: { category: 1, price: -1 } }
])
```

### $limit and $skip

```javascript
// Top 5 expensive products
db.products.aggregate([
  { $sort: { price: -1 } },
  { $limit: 5 }
])

// Pagination
db.products.aggregate([
  { $sort: { name: 1 } },
  { $skip: 10 },
  { $limit: 5 }
])
```

---

## Advanced Aggregation

### $unwind - Deconstruct Arrays

```javascript
// Unwind order items
db.orders.aggregate([
  { $unwind: "$items" }
])

// Result: Each item becomes a separate document
// Before: 1 order with 2 items
// After: 2 documents, one for each item

// Practical example: Find all products ordered
db.orders.aggregate([
  { $unwind: "$items" },
  {
    $group: {
      _id: "$items.productName",
      totalQuantity: { $sum: "$items.quantity" },
      totalRevenue: { $sum: { $multiply: ["$items.quantity", "$items.price"] } }
    }
  },
  { $sort: { totalRevenue: -1 } }
])
```

### $addFields - Add New Fields

```javascript
// Add calculated field
db.products.aggregate([
  {
    $addFields: {
      totalValue: { $multiply: ["$price", "$stock"] },
      inStock: { $gt: ["$stock", 0] }
    }
  }
])

// Add nested field
db.products.aggregate([
  {
    $addFields: {
      "ratings.rounded": { $round: ["$ratings.average", 0] }
    }
  }
])
```

### $lookup - Join Collections

```javascript
// Join orders with products (using embedded items)
db.orders.aggregate([
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customerDetails"
    }
  },
  { $unwind: "$customerDetails" },
  {
    $project: {
      orderId: 1,
      orderDate: 1,
      totalAmount: 1,
      customerName: "$customerDetails.name",
      customerEmail: "$customerDetails.email"
    }
  }
])

// Join reviews with customers
db.reviews.aggregate([
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customer"
    }
  },
  { $unwind: "$customer" },
  {
    $project: {
      productName: 1,
      rating: 1,
      comment: 1,
      customerName: "$customer.name",
      customerCity: "$customer.address.city"
    }
  }
])

// With pipeline (advanced) - Get orders with product details
db.orders.aggregate([
  { $unwind: "$items" },
  {
    $lookup: {
      from: "products",
      let: { prodName: "$items.productName" },
      pipeline: [
        { $match: { $expr: { $eq: ["$name", "$prodName"] } } },
        { $project: { name: 1, brand: 1, category: 1, ratings: 1 } }
      ],
      as: "productInfo"
    }
  },
  { $unwind: "$productInfo" }
])
```

### $bucket - Group by Range

```javascript
// Group products by price range
db.products.aggregate([
  {
    $bucket: {
      groupBy: "$price",
      boundaries: [0, 1000, 5000, 10000, 50000],
      default: "Other",
      output: {
        count: { $sum: 1 },
        products: { $push: "$name" }
      }
    }
  }
])
```

### $facet - Multiple Pipelines

```javascript
// Run multiple aggregations simultaneously
db.products.aggregate([
  {
    $facet: {
      byCategory: [
        { $group: { _id: "$category", count: { $sum: 1 } } }
      ],
      byPriceRange: [
        {
          $bucket: {
            groupBy: "$price",
            boundaries: [0, 5000, 20000, 50000],
            default: "Expensive"
          }
        }
      ],
      topProducts: [
        { $sort: { "ratings.average": -1 } },
        { $limit: 5 },
        { $project: { name: 1, "ratings.average": 1 } }
      ]
    }
  }
])
```

### Complex Pipeline Example

```javascript
// Customer Purchase Report with Product Categories
db.orders.aggregate([
  // Stage 1: Match only delivered orders
  { $match: { status: "delivered" } },
  
  // Stage 2: Lookup customer information
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customer"
    }
  },
  { $unwind: "$customer" },
  
  // Stage 3: Unwind items to process each product
  { $unwind: "$items" },
  
  // Stage 4: Lookup product details
  {
    $lookup: {
      from: "products",
      localField: "items.productName",
      foreignField: "name",
      as: "product"
    }
  },
  { $unwind: "$product" },
  
  // Stage 5: Calculate item total
  {
    $addFields: {
      itemTotal: { $multiply: ["$items.quantity", "$items.price"] }
    }
  },
  
  // Stage 6: Group by customer and category
  {
    $group: {
      _id: {
        customerId: "$customer._id",
        customerName: "$customer.name",
        category: "$product.category"
      },
      totalSpent: { $sum: "$itemTotal" },
      itemsPurchased: { $sum: "$items.quantity" },
      orders: { $addToSet: "$orderId" }
    }
  },
  
  // Stage 7: Reshape output
  {
    $project: {
      _id: 0,
      customerName: "$_id.customerName",
      category: "$_id.category",
      totalSpent: 1,
      itemsPurchased: 1,
      orderCount: { $size: "$orders" }
    }
  },
  
  // Stage 8: Sort by spending
  { $sort: { totalSpent: -1 } }
])

// Find top customers with their favorite categories
db.customers.aggregate([
  // Lookup all orders
  {
    $lookup: {
      from: "orders",
      localField: "_id",
      foreignField: "customerId",
      as: "customerOrders"
    }
  },
  
  // Filter customers with orders
  { $match: { "customerOrders.0": { $exists: true } } },
  
  // Unwind orders and items
  { $unwind: "$customerOrders" },
  { $unwind: "$customerOrders.items" },
  
  // Lookup product category
  {
    $lookup: {
      from: "products",
      localField: "customerOrders.items.productName",
      foreignField: "name",
      as: "productInfo"
    }
  },
  { $unwind: "$productInfo" },
  
  // Group by customer and category
  {
    $group: {
      _id: {
        customerId: "$_id",
        customerName: "$name",
        category: "$productInfo.category"
      },
      categorySpending: { 
        $sum: { 
          $multiply: [
            "$customerOrders.items.quantity",
            "$customerOrders.items.price"
          ]
        }
      }
    }
  },
  
  // Group again to find favorite category
  {
    $sort: { categorySpending: -1 }
  },
  {
    $group: {
      _id: "$_id.customerId",
      customerName: { $first: "$_id.customerName" },
      favoriteCategory: { $first: "$_id.category" },
      maxSpending: { $first: "$categorySpending" },
      allCategories: {
        $push: {
          category: "$_id.category",
          spending: "$categorySpending"
        }
      }
    }
  },
  
  // Final projection
  {
    $project: {
      _id: 0,
      customerName: 1,
      favoriteCategory: 1,
      maxSpending: 1,
      totalCategories: { $size: "$allCategories" }
    }
  }
])
```

---

## Indexing & Performance

### What are Indexes?

Indexes improve query performance by creating a data structure that allows MongoDB to quickly locate documents.

### Create Index

```javascript
// Single field index
db.products.createIndex({ name: 1 })

// Compound index
db.products.createIndex({ category: 1, price: -1 })

// Unique index
db.products.createIndex({ sku: 1 }, { unique: true })

// Text index for search
db.products.createIndex({ name: "text", description: "text" })
```

### View Indexes

```javascript
// List all indexes
db.products.getIndexes()
```

### Drop Index

```javascript
// Drop by name
db.products.dropIndex("name_1")

// Drop by specification
db.products.dropIndex({ category: 1 })
```

### Query Performance

```javascript
// Explain query execution
db.products.find({ category: "Electronics" }).explain("executionStats")

// Check if index is used
db.products.find({ price: { $gt: 5000 } }).explain()
```

---

## Practice Problems

### Problem 1: Basic CRUD
**Task**: Create a products collection with 5 products. Each product should have name, brand, category, price, and stock.

<details>
<summary>Solution</summary>

```javascript
db.products.insertMany([
  { name: "Laptop", brand: "Dell", category: "Electronics", price: 45000, stock: 25 },
  { name: "Mouse", brand: "Logitech", category: "Accessories", price: 1200, stock: 150 },
  { name: "Keyboard", brand: "Razer", category: "Accessories", price: 5500, stock: 45 },
  { name: "Monitor", brand: "Samsung", category: "Electronics", price: 18000, stock: 30 },
  { name: "Webcam", brand: "Logitech", category: "Accessories", price: 3500, stock: 60 }
])
```
</details>

### Problem 2: Query with Conditions
**Task**: Find all products priced between 2000 and 10000, in the "Accessories" category, sorted by price (highest first).

<details>
<summary>Solution</summary>

```javascript
db.products.find({
  category: "Accessories",
  price: { $gte: 2000, $lte: 10000 }
}).sort({ price: -1 })
```
</details>

### Problem 3: Update Operations
**Task**: Increase the stock by 20 for all products where stock is less than 50.

<details>
<summary>Solution</summary>

```javascript
db.products.updateMany(
  { stock: { $lt: 50 } },
  { $inc: { stock: 20 } }
)
```
</details>

### Problem 4: Aggregation - Grouping
**Task**: Calculate the total stock value (price × stock) for each brand.

<details>
<summary>Solution</summary>

```javascript
db.products.aggregate([
  {
    $group: {
      _id: "$brand",
      totalValue: { $sum: { $multiply: ["$price", "$stock"] } },
      totalProducts: { $sum: 1 }
    }
  },
  { $sort: { totalValue: -1 } }
])
```
</details>

### Problem 5: Array Operations
**Task**: Add tags ["featured", "popular"] to all products with price > 10000.

<details>
<summary>Solution</summary>

```javascript
db.products.updateMany(
  { price: { $gt: 10000 } },
  { $addToSet: { tags: { $each: ["featured", "popular"] } } }
)
```
</details>

### Problem 6: Complex Aggregation
**Task**: Find the average price of products in each category, but only for categories that have more than 2 products.

<details>
<summary>Solution</summary>

```javascript
db.products.aggregate([
  {
    $group: {
      _id: "$category",
      avgPrice: { $avg: "$price" },
      count: { $sum: 1 }
    }
  },
  { $match: { count: { $gt: 2 } } },
  { $sort: { avgPrice: -1 } }
])
```
</details>

### Problem 7: Lookup Practice
**Task**: Join orders with customers to show order details with customer information (name, email, city).

<details>
<summary>Solution</summary>

```javascript
db.orders.aggregate([
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "_id",
      as: "customerInfo"
    }
  },
  { $unwind: "$customerInfo" },
  {
    $project: {
      orderId: 1,
      orderDate: 1,
      totalAmount: 1,
      status: 1,
      customerName: "$customerInfo.name",
      customerEmail: "$customerInfo.email",
      customerCity: "$customerInfo.address.city"
    }
  }
])
```
</details>

### Problem 8: Text Search
**Task**: Create a text index on product names and search for products containing "mouse" or "keyboard".

<details>
<summary>Solution</summary>

```javascript
// Create text index
db.products.createIndex({ name: "text" })

// Search
db.products.find({ $text: { $search: "mouse keyboard" } })
```
</details>

### Problem 9: Pipeline with Multiple Stages
**Task**: Find brands with average product price > 5000, show top 3 brands by total stock value.

<details>
<summary>Solution</summary>

```javascript
db.products.aggregate([
  {
    $group: {
      _id: "$brand",
      avgPrice: { $avg: "$price" },
      totalStockValue: { $sum: { $multiply: ["$price", "$stock"] } }
    }
  },
  { $match: { avgPrice: { $gt: 5000 } } },
  { $sort: { totalStockValue: -1 } },
  { $limit: 3 }
])
```
</details>

### Problem 10: Data Transformation
**Task**: Create a new field "priceCategory" based on price: "Budget" (<5000), "Mid-range" (5000-20000), "Premium" (>20000).

<details>
<summary>Solution</summary>

```javascript
db.products.aggregate([
  {
    $addFields: {
      priceCategory: {
        $switch: {
          branches: [
            { case: { $lt: ["$price", 5000] }, then: "Budget" },
            { case: { $lte: ["$price", 20000] }, then: "Mid-range" }
          ],
          default: "Premium"
        }
      }
    }
  }
])

// To update the collection
db.products.updateMany({}, [
  {
    $set: {
      priceCategory: {
        $switch: {
          branches: [
            { case: { $lt: ["$price", 5000] }, then: "Budget" },
            { case: { $lte: ["$price", 20000] }, then: "Mid-range" }
          ],
          default: "Premium"
        }
      }
    }
  }
])
```
</details>

---

## Additional Resources

### Useful Commands

```javascript
// Get collection stats
db.products.stats()

// Count documents
db.products.countDocuments()
db.products.countDocuments({ category: "Electronics" })

// Distinct values
db.products.distinct("category")
db.products.distinct("brand", { price: { $gt: 5000 } })

// Rename collection
db.products.renameCollection("items")

// Check database size
db.stats()
```

### Best Practices

1. **Use indexes** for frequently queried fields
2. **Limit projections** - only fetch required fields
3. **Use aggregation** for complex queries instead of multiple finds
4. **Create compound indexes** for multi-field queries
5. **Use $match early** in aggregation pipelines to reduce data
6. **Avoid $where** operator - use native operators instead
7. **Use connection pooling** in production applications

---

## Course Summary

You've learned:
- ✅ MongoDB installation and setup
- ✅ Basic commands (mongod, mongosh, Compass)
- ✅ CRUD operations (Create, Read, Update, Delete)
- ✅ Query operators (comparison, logical, array)
- ✅ Aggregation framework basics ($match, $group, $project, $sort)
- ✅ Advanced aggregation ($lookup, $unwind, $addFields, $bucket, $facet)
- ✅ Indexing for performance
- ✅ 10 practical problems with solutions

### Next Steps
- Practice with real datasets
- Build a project using MongoDB
- Explore MongoDB Atlas (cloud database)
- Learn about sharding and replication
- Study MongoDB security and backup strategies

---

**Happy Learning! 🚀**