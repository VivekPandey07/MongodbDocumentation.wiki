# MongoDB Query Series - 50 Short Videos (3 mins each)

## 📚 Table of Contents
- [Basic CRUD Operations (1-10)](#basic-crud-operations)
- [Query Operators & Filtering (11-20)](#query-operators--filtering)
- [Basic Aggregation (21-30)](#basic-aggregation)
- [Advanced Aggregation (31-40)](#advanced-aggregation)
- [Performance & Indexing (41-45)](#performance--indexing)
- [Real-world Scenarios (46-50)](#real-world-scenarios)

---

## Basic CRUD Operations

### Video 1: Find All Customers
**Question:** How do I retrieve all customers from the database?

**Query:**
```javascript
db.customers.find()
```

**Concept:** Basic `find()` operation without filters returns all documents.

---

### Video 2: Find Customer by Email
**Question:** How do I find a specific customer using their email?

**Query:**
```javascript
db.customers.findOne({ email: "Tara.Jast@gmail.com" })
```

**Concept:** `findOne()` returns a single document matching the criteria.

---

### Video 3: Insert New Customer
**Question:** How do I add a new customer to the database?

**Query:**
```javascript
db.customers.insertOne({
  name: "John Doe",
  email: "john.doe@example.com",
  phone: "(123) 456-7890",
  address: {
    street: "123 Main St",
    city: "New York",
    state: "NY",
    pincode: "10001"
  },
  registeredDate: new Date(),
  orders: 0,
  totalSpent: 0
})
```

**Concept:** `insertOne()` adds a single document with nested objects.

---

### Video 4: Update Customer Phone Number
**Question:** How do I update a customer's phone number?

**Query:**
```javascript
db.customers.updateOne(
  { email: "Tara.Jast@gmail.com" },
  { $set: { phone: "(555) 123-4567" } }
)
```

**Concept:** `updateOne()` with `$set` operator modifies specific fields.

---

### Video 5: Delete Customer by ID
**Question:** How do I remove a customer from the database?

**Query:**
```javascript
db.customers.deleteOne({ 
  _id: ObjectId("693acb68429c61dcc82a9933") 
})
```

**Concept:** `deleteOne()` removes a single document matching the criteria.

---

### Video 6: Find Products by Category
**Question:** How do I find all products in the "Mobile" category?

**Query:**
```javascript
db.products.find({ category: "Mobile" })
```

**Concept:** Filtering documents by a specific field value.

---

### Video 7: Count Total Orders
**Question:** How do I count the total number of orders?

**Query:**
```javascript
db.orders.countDocuments()
```

**Concept:** `countDocuments()` returns the total count of documents.

---

### Video 8: Find Orders by Status
**Question:** How do I find all pending orders?

**Query:**
```javascript
db.orders.find({ status: "pending" })
```

**Concept:** Simple equality filter on status field.

---

### Video 9: Update Product Stock
**Question:** How do I update the stock quantity of a product?

**Query:**
```javascript
db.products.updateOne(
  { name: "Elegant Cotton Cheese" },
  { $set: { stock: 150 } }
)
```

**Concept:** Updating numeric fields with `$set`.

---

### Video 10: Insert Multiple Products
**Question:** How do I add multiple products at once?

**Query:**
```javascript
db.products.insertMany([
  {
    name: "Laptop Pro",
    brand: "TechCorp",
    category: "Laptop",
    price: 89999,
    stock: 50
  },
  {
    name: "Wireless Mouse",
    brand: "Gadgets Inc",
    category: "Accessories",
    price: 1299,
    stock: 200
  }
])
```

**Concept:** `insertMany()` adds multiple documents in one operation.

---

## Query Operators & Filtering

### Video 11: Find Products Within Price Range
**Question:** How do I find products priced between ₹20,000 and ₹60,000?

**Query:**
```javascript
db.products.find({
  price: { $gte: 20000, $lte: 60000 }
})
```

**Concept:** `$gte` (greater than or equal) and `$lte` (less than or equal) operators.

---

### Video 12: Find High-Rated Products
**Question:** How do I find products with average rating above 4.0?

**Query:**
```javascript
db.products.find({
  "ratings.average": { $gt: 4.0 }
})
```

**Concept:** Querying nested fields using dot notation and `$gt` operator.

---

### Video 13: Find Products with Specific Tags
**Question:** How do I find all premium products?

**Query:**
```javascript
db.products.find({
  tags: "premium"
})
```

**Concept:** Querying array fields - matches if array contains the value.

---

### Video 14: Find Products with Multiple Tags
**Question:** How do I find products that have both "premium" AND "limited" tags?

**Query:**
```javascript
db.products.find({
  tags: { $all: ["premium", "limited"] }
})
```

**Concept:** `$all` operator ensures array contains all specified values.

---

### Video 15: Find Customers by State (OR condition)
**Question:** How do I find customers from Colorado OR Arizona?

**Query:**
```javascript
db.customers.find({
  "address.state": { $in: ["Colorado", "Arizona"] }
})
```

**Concept:** `$in` operator for OR conditions with multiple values.

---

### Video 16: Find Orders NOT Delivered
**Question:** How do I find orders that are not delivered?

**Query:**
```javascript
db.orders.find({
  status: { $ne: "delivered" }
})
```

**Concept:** `$ne` (not equal) operator for exclusion.

---

### Video 17: Find Products with Low Stock
**Question:** How do I find products with stock less than 50?

**Query:**
```javascript
db.products.find({
  stock: { $lt: 50 }
})
```

**Concept:** `$lt` (less than) operator for numeric comparisons.

---

### Video 18: Find Recent Orders (Last 30 Days)
**Question:** How do I find orders placed in the last 30 days?

**Query:**
```javascript
db.orders.find({
  orderDate: {
    $gte: new Date(new Date().setDate(new Date().getDate() - 30))
  }
})
```

**Concept:** Date comparisons using `$gte` with Date objects.

---

### Video 19: Find Verified Reviews Only
**Question:** How do I find only verified customer reviews?

**Query:**
```javascript
db.reviews.find({
  verified: true
})
```

**Concept:** Boolean field filtering.

---

### Video 20: Pattern Matching - Find Customers by Name
**Question:** How do I find customers whose name starts with "Mr."?

**Query:**
```javascript
db.customers.find({
  name: { $regex: "^Mr\.", $options: "i" }
})
```

**Concept:** `$regex` for pattern matching with case-insensitive option.

---

## Basic Aggregation

### Video 21: Calculate Total Revenue
**Question:** How do I calculate the total revenue from all orders?

**Query:**
```javascript
db.orders.aggregate([
  {
    $group: {
      _id: null,
      totalRevenue: { $sum: "$totalAmount" }
    }
  }
])
```

**Concept:** `$group` stage with `$sum` accumulator.

---

### Video 22: Count Orders by Status
**Question:** How do I count orders grouped by their status?

**Query:**
```javascript
db.orders.aggregate([
  {
    $group: {
      _id: "$status",
      count: { $sum: 1 }
    }
  }
])
```

**Concept:** Grouping by field with count aggregation.

---

### Video 23: Average Product Rating by Category
**Question:** What's the average product rating for each category?

**Query:**
```javascript
db.products.aggregate([
  {
    $group: {
      _id: "$category",
      avgRating: { $avg: "$ratings.average" }
    }
  }
])
```

**Concept:** `$avg` accumulator for calculating averages.

---

### Video 24: Find Top 5 Expensive Products
**Question:** How do I find the 5 most expensive products?

**Query:**
```javascript
db.products.aggregate([
  { $sort: { price: -1 } },
  { $limit: 5 }
])
```

**Concept:** `$sort` (descending) and `$limit` stages.

---

### Video 25: Total Spent by Each Customer
**Question:** How much has each customer spent in total?

**Query:**
```javascript
db.customers.aggregate([
  {
    $project: {
      name: 1,
      totalSpent: 1
    }
  },
  { $sort: { totalSpent: -1 } }
])
```

**Concept:** `$project` for field selection and `$sort`.

---

### Video 26: Count Products by Brand
**Question:** How many products does each brand have?

**Query:**
```javascript
db.products.aggregate([
  {
    $group: {
      _id: "$brand",
      productCount: { $sum: 1 }
    }
  },
  { $sort: { productCount: -1 } }
])
```

**Concept:** Grouping with count and sorting results.

---

### Video 27: Filter and Count High-Value Orders
**Question:** How many orders are above ₹100,000?

**Query:**
```javascript
db.orders.aggregate([
  {
    $match: { totalAmount: { $gt: 100000 } }
  },
  {
    $count: "highValueOrders"
  }
])
```

**Concept:** `$match` for filtering before aggregation, `$count` for counting.

---

### Video 28: Calculate Average Order Value
**Question:** What's the average order value across all orders?

**Query:**
```javascript
db.orders.aggregate([
  {
    $group: {
      _id: null,
      avgOrderValue: { $avg: "$totalAmount" }
    }
  }
])
```

**Concept:** Simple average calculation across all documents.

---

### Video 29: Total Stock Value by Category
**Question:** What's the total inventory value for each product category?

**Query:**
```javascript
db.products.aggregate([
  {
    $group: {
      _id: "$category",
      totalValue: {
        $sum: { $multiply: ["$price", "$stock"] }
      }
    }
  }
])
```

**Concept:** Using `$multiply` within aggregation for calculations.

---

### Video 30: Products with Minimum Stock
**Question:** What's the minimum stock level for each category?

**Query:**
```javascript
db.products.aggregate([
  {
    $group: {
      _id: "$category",
      minStock: { $min: "$stock" }
    }
  }
])
```

**Concept:** `$min` accumulator for finding minimum values.

---

## Advanced Aggregation

### Video 31: Join Orders with Customer Data
**Question:** How do I get order details along with customer information?

**Query:**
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
      totalAmount: 1,
      "customerInfo.name": 1,
      "customerInfo.email": 1
    }
  }
])
```

**Concept:** `$lookup` for joining collections, `$unwind` to flatten arrays.

---

### Video 32: Calculate Monthly Revenue
**Question:** How do I calculate revenue for each month?

**Query:**
```javascript
db.orders.aggregate([
  {
    $group: {
      _id: {
        year: { $year: "$orderDate" },
        month: { $month: "$orderDate" }
      },
      monthlyRevenue: { $sum: "$totalAmount" },
      orderCount: { $sum: 1 }
    }
  },
  { $sort: { "_id.year": -1, "_id.month": -1 } }
])
```

**Concept:** Date extraction with `$year` and `$month`, grouping by multiple fields.

---

### Video 33: Top 5 Customers by Total Spending
**Question:** Who are the top 5 customers by total spending?

**Query:**
```javascript
db.orders.aggregate([
  {
    $group: {
      _id: "$customerId",
      totalSpent: { $sum: "$totalAmount" },
      orderCount: { $sum: 1 }
    }
  },
  { $sort: { totalSpent: -1 } },
  { $limit: 5 },
  {
    $lookup: {
      from: "customers",
      localField: "_id",
      foreignField: "_id",
      as: "customerDetails"
    }
  },
  { $unwind: "$customerDetails" },
  {
    $project: {
      customerName: "$customerDetails.name",
      email: "$customerDetails.email",
      totalSpent: 1,
      orderCount: 1
    }
  }
])
```

**Concept:** Complex pipeline with grouping, sorting, limiting, and lookup.

---

### Video 34: Products Never Ordered
**Question:** Which products have never been ordered?

**Query:**
```javascript
db.products.aggregate([
  {
    $lookup: {
      from: "orders",
      let: { productName: "$name" },
      pipeline: [
        { $unwind: "$items" },
        {
          $match: {
            $expr: { $eq: ["$items.productName", "$$productName"] }
          }
        }
      ],
      as: "orderInfo"
    }
  },
  {
    $match: { orderInfo: { $size: 0 } }
  },
  {
    $project: {
      name: 1,
      category: 1,
      price: 1,
      stock: 1
    }
  }
])
```

**Concept:** Advanced `$lookup` with pipeline, `$unwind` for nested arrays.

---

### Video 35: Average Items per Order
**Question:** What's the average number of items per order?

**Query:**
```javascript
db.orders.aggregate([
  {
    $project: {
      itemCount: { $size: "$items" }
    }
  },
  {
    $group: {
      _id: null,
      avgItemsPerOrder: { $avg: "$itemCount" }
    }
  }
])
```

**Concept:** `$size` to get array length, then averaging.

---

### Video 36: Revenue by Payment Method
**Question:** What's the total revenue for each payment method?

**Query:**
```javascript
db.orders.aggregate([
  {
    $group: {
      _id: "$paymentMethod",
      totalRevenue: { $sum: "$totalAmount" },
      orderCount: { $sum: 1 }
    }
  },
  { $sort: { totalRevenue: -1 } }
])
```

**Concept:** Grouping by payment method with multiple accumulators.

---

### Video 37: Customer Retention Rate
**Question:** How many customers have made repeat purchases?

**Query:**
```javascript
db.customers.aggregate([
  {
    $project: {
      name: 1,
      email: 1,
      orders: 1,
      isRepeatCustomer: { $gt: ["$orders", 1] }
    }
  },
  {
    $group: {
      _id: "$isRepeatCustomer",
      count: { $sum: 1 }
    }
  }
])
```

**Concept:** Conditional logic with `$gt`, categorizing customers.

---

### Video 38: Product Performance Dashboard
**Question:** Show me complete product performance metrics?

**Query:**
```javascript
db.products.aggregate([
  {
    $lookup: {
      from: "reviews",
      localField: "name",
      foreignField: "productName",
      as: "reviews"
    }
  },
  {
    $project: {
      name: 1,
      category: 1,
      price: 1,
      stock: 1,
      inventoryValue: { $multiply: ["$price", "$stock"] },
      avgRating: "$ratings.average",
      reviewCount: { $size: "$reviews" }
    }
  },
  { $sort: { inventoryValue: -1 } }
])
```

**Concept:** Combining lookup with calculated fields.

---

### Video 39: Bucket Products by Price Range
**Question:** How many products fall into different price ranges?

**Query:**
```javascript
db.products.aggregate([
  {
    $bucket: {
      groupBy: "$price",
      boundaries: [0, 10000, 30000, 50000, 100000],
      default: "100000+",
      output: {
        count: { $sum: 1 },
        products: { $push: "$name" }
      }
    }
  }
])
```

**Concept:** `$bucket` for categorizing into ranges.

---

### Video 40: Faceted Search on Products
**Question:** How do I create multiple aggregation summaries at once?

**Query:**
```javascript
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
            boundaries: [0, 20000, 50000, 100000],
            default: "100000+"
          }
        }
      ],
      topRated: [
        { $sort: { "ratings.average": -1 } },
        { $limit: 5 },
        { $project: { name: 1, "ratings.average": 1 } }
      ]
    }
  }
])
```

**Concept:** `$facet` for running multiple aggregation pipelines in parallel.

---

## Performance & Indexing

### Video 41: Create Index on Email
**Question:** How do I speed up customer searches by email?

**Query:**
```javascript
db.customers.createIndex({ email: 1 }, { unique: true })
```

**Concept:** Single field index with uniqueness constraint.

---

### Video 42: Compound Index for Orders
**Question:** How do I optimize queries on status and orderDate?

**Query:**
```javascript
db.orders.createIndex({ status: 1, orderDate: -1 })
```

**Concept:** Compound index for multiple fields in queries.

---

### Video 43: Text Index for Product Search
**Question:** How do I enable full-text search on product names?

**Query:**
```javascript
db.products.createIndex({ name: "text", brand: "text" })

// Using the text index
db.products.find({ $text: { $search: "Laptop Wireless" } })
```

**Concept:** Text index creation and text search.

---

### Video 44: Explain Query Performance
**Question:** How do I analyze if my query is using indexes efficiently?

**Query:**
```javascript
db.products.find({ 
  category: "Mobile", 
  price: { $lt: 50000 } 
}).explain("executionStats")
```

**Concept:** `explain()` method to analyze query performance.

---

### Video 45: Drop and List Indexes
**Question:** How do I manage existing indexes?

**Query:**
```javascript
// List all indexes
db.products.getIndexes()

// Drop specific index
db.products.dropIndex("category_1")

// Drop all indexes except _id
db.products.dropIndexes()
```

**Concept:** Index management operations.

---

## Real-world Scenarios

### Video 46: Customer Lifetime Value Analysis
**Question:** Calculate each customer's lifetime value with detailed metrics?

**Query:**
```javascript
db.orders.aggregate([
  {
    $group: {
      _id: "$customerId",
      totalRevenue: { $sum: "$totalAmount" },
      orderCount: { $sum: 1 },
      avgOrderValue: { $avg: "$totalAmount" },
      firstOrder: { $min: "$orderDate" },
      lastOrder: { $max: "$orderDate" }
    }
  },
  {
    $lookup: {
      from: "customers",
      localField: "_id",
      foreignField: "_id",
      as: "customer"
    }
  },
  { $unwind: "$customer" },
  {
    $project: {
      customerName: "$customer.name",
      email: "$customer.email",
      totalRevenue: 1,
      orderCount: 1,
      avgOrderValue: { $round: ["$avgOrderValue", 2] },
      daysSinceFirstOrder: {
        $dateDiff: {
          startDate: "$firstOrder",
          endDate: new Date(),
          unit: "day"
        }
      },
      daysSinceLastOrder: {
        $dateDiff: {
          startDate: "$lastOrder",
          endDate: new Date(),
          unit: "day"
        }
      }
    }
  },
  { $sort: { totalRevenue: -1 } }
])
```

**Concept:** Complex pipeline with date calculations, multiple lookups, and business metrics.

---

### Video 47: Inventory Reorder Alert
**Question:** Which products need restocking urgently?

**Query:**
```javascript
db.products.aggregate([
  {
    $lookup: {
      from: "orders",
      let: { prodName: "$name" },
      pipeline: [
        { $unwind: "$items" },
        {
          $match: {
            $expr: { $eq: ["$items.productName", "$$prodName"] },
            orderDate: {
              $gte: new Date(new Date().setDate(new Date().getDate() - 30))
            }
          }
        },
        {
          $group: {
            _id: null,
            totalSold: { $sum: "$items.quantity" }
          }
        }
      ],
      as: "salesData"
    }
  },
  {
    $addFields: {
      monthlySales: {
        $ifNull: [{ $arrayElemAt: ["$salesData.totalSold", 0] }, 0]
      }
    }
  },
  {
    $addFields: {
      daysOfStockLeft: {
        $cond: {
          if: { $gt: ["$monthlySales", 0] },
          then: { $divide: ["$stock", { $divide: ["$monthlySales", 30] }] },
          else: 999
        }
      }
    }
  },
  {
    $match: { daysOfStockLeft: { $lt: 15 } }
  },
  {
    $project: {
      name: 1,
      category: 1,
      currentStock: "$stock",
      monthlySales: 1,
      daysOfStockLeft: { $round: ["$daysOfStockLeft", 1] },
      urgency: {
        $switch: {
          branches: [
            { case: { $lt: ["$daysOfStockLeft", 5] }, then: "CRITICAL" },
            { case: { $lt: ["$daysOfStockLeft", 10] }, then: "HIGH" },
            { case: { $lt: ["$daysOfStockLeft", 15] }, then: "MEDIUM" }
          ],
          default: "LOW"
        }
      }
    }
  },
  { $sort: { daysOfStockLeft: 1 } }
])
```

**Concept:** Real-world inventory management with sales velocity calculations.

---

### Video 48: Customer Segmentation (RFM Analysis)
**Question:** Segment customers based on Recency, Frequency, and Monetary value?

**Query:**
```javascript
db.orders.aggregate([
  {
    $group: {
      _id: "$customerId",
      lastOrderDate: { $max: "$orderDate" },
      orderCount: { $sum: 1 },
      totalSpent: { $sum: "$totalAmount" }
    }
  },
  {
    $addFields: {
      recencyDays: {
        $dateDiff: {
          startDate: "$lastOrderDate",
          endDate: new Date(),
          unit: "day"
        }
      }
    }
  },
  {
    $addFields: {
      recencyScore: {
        $switch: {
          branches: [
            { case: { $lte: ["$recencyDays", 30] }, then: 5 },
            { case: { $lte: ["$recencyDays", 60] }, then: 4 },
            { case: { $lte: ["$recencyDays", 90] }, then: 3 },
            { case: { $lte: ["$recencyDays", 180] }, then: 2 }
          ],
          default: 1
        }
      },
      frequencyScore: {
        $switch: {
          branches: [
            { case: { $gte: ["$orderCount", 10] }, then: 5 },
            { case: { $gte: ["$orderCount", 7] }, then: 4 },
            { case: { $gte: ["$orderCount", 5] }, then: 3 },
            { case: { $gte: ["$orderCount", 3] }, then: 2 }
          ],
          default: 1
        }
      },
      monetaryScore: {
        $switch: {
          branches: [
            { case: { $gte: ["$totalSpent", 500000] }, then: 5 },
            { case: { $gte: ["$totalSpent", 300000] }, then: 4 },
            { case: { $gte: ["$totalSpent", 150000] }, then: 3 },
            { case: { $gte: ["$totalSpent", 50000] }, then: 2 }
          ],
          default: 1
        }
      }
    }
  },
  {
    $addFields: {
      rfmScore: {
        $add: ["$recencyScore", "$frequencyScore", "$monetaryScore"]
      }
    }
  },
  {
    $addFields: {
      segment: {
        $switch: {
          branches: [
            { case: { $gte: ["$rfmScore", 13] }, then: "Champions" },
            { case: { $gte: ["$rfmScore", 10] }, then: "Loyal Customers" },
            { case: { $gte: ["$rfmScore", 7] }, then: "Potential Loyalists" },
            { case: { $gte: ["$rfmScore", 5] }, then: "At Risk" }
          ],
          default: "Needs Attention"
        }
      }
    }
  },
  {
    $lookup: {
      from: "customers",
      localField: "_id",
      foreignField: "_id",
      as: "customerInfo"
    }
  },
  { $unwind: "$customerInfo" },
  {
    $project: {
      customerName: "$customerInfo.name",
      email: "$customerInfo.email",
      segment: 1,
      recencyDays: 1,
      orderCount: 1,
      totalSpent: 1,
      rfmScore: 1
    }
  },
  { $sort: { rfmScore: -1 } }
])
```

**Concept:** Advanced customer analytics with scoring and segmentation.

---

### Video 49: Product Recommendation Engine
**Question:** Suggest products based on customer purchase history?

**Query:**
```javascript
db.orders.aggregate([
  // Find products bought together
  {
    $match: {
      customerId: ObjectId("693acb68429c61dcc82a9933")
    }
  },
  { $unwind: "$items" },
  {
    $group: {
      _id: "$items.productName",
      purchaseCount: { $sum: 1 }
    }
  },
  // Find other customers who bought the same products
  {
    $lookup: {
      from: "orders",
      let: { boughtProduct: "$_id" },
      pipeline: [
        { $unwind: "$items" },
        {
          $match: {
            $expr: { $eq: ["$items.productName", "$$boughtProduct"] },
            customerId: { $ne: ObjectId("693acb68429c61dcc82a9933") }
          }
        },
        {
          $group: {
            _id: "$customerId",
            orders: { $push: "$items.productName" }
          }
        }
      ],
      as: "similarCustomers"
    }
  },
  { $unwind: "$similarCustomers" },
  { $unwind: "$similarCustomers.orders" },
  {
    $group: {
      _id: "$similarCustomers.orders",
      recommendationScore: { $sum: 1 }
    }
  },
  // Exclude already purchased products
  {
    $lookup: {
      from: "orders",
      let: { recommendedProduct: "$_id" },
      pipeline: [
        {
          $match: {
            customerId: ObjectId("693acb68429c61dcc82a9933")
          }
        },
        { $unwind: "$items" },
        {
          $match: {
            $expr: { $eq: ["$items.productName", "$$recommendedProduct"] }
          }
        }
      ],
      as: "alreadyPurchased"
    }
  },
  {
    $match: { alreadyPurchased: { $size: 0 } }
  },
  // Get product details
  {
    $lookup: {
      from: "products",
      localField: "_id",
      foreignField: "name",
      as: "productInfo"
    }
  },
  { $unwind: "$productInfo" },
  {
    $project: {
      productName: "$_id",
      category: "$productInfo.category",
      price: "$productInfo.price",
      rating: "$productInfo.ratings.average",
      recommendationScore: 1
    }
  },
  { $sort: { recommendationScore: -1, rating: -1 } },
  { $limit: 10 }
])
```

**Concept:** Collaborative filtering recommendation system.

---

### Video 50: Complete Sales Dashboard Data
**Question:** Generate comprehensive sales dashboard with all key metrics?

**Query:**
```javascript
db.orders.aggregate([
  {
    $facet: {
      // Overall metrics
      overallMetrics: [
        {
          $group: {
            _id: null,
            totalRevenue: { $sum: "$totalAmount" },
            totalOrders