#  Shams AI

##  Overview

An end-to-end, data-powered platform to simplify the process of solar companies handling their products, gathering customer specifications, and creating detailed technical and financial proposals.

This solution eliminates inefficient, prone-to-human-error processes by automating an entire pipeline from choosing products to sharing proposals.

---

##  Problem

Traditional solar quotation processes are:
- Manual process
- Not consistent among different projects
- Error-prone
- Lack of standardized data collection

This system will help in:
- Standardizing the customers' inputs
- Flexible product configurability
- Pricing logic centralization
- Automatic creation of proposals
- Efficiency

---

##  Architecture

### **Frontend**
- Built with **Next.js + TypeScript + Tailwind CSS**
- Separate interfaces for:
  - Customers (product browsing & requests)
  - Admins (management & approvals)

### **Backend**
- **Node.js + Express**
- Handles:
  - Business logic
  - Pricing engine
  - Workflow management
  - Validation

### **Database**
Relational schema including:
- Users
- Products
- Quote Requests
- Proposals
- Media Assets

### **Storage**
- Stores:
  - PDFs
  - Images
  - Attachments

### **Integration Layer**
- Excel used for **import/export of product data**
- Not used as the primary database (to ensure consistency)

---

##  Key Features

###  Product Management
- Excel-synced product system
- Admin CRUD operations
- Categorization (panels, inverters, batteries, systems)

```js
async function syncProducts(productsFromSheet) {
  for (const product of productsFromSheet) {
    await Product.upsert({
      name: product.name,
      category: product.category,
      specs: product.specs,
    });
  }
}
```

### Structured Quote Requests

Users submit detailed project data:
- Location
- Monthly consumption
- Roof area
- Budget
- Timeline
- Selected products

```js
const quoteRequestSchema = {
  location: String,
  monthlyConsumption: Number,
  roofArea: Number,
  budget: Number,
  timeline: String,
  selectedProducts: [
    {
      productId: String,
      quantity: Number
    }
  ]
};
```

### Pricing Engine
- Admin-controlled pricing
- Server-side calculations only

```js
function calculateTotal(items) {
  return items.reduce((total, item) => {
    return total + item.quantity * item.unitPrice;
  }, 0);
}
```

### Proposal Workflow

Each proposal moves through defined states:

```js
const ProposalStatus = {
  PENDING: "pending",
  APPROVED: "approved",
  REJECTED: "rejected"
};
```

Flow:
- User submits request
- Admin adds pricing & details
- Proposal enters approval stage
- Approved proposal is published

### Shareable Proposals
- Each proposal gets a unique link
- Public access for clients
- Optional PDF export

```js
import { v4 as uuidv4 } from 'uuid';
function generateProposalLink() {
  return `/proposal/${uuidv4()}`;
}
```

### 🎨 Frontend Component Example

```js
export default function ProductCard({ product }) {
  return (
    <div className="p-4 border rounded-xl hover:shadow-lg transition">
      <h2 className="text-lg font-semibold">{product.name}</h2>
      <p>{product.category}</p>
    </div>
  );
}
```

## Tech Stack

- Frontend: Next.js, React, TypeScript, Tailwind CSS
- Backend: Node.js, Express
- AI Integration: OpenAI APIs (embeddings & responses)
- Database: Firestore / relational structure
- Storage: Cloud file storage
- Tools: Excel (data sync), REST APIs

## Challenges & Solutions

### Data Consistency
Challenge: Syncing Excel with database
Solution: Excel as import/export only

### Pricing Flexibility
Challenge: Dynamic pricing without exposing logic
Solution: Server-side pricing engine

### Complex Data Relationships
Challenge: Linking products, pricing, and documents
Solution: Structured relational schema

### User Experience
Challenge: Non-technical users
Solution: Guided forms and structured inputs

### Workflow Scalability
Challenge: Managing proposal lifecycle
Solution: Status-based workflow system

## 🚀 Key Benefits

- Faster proposal generation
- Structured and consistent data
- Flexible pricing control
- Professional output (PDF + link)
- Scalable architecture

## 🔮 Future Enhancements

- AI-based system sizing recommendations
- Smart pricing suggestions
- Energy consumption prediction
- Product bundling optimization
- AI chatbot assistant

## Summary

This platform acts as a lightweight ERP system for solar companies by combining:
- Product management
- Customer interaction
- Workflow automation
- Proposal generation

into a single scalable solution.

## 📄 License
© 2026 — All rights reserved.
