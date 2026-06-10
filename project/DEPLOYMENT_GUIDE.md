# DotMandala – Complete Deployment Guide

## What You Have
A single-file e-commerce website (`index.html`) with:
- Full product gallery with your mandala artwork
- Product detail modals with size selection + add to cart
- Shopping cart drawer
- Sign In / Sign Up auth forms
- Checkout flow with animated card preview
- Newsletter signup, testimonials, footer

---

## Option A: Deploy FREE in 5 Minutes (Recommended for Beginners)

### Step 1 — Create a Netlify Account
1. Go to https://netlify.com
2. Click "Sign up" → sign in with GitHub or email
3. Verify your email

### Step 2 — Deploy by Drag & Drop
1. From the Netlify dashboard, scroll down to see the deploy box that says **"Drag and drop your site folder here"**
2. Open your file explorer / Finder
3. Drag the entire `mandala-store` folder (containing `index.html`) into that box
4. Wait ~10 seconds
5. Netlify gives you a live URL like `https://quirky-mandala-abc123.netlify.app` ✓

### Step 3 — Get a Custom Domain (Optional, ~₹800/yr)
1. In Netlify dashboard → **Domain Settings** → **Add custom domain**
2. Type your domain e.g. `dotmandala.in`
3. Buy the domain at GoDaddy, Namecheap, or Google Domains
4. Point its DNS to Netlify (Netlify shows exact instructions)
5. Netlify auto-adds FREE HTTPS/SSL certificate

---

## Option B: GitHub + Netlify (Best Practice)

### Step 1 — Install Git
- Windows: Download from https://git-scm.com
- Mac: Open Terminal → type `git --version` → it installs automatically

### Step 2 — Create GitHub Account
1. Go to https://github.com → Sign up (free)

### Step 3 — Create a Repository
1. Click the **+** icon → **New repository**
2. Name it: `dotmandala-website`
3. Set to **Public**
4. Click **Create repository**

### Step 4 — Upload Your Code
```bash
# Open Terminal / Command Prompt in your project folder
cd path/to/mandala-store

git init
git add .
git commit -m "Initial DotMandala website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/dotmandala-website.git
git push -u origin main
```

### Step 5 — Connect to Netlify
1. Go to https://netlify.com → **New site from Git**
2. Choose **GitHub** → select your `dotmandala-website` repo
3. Build settings: leave blank (it's pure HTML)
4. Click **Deploy site**
5. ✓ Live in 30 seconds. Every future `git push` auto-deploys.

---

## Option C: Vercel (Equally Good, Very Fast)

1. Go to https://vercel.com → Sign up with GitHub
2. Click **New Project** → Import your GitHub repo
3. Click **Deploy** — done
4. Auto-deploys on every push

---

## Option D: Traditional Web Hosting (cPanel / Hostinger)

### Good for: shared hosting plans you already have

1. Log into your hosting control panel (cPanel)
2. Open **File Manager**
3. Navigate to `public_html` folder
4. Upload `index.html` (and any images)
5. Your site is live at your domain

**Recommended Indian Hosts:**
- Hostinger India (~₹99/mo) – https://hostinger.in
- BigRock – https://bigrock.in
- Bluehost India – https://bluehost.in

---

## Adding Real Payments (Razorpay — Best for India)

### Step 1 — Create Razorpay Account
1. Go to https://razorpay.com → Sign up
2. Complete KYC (business/personal PAN + bank details)
3. Get approved (1–3 business days)

### Step 2 — Get API Keys
1. Razorpay Dashboard → **Settings** → **API Keys**
2. Copy your **Key ID** (starts with `rzp_test_` for testing)

### Step 3 — Add Razorpay to Your Website
Add this inside your `<head>` tag:
```html
<script src="https://checkout.razorpay.com/v1/checkout.js"></script>
```

Replace the "Pay" button's onclick with:
```javascript
function handleRazorpayPayment(totalAmount) {
  var options = {
    key: "rzp_test_YOUR_KEY_HERE",  // Replace with your Key ID
    amount: totalAmount * 100,       // Amount in paise
    currency: "INR",
    name: "DotMandala",
    description: "Handcrafted Mandala Art",
    image: "https://yoursite.com/logo.png",
    handler: function(response) {
      // Payment successful
      alert("Payment successful! ID: " + response.razorpay_payment_id);
    },
    prefill: {
      name: "Customer Name",
      email: "customer@email.com",
      contact: "9876543210"
    },
    theme: { color: "#C9A84C" }
  };
  var rzp = new Razorpay(options);
  rzp.open();
}
```

### Step 4 — Test Mode → Live Mode
- Use `rzp_test_` key while testing
- When ready to go live, switch to `rzp_live_` key

---

## Adding Real Authentication (Supabase — Free)

### Step 1 — Create Supabase Project
1. Go to https://supabase.com → Sign up (free)
2. Create new project → name it `dotmandala`
3. Save the **Project URL** and **anon public key**

### Step 2 — Add to Your HTML
```html
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
  const supabase = window.supabase.createClient(
    'https://YOUR_PROJECT_ID.supabase.co',
    'YOUR_ANON_KEY'
  );

  // Sign Up
  async function signUp(email, password) {
    const { data, error } = await supabase.auth.signUp({ email, password });
    if (error) alert(error.message);
    else alert('Check your email to confirm!');
  }

  // Sign In
  async function signIn(email, password) {
    const { data, error } = await supabase.auth.signInWithPassword({ email, password });
    if (error) alert(error.message);
    else alert('Welcome back!');
  }
</script>
```

---

## Adding Order Database (Supabase, continued)

### Step 1 — Create Orders Table
In Supabase Dashboard → **SQL Editor**, run:
```sql
create table orders (
  id uuid default gen_random_uuid() primary key,
  user_email text,
  items jsonb,
  total integer,
  shipping_address jsonb,
  status text default 'pending',
  created_at timestamp default now()
);
```

### Step 2 — Save Orders on Checkout
```javascript
async function saveOrder(cartItems, total, address) {
  const { data, error } = await supabase
    .from('orders')
    .insert([{
      user_email: 'customer@email.com',
      items: cartItems,
      total: total,
      shipping_address: address,
      status: 'confirmed'
    }]);
  if (!error) console.log('Order saved!', data);
}
```

---

## Adding Real Product Images

Replace the placeholder `img` URLs in the products array with your actual artwork:

```javascript
// Option 1: Upload images to a free CDN like Cloudinary
// 1. Sign up at cloudinary.com (free)
// 2. Upload your mandala images
// 3. Copy the CDN URL e.g.:
img: 'https://res.cloudinary.com/dotmandala/image/upload/v1234/deer-at-dusk.jpg'

// Option 2: Store images next to index.html
img: './images/deer-at-dusk.jpg'
// Then create an /images folder and put your photos there
```

---

## WhatsApp Order Integration (Quick & Easy)

Add this button anywhere on your site:
```html
<a href="https://wa.me/91XXXXXXXXXX?text=Hi! I'd like to order a mandala painting."
   style="...your styles..."
   target="_blank">
  Order via WhatsApp
</a>
```

---

## Sending Order Confirmation Emails (EmailJS — Free)

1. Sign up at https://emailjs.com (free: 200 emails/month)
2. Connect Gmail or your email
3. Create an email template
4. Add to your HTML:
```html
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
<script>
  emailjs.init("YOUR_PUBLIC_KEY");

  function sendConfirmation(customerEmail, orderDetails) {
    emailjs.send("service_id", "template_id", {
      to_email: customerEmail,
      order_details: orderDetails
    });
  }
</script>
```

---

## Checklist Before Going Live

- [ ] Replace placeholder images with your real artwork photos
- [ ] Update product names, descriptions, and prices
- [ ] Set up Razorpay with real bank account
- [ ] Configure Supabase auth and orders table
- [ ] Add your phone number to WhatsApp button
- [ ] Register a domain (e.g., dotmandala.in)
- [ ] Test all flows: add to cart → checkout → payment
- [ ] Add Google Analytics: https://analytics.google.com (free)
- [ ] Test on mobile phone

---

## Recommended Tech Stack Summary

| Need | Tool | Cost |
|------|------|------|
| Hosting | Netlify or Vercel | Free |
| Domain | Namecheap / GoDaddy | ~₹800/yr |
| Payments | Razorpay | 2% per transaction |
| Auth + DB | Supabase | Free up to 50k requests |
| Email | EmailJS | Free up to 200/month |
| Images CDN | Cloudinary | Free up to 25GB |
| Analytics | Google Analytics | Free |

---

## Need Help?
- Netlify Docs: https://docs.netlify.com
- Razorpay Docs: https://razorpay.com/docs
- Supabase Docs: https://supabase.com/docs
- EmailJS Docs: https://www.emailjs.com/docs
