# Integration Guide

Step-by-step guide to integrate Fog Smoke with real payment systems and POS software.

---

## 🔌 Integration Architecture

```
┌─────────────────┐
│  Customer App   │
│   (Frontend)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Backend API   │
│  (Your Server)  │
└────┬────┬───┬───┘
     │    │   │
     ▼    ▼   ▼
  ┌────┐┌───┐┌────┐
  │Plaid││Dwolla││POS│
  └────┘└───┘└────┘
```

---

## 1️⃣ Plaid Integration (Bank Linking)

### Setup

```bash
npm install plaid
```

### Backend API (Node.js/Express)

```javascript
const plaid = require('plaid');

const client = new plaid.PlaidApi(
  new plaid.Configuration({
    basePath: plaid.PlaidEnvironments.production,
    baseOptions: {
      headers: {
        'PLAID-CLIENT-ID': process.env.PLAID_CLIENT_ID,
        'PLAID-SECRET': process.env.PLAID_SECRET,
      },
    },
  })
);

// Generate Link Token
app.post('/api/plaid/create-link-token', async (req, res) => {
  const response = await client.linkTokenCreate({
    user: { client_user_id: req.body.userId },
    client_name: 'Fog Smoke',
    products: ['auth'],
    country_codes: ['US'],
    language: 'en',
  });
  
  res.json({ link_token: response.data.link_token });
});

// Exchange Public Token
app.post('/api/plaid/exchange-token', async (req, res) => {
  const response = await client.itemPublicTokenExchange({
    public_token: req.body.public_token,
  });
  
  // Save access_token to user's account
  await db.updateUser(req.body.userId, {
    plaidAccessToken: response.data.access_token,
    bankLinked: true
  });
  
  res.json({ success: true });
});

// Get Account Details
app.get('/api/plaid/accounts', async (req, res) => {
  const response = await client.accountsGet({
    access_token: req.user.plaidAccessToken,
  });
  
  res.json(response.data.accounts);
});
```

### Frontend Update (index.html)

Replace the demo `handleBankLink` function:

```javascript
async function handleBankLink(bankName) {
  if (!appState.currentUser) return;

  // Get Link token from backend
  const tokenResponse = await fetch('/api/plaid/create-link-token', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ userId: appState.currentUser.id })
  });
  const { link_token } = await tokenResponse.json();

  // Open Plaid Link
  const handler = Plaid.create({
    token: link_token,
    onSuccess: async (public_token, metadata) => {
      // Show loading
      showLoading('Connecting your bank...');
      
      // Exchange token
      await fetch('/api/plaid/exchange-token', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          userId: appState.currentUser.id,
          public_token
        })
      });
      
      // Update local state
      appState.currentUser.bankLinked = true;
      appState.currentUser.points += 50;
      saveUser(appState.currentUser);
      
      hideLoading();
      navigate('rewards');
    },
    onExit: (err, metadata) => {
      if (err) console.error(err);
    }
  });
  
  handler.open();
}
```

Add Plaid SDK to `<head>`:
```html
<script src="https://cdn.plaid.com/link/v2/stable/link-initialize.js"></script>
```

---

## 2️⃣ Dwolla Integration (ACH Payments)

### Setup

```bash
npm install dwolla-v2
```

### Backend API

```javascript
const dwolla = require('dwolla-v2');

const client = new dwolla.Client({
  environment: 'production',
  key: process.env.DWOLLA_KEY,
  secret: process.env.DWOLLA_SECRET,
});

// Create Customer
app.post('/api/dwolla/create-customer', async (req, res) => {
  const response = await client.post('customers', {
    firstName: req.body.firstName,
    lastName: req.body.lastName,
    email: req.body.email,
    type: 'receive-only', // or 'personal' for verified
  });
  
  const customerUrl = response.headers.get('location');
  
  await db.updateUser(req.body.userId, {
    dwollaCustomerUrl: customerUrl
  });
  
  res.json({ customerUrl });
});

// Add Funding Source (from Plaid)
app.post('/api/dwolla/add-funding-source', async (req, res) => {
  // Get Plaid processor token
  const processorTokenResponse = await plaidClient.processorTokenCreate({
    access_token: req.user.plaidAccessToken,
    account_id: req.body.accountId,
    processor: 'dwolla',
  });
  
  const processorToken = processorTokenResponse.data.processor_token;
  
  // Add to Dwolla
  const response = await client.post(
    `${req.user.dwollaCustomerUrl}/funding-sources`,
    {
      plaidToken: processorToken,
      name: req.body.bankName,
    }
  );
  
  const fundingSourceUrl = response.headers.get('location');
  
  await db.updateUser(req.user.id, {
    dwollaFundingSource: fundingSourceUrl
  });
  
  res.json({ success: true });
});

// Process Payment
app.post('/api/payment/process', async (req, res) => {
  const { amount, cartItems } = req.body;
  
  // Create transfer
  const transfer = await client.post('transfers', {
    _links: {
      source: {
        href: req.user.dwollaFundingSource // Customer's bank
      },
      destination: {
        href: process.env.MERCHANT_FUNDING_SOURCE // Your account
      },
    },
    amount: {
      currency: 'USD',
      value: amount.toFixed(2),
    },
  });
  
  const transferUrl = transfer.headers.get('location');
  
  // Save transaction
  const transaction = await db.createTransaction({
    userId: req.user.id,
    amount,
    items: cartItems,
    dwollaTransferUrl: transferUrl,
    status: 'pending',
  });
  
  // Award points (2x if bank linked)
  const points = cartItems.length * 10 * 2; // 2x multiplier
  await db.updateUserPoints(req.user.id, points);
  
  res.json({ 
    success: true,
    transactionId: transaction.id,
    pointsEarned: points
  });
});

// Webhook handler (for payment status updates)
app.post('/api/dwolla/webhook', async (req, res) => {
  const event = req.body;
  
  if (event.topic === 'transfer_completed') {
    await db.updateTransaction(event.resourceId, {
      status: 'completed'
    });
  } else if (event.topic === 'transfer_failed') {
    await db.updateTransaction(event.resourceId, {
      status: 'failed'
    });
  }
  
  res.sendStatus(200);
});
```

### Frontend Update

```javascript
async function handleCheckout() {
  if (!appState.currentUser) {
    navigate('signup');
    return;
  }

  const total = calculateTotal() * 1.0825; // Add tax
  
  if (appState.currentUser.bankLinked) {
    // ACH Payment
    showLoading('Processing payment...');
    
    const response = await fetch('/api/payment/process', {
      method: 'POST',
      headers: { 
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${appState.currentUser.token}`
      },
      body: JSON.stringify({
        amount: total,
        cartItems: appState.cart
      })
    });
    
    const data = await response.json();
    
    if (data.success) {
      // Update points locally
      appState.currentUser.points += data.pointsEarned;
      saveUser(appState.currentUser);
      
      // Clear cart
      appState.cart = [];
      
      hideLoading();
      navigate('rewards');
      
      alert(`Success! You earned ${data.pointsEarned} points (2x bonus applied)`);
    }
  } else {
    // Card payment (fallback)
    processCardPayment();
  }
}
```

---

## 3️⃣ POS Integration

### API Endpoints

```javascript
// Customer Lookup
app.get('/api/pos/customer', async (req, res) => {
  const customer = await db.findCustomerByPhone(req.query.phone);
  
  res.json({
    id: customer.id,
    name: customer.name,
    points: customer.points,
    bankLinked: customer.bankLinked,
    tier: customer.tier
  });
});

// Create Transaction
app.post('/api/pos/transaction', async (req, res) => {
  const { customerId, items, paymentMethod } = req.body;
  
  const subtotal = items.reduce((sum, item) => sum + item.price * item.quantity, 0);
  const tax = subtotal * 0.0825;
  const total = subtotal + tax;
  
  const customer = await db.findCustomer(customerId);
  const multiplier = customer.bankLinked ? 2 : 1;
  const pointsEarned = items.length * 10 * multiplier;
  
  const transaction = await db.createTransaction({
    customerId,
    items,
    subtotal,
    tax,
    total,
    paymentMethod,
    pointsEarned
  });
  
  // Update customer points
  await db.updateUserPoints(customerId, pointsEarned);
  
  res.json({
    transactionId: transaction.id,
    pointsEarned,
    newPointsBalance: customer.points + pointsEarned
  });
});

// Sync Cart
app.post('/api/pos/sync-cart', async (req, res) => {
  const { sessionId, cart } = req.body;
  
  await redis.set(`cart:${sessionId}`, JSON.stringify(cart), 'EX', 3600);
  
  res.json({ success: true });
});
```

### POS Display Update (pos.html)

```javascript
async function lookupCustomer() {
  const phone = document.getElementById('phoneInput').value.trim();
  
  if (phone) {
    const response = await fetch(`/api/pos/customer?phone=${encodeURIComponent(phone)}`);
    const customer = await response.json();
    
    if (customer) {
      // Display customer info
      document.getElementById('customerInfo').innerHTML = `
        <div class="customer-found">
          <strong>${customer.name}</strong>
          <div>${customer.points} points available</div>
          ${customer.bankLinked ? '<span class="badge-success">2x Rewards Active</span>' : ''}
        </div>
      `;
      
      // Store for checkout
      currentCustomer = customer;
    } else {
      alert('Customer not found. They can sign up at allpuffs.com');
    }
  }
}

async function processCheckout() {
  if (!currentCustomer) {
    alert('Please look up customer first');
    return;
  }
  
  showLoading('Processing...');
  
  const response = await fetch('/api/pos/transaction', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      customerId: currentCustomer.id,
      items: cart,
      paymentMethod: selectedPayment
    })
  });
  
  const data = await response.json();
  
  hideLoading();
  showSuccess(`
    Transaction Complete!
    Points Earned: ${data.pointsEarned}
    New Balance: ${data.newPointsBalance} points
  `);
  
  // Reset for next customer
  setTimeout(() => {
    cart = [];
    currentCustomer = null;
    render();
  }, 3000);
}
```

---

## 4️⃣ Database Schema

### PostgreSQL Example

```sql
-- Users/Customers
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  phone VARCHAR(20) UNIQUE,
  email VARCHAR(255),
  points INTEGER DEFAULT 0,
  entries INTEGER DEFAULT 0,
  bank_linked BOOLEAN DEFAULT FALSE,
  plaid_access_token TEXT,
  dwolla_customer_url TEXT,
  dwolla_funding_source TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Transactions
CREATE TABLE transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  amount DECIMAL(10, 2) NOT NULL,
  tax DECIMAL(10, 2),
  total DECIMAL(10, 2) NOT NULL,
  payment_method VARCHAR(50),
  dwolla_transfer_url TEXT,
  status VARCHAR(50) DEFAULT 'pending',
  points_earned INTEGER,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Transaction Items
CREATE TABLE transaction_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  transaction_id UUID REFERENCES transactions(id),
  product_id VARCHAR(50),
  product_name VARCHAR(255),
  quantity INTEGER,
  price DECIMAL(10, 2)
);

-- Products
CREATE TABLE products (
  id VARCHAR(50) PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  category VARCHAR(100),
  flavor VARCHAR(255),
  price DECIMAL(10, 2) NOT NULL,
  puffs VARCHAR(50),
  emoji VARCHAR(10),
  featured BOOLEAN DEFAULT FALSE,
  active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_users_phone ON users(phone);
CREATE INDEX idx_transactions_user ON transactions(user_id);
CREATE INDEX idx_transactions_created ON transactions(created_at);
```

---

## 5️⃣ Environment Variables

Create `.env` file:

```bash
# Plaid
PLAID_CLIENT_ID=your_plaid_client_id
PLAID_SECRET=your_plaid_secret
PLAID_ENV=production

# Dwolla
DWOLLA_KEY=your_dwolla_key
DWOLLA_SECRET=your_dwolla_secret
DWOLLA_ENV=production
MERCHANT_FUNDING_SOURCE=https://api.dwolla.com/funding-sources/xxx

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/allpuffs

# App
JWT_SECRET=your_jwt_secret
API_PORT=3000
FRONTEND_URL=https://allpuffs.com
```

---

## 6️⃣ Testing

### Test Mode Setup

Use Plaid & Dwolla sandbox environments:

```javascript
// Plaid Sandbox
const plaidEnv = process.env.NODE_ENV === 'production' 
  ? plaid.PlaidEnvironments.production 
  : plaid.PlaidEnvironments.sandbox;

// Dwolla Sandbox
const dwollaEnv = process.env.NODE_ENV === 'production'
  ? 'production'
  : 'sandbox';
```

### Test Bank Accounts

Plaid provides test credentials:
- Username: `user_good`
- Password: `pass_good`
- Bank: Any bank in the list

---

## 7️⃣ Deployment Checklist

- [ ] Set up production databases
- [ ] Configure Plaid production keys
- [ ] Configure Dwolla production keys
- [ ] Set up SSL certificates
- [ ] Configure domain DNS
- [ ] Set up CDN for static assets
- [ ] Configure webhook endpoints
- [ ] Set up monitoring/logging
- [ ] Test end-to-end payment flow
- [ ] Load test API endpoints
- [ ] Review security (rate limiting, auth)
- [ ] Set up backup system
- [ ] Configure email notifications
- [ ] Legal review (terms, privacy)

---

## 📞 Support Resources

- **Plaid:** https://plaid.com/docs/
- **Dwolla:** https://developers.dwolla.com/
- **POS Integration:** Contact your POS vendor

---

## ⚠️ Important Notes

1. **PCI Compliance:** Not required for ACH-only (no card data)
2. **KYC:** Dwolla requires identity verification for certain account types
3. **ACH Timing:** 3-5 business days for settlement
4. **Webhook Security:** Verify webhook signatures
5. **Error Handling:** Implement retry logic for failed payments
6. **Rate Limiting:** Protect API endpoints from abuse

---

**Ready to integrate? Start with Plaid sandbox and test the full flow!**
