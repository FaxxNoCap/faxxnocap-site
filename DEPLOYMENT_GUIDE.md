# Zero-Cost Deployment Guide for Faxxnocap.com

Follow these exact steps to launch **Faxxnocap.com** live on the internet for **$0/month**, keeping your entire $250.00 CAD capital safe in your bank.

---

## Step 1: Push Code to GitHub (Free)
1. Go to [GitHub.com](https://github.com) and sign in (or create a free account).
2. Create a new public or private repository named `faxxnocap-site`.
3. Push the site files (`index.html`, `finance/index.html`) to your repository.

---

## Step 2: Deploy to Vercel (Free Hosting)
1. Go to [Vercel.com](https://vercel.com) and sign up with your GitHub account ($0 tier).
2. Click **"Add New Project"** and select `faxxnocap-site` from your GitHub repos.
3. Leave all default settings as-is and click **"Deploy"**.
4. Within 30 seconds, Vercel will give you a live URL like `faxxnocap-site.vercel.app`.

---

## Step 3: Connect Domain on Spaceship.com
1. Log into your account on [Spaceship.com](https://spaceship.com).
2. Go to your **Domain List** and select **Faxxnocap.com**.
3. Open **DNS / Nameservers Settings**.
4. Add the following records:
   - **A Record**:
     - Name: `@`
     - Value: `76.76.21.21` (Vercel IP)
   - **CNAME Record**:
     - Name: `www`
     - Value: `cname.vercel-dns.com`
5. Go back to Vercel project settings -> **Domains** -> Add `faxxnocap.com` and `www.faxxnocap.com`.

Vercel will automatically generate a free SSL certificate (HTTPS / secure padlock) for your domain within 15–30 minutes!

---

## Step 4: Add Affiliate Tracking Links
Once approved for Canadian affiliate networks:
- **Wealthsimple**: Replace `#` in Wealthsimple buttons with your custom referral/affiliate URL.
- **Questrade**: Replace `#` in Questrade buttons with your custom affiliate link.

---

## Step 5: Setup Google Analytics & Search Console
1. **Google Search Console**: Go to the Search Console, add your domain (`Faxxnocap.com`), and follow the DNS verification steps using the TXT record they provide (add this TXT record to your Spaceship.com DNS).
2. **Google Analytics**: Set up a free GA4 account, get your Measurement ID, and insert the tracking code snippet into the `<head>` of your `index.html` and other pages.
