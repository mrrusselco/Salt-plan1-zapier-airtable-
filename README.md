# 🍰 Salt Lagos — Order Management System (Plan 1)
### Zapier + Airtable + Custom Dashboard

> Unified order intake, unread email alerting, department routing, and real-time status tracking for Salt Lagos — a premium cake and dessert brand based in Ikoyi, Lagos.

---

## 📋 Overview

Salt Lagos receives orders across five channels: Shopify, Gmail, phone, WhatsApp, and social media (Instagram/Facebook). Without a central system, email orders go unread, social DMs are missed, and departments have no visibility into production status.

**Plan 1** solves this using:
- **Zapier** as the automation backbone
- **Airtable** as the central order database
- **A custom React dashboard** for real-time order and department tracking

---

## 📁 Repository Structure

```
salt-order-system-plan1/
├── dashboard/
│   └── sweetorder-dashboard.jsx     # Main React dashboard component
├── docs/
│   └── salt-plan1-zapier-airtable.html  # Full system overview document
├── zapier/
│   └── zap-configs.md               # Zapier workflow setup instructions
├── airtable/
│   └── schema.md                    # Airtable base structure and field definitions
└── README.md
```

---

## ⚙️ Tech Stack

| Layer | Tool |
|---|---|
| Automation | [Zapier](https://zapier.com) (Starter plan recommended) |
| Database | [Airtable](https://airtable.com) (Free or Plus plan) |
| Dashboard | React (JSX) |
| Email | Gmail (info@saltlagos.com, events@saltlagos.com) |
| E-commerce | Shopify (existing store) |
| Messaging | WhatsApp Business API |
| Social | Meta Business Suite (Instagram + Facebook) |

---

## 🔌 Order Channels

| Channel | How It Enters | Auto-Response |
|---|---|---|
| 🛒 Shopify | Webhook → Zapier → Airtable | Native Shopify confirmation |
| ✉️ Gmail | Label filter → Zapier → Airtable + WhatsApp alert | Auto-reply acknowledging receipt |
| ☎️ Phone | Manual entry via dashboard form | Staff sends WhatsApp/email manually |
| 💬 WhatsApp | WhatsApp Business API → Airtable | Auto-redirect to website/email |
| 📱 Instagram/Facebook | Meta Business Suite → Zapier → Airtable enquiry ticket | Auto-DM redirect to saltlagos.com |

---

## 🚨 Unread Email Alert System

One of the core features. Here's how it works:

1. Customer sends order email to `info@saltlagos.com` or `events@saltlagos.com`
2. Gmail label filter (`Salt-Orders` / `Salt-Events`) tags the email
3. Zapier picks it up within **1–2 minutes** (paid plan) and creates an Airtable record
4. Dashboard displays a **red unread badge** with the customer's name
5. A **WhatsApp alert** fires to the Sales/Admin team group immediately
6. An **auto-reply** is sent to the customer acknowledging receipt
7. The email remains flagged until a team member clicks **"Mark as Read"** on the dashboard

---

## 📊 Order Status Pipeline

```
New → Confirmed → In Production → Out for Delivery → Completed
```

Each stage triggers department notifications and updates department badges (Sales / Kitchen / Delivery) on the dashboard.

---

## 🏗️ Setup Instructions

### Prerequisites
- Zapier account (Starter plan — $20/mo recommended for 1–2 min trigger speed)
- Airtable account (Free plan works; Plus for more records)
- Gmail labels configured on Salt inboxes
- WhatsApp Business API access
- Meta Business Suite admin access
- Node.js 18+ (for running the React dashboard)

### 1. Airtable — Create the Orders Base

Create a new Airtable base called `Salt Orders` with the following fields:

| Field | Type | Notes |
|---|---|---|
| Order ID | Auto-number | Auto-generated |
| Customer Name | Single line text | |
| Email | Email | |
| Phone | Phone number | |
| Item | Single line text | |
| Notes | Long text | Flavour, design, allergens |
| Channel | Single select | Shopify, Gmail, Phone, WhatsApp, Social |
| Order Date | Date | |
| Delivery Date | Date | |
| Total (₦) | Currency | |
| Status | Single select | New, Confirmed, In Production, Out for Delivery, Completed |
| Email Read | Checkbox | For Gmail orders |
| Email Read At | Date/time | |
| Sales Status | Single select | Pending, In Progress, Done |
| Kitchen Status | Single select | Pending, In Progress, Done |
| Delivery Status | Single select | Pending, In Progress, Done |

### 2. Gmail — Set Up Label Filters

In Gmail → Settings → Filters → Create new filter:

- **Filter 1:** Apply label `Salt-Orders` to emails matching keywords: `order`, `cake`, `delivery`, `cupcake`, `pastry`
- **Filter 2:** Apply label `Salt-Events` to emails sent to `events@saltlagos.com`

### 3. Zapier — Build the Workflows

**Zap 1: Gmail → Airtable + WhatsApp Alert**
```
Trigger:  Gmail — New Email (label: Salt-Orders)
Action 1: Airtable — Create Record (Orders base)
Action 2: WhatsApp Business — Send Message to admin group
Action 3: Gmail — Send Auto-Reply to customer
```

**Zap 2: Shopify → Airtable**
```
Trigger:  Shopify — New Order
Action 1: Airtable — Create Record (Orders base)
          Channel = "Shopify", Email Read = true
```

**Zap 3: Meta Business Suite → Airtable (Social Enquiries)**
```
Trigger:  Meta Business Suite — New Direct Message
Action 1: Airtable — Create Record (Channel = "Social", Status = "Enquiry")
Action 2: Meta Business Suite — Send Reply
          "Hi! Salt Lagos doesn't accept orders via DM.
           Please visit saltlagos.com or email info@saltlagos.com 🍰"
```

### 4. Dashboard — Local Development

```bash
# Clone the repo
git clone https://github.com/your-org/salt-order-system-plan1.git
cd salt-order-system-plan1

# Install dependencies
npm install

# Start the development server
npm run dev
```

The dashboard (`sweetorder-dashboard.jsx`) uses React with no external UI library dependencies. Connect it to your Airtable base via the [Airtable API](https://airtable.com/developers/web/api/introduction) by adding your base ID and API key to a `.env` file:

```env
VITE_AIRTABLE_BASE_ID=your_base_id_here
VITE_AIRTABLE_API_KEY=your_api_key_here
```

> ⚠️ Never commit your `.env` file. Add it to `.gitignore`.

---

## 📱 Social Media — Auto-Reply Setup

In **Meta Business Suite → Inbox → Automations → Instant Reply**, set the following message for Instagram and Facebook DMs:

```
Hi! 🍰 Salt Lagos doesn't accept orders via DM.
To place your order, please visit: saltlagos.com
Or email us at: info@saltlagos.com
We look forward to serving you!
```

Zapier then logs the DM as a Social Enquiry ticket in Airtable for Sales/Admin review.

---

## 💰 Monthly Cost Estimate

| Tool | Cost |
|---|---|
| Zapier Starter | ~$20/mo |
| Airtable Free/Plus | Free–$10/mo |
| WhatsApp Business API | ~$5–10/mo |
| Meta Business Suite | Free |
| **Total** | **~$25–40/mo (~₦35,000–55,000)** |

---

## 🗺️ Implementation Timeline

| Phase | Tasks | Duration |
|---|---|---|
| 1 — Foundation | Airtable setup, Gmail labels, Shopify Zap | Days 1–4 |
| 2 — Email + Social | Gmail Zap, Meta auto-reply, social logging | Days 5–10 |
| 3 — Dashboard | Deploy dashboard, connect to Airtable, train staff | Days 11–16 |
| 4 — Go Live | Parallel run, feedback, disable manual processes | Days 17–21 |

---

## 📌 Business Context

- **Company:** Salt Lagos
- **Location:** 1B Namtl Waterplace, off 2nd Street, Osborne Foreshore Estate 1, Ikoyi, Lagos
- **Hours:** Monday–Saturday, 10am–5pm
- **Lead Time:** 48 hours minimum (96 hours for wedding cakes)
- **Delivery:** Limited zones within Lagos (Island + select Mainland areas)
- **Website:** [saltlagos.com](https://saltlagos.com)
- **Contact:** info@saltlagos.com · events@saltlagos.com

---

## 🔗 Related

- [Plan 2 — Shopify + CRM (HubSpot/Zoho)](../salt-order-system-plan2/) — a more integrated approach with full CRM, customer profiles, and marketing automation. Recommended migration path after 6–12 months on Plan 1.

---

## 📄 License

Internal use only. © Salt Lagos 2026. All rights reserved.
