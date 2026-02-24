# Evolf CRM Workflow

## Legend
- 🤖 = **Automated** (n8n workflow does this)
- 👤 = **Manual** (you do this)

---

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│   INBOUND (they contact us)         OUTBOUND (we contact them)               │
│              │                                      │                        │
│              ▼                                      ▼                        │
│   ┌─────────────────────────┐        ┌─────────────────────────┐             │
│   │  👤 NEW OPPORTUNITY     │        │  🤖 LEAD (auto-created) │             │
│   ├─────────────────────────┤        ├─────────────────────────┤             │
│   │ CRM → Pipeline → Create │        │ n8n finds businesses    │             │
│   ├─────────────────────────┤        │ via Google Maps and     │             │
│   │ • Name: [Company]-[Need]│        │ creates lead in Odoo    │             │
│   │ • Customer (create new  │        ├─────────────────────────┤             │
│   │   or select existing)   │        │ • Company name          │             │
│   │ • Email / Phone         │        │ • Address / Phone       │             │
│   │ • Tags: Inbound         │        │ • Website               │             │
│   │ • Notes: what they need │        │ • AI enrichment data    │             │
│   └───────────┬─────────────┘        └───────────┬─────────────┘             │
│               │                                  │                           │
│               │                                  ▼                           │
│               │                      ┌─────────────────────────┐             │
│               │                      │  🤖 MARKETING CAMPAIGN  │             │
│               │                      ├─────────────────────────┤             │
│               │                      │ Auto-created per lead:  │             │
│               │                      │ • 3 personalized emails │             │
│               │                      │ • Day 0: Initial        │             │
│               │                      │ • Day 5: Follow-up      │             │
│               │                      │ • Day 12: Break-up      │             │
│               │                      │ • State: DRAFT          │             │
│               │                      └───────────┬─────────────┘             │
│               │                                  │                           │
│               │                                  ▼                           │
│               │                      ┌─────────────────────────┐             │
│               │                      │  👤 REVIEW & START      │             │
│               │                      ├─────────────────────────┤             │
│               │                      │ Marketing → Campaigns   │             │
│               │                      │ • Review email content  │             │
│               │                      │ • Edit if needed        │             │
│               │                      │ • Click "Start" to send │             │
│               │                      └───────────┬─────────────┘             │
│               │                                  │                           │
│               │ Qualify                          │ They respond              │
│               ▼                                  ▼                           │
│   ┌─────────────────────────┐        ┌─────────────────────────┐             │
│   │    👤 QUALIFIED         │        │  🤖 REPLY DETECTED      │             │
│   ├─────────────────────────┤        ├─────────────────────────┤             │
│   │ Drag to "Qualified"     │        │ Auto when lead replies: │             │
│   ├─────────────────────────┤        │ • Tags lead "Replied"   │             │
│   │ • Expected Revenue      │        │ • Stops campaign        │             │
│   │ • Notes: specs/deadline │        │ • Creates "Call" task   │             │
│   └───────────┬─────────────┘        │ • Phone notification!   │             │
│               │                      └───────────┬─────────────┘             │
│               │                                  ▼                           │
│               │                      ┌─────────────────────────┐             │
│               │                      │    👤 INTERESTED        │             │
│               │                      ├─────────────────────────┤             │
│               │                      │ Lead → Convert to       │             │
│               │                      │        Opportunity      │             │
│               │                      ├─────────────────────────┤             │
│               │                      │ • Creates Contact auto  │             │
│               │                      └───────────┬─────────────┘             │
│               │◄─────────────────────────────────┘                           │
│               │                                                              │
│               ▼                                                              │
│   ┌─────────────────────────┐                    ┌─────────────────────────┐ │
│   │ 👤 CREATE PRODUCT?      │                    │  👤 LOST (from lead)    │ │
│   ├─────────────────────────┤                    ├─────────────────────────┤ │
│   │ If new service/item:    │                    │ Lead → Mark as Lost     │ │
│   │ Sales → Products →      │                    ├─────────────────────────┤ │
│   │        Create           │                    │ • Lost Reason           │ │
│   ├─────────────────────────┤                    └─────────────────────────┘ │
│   │ • Name                  │                                                │
│   │ • Type: Service         │                                                │
│   │ • Route: Make/Buy       │                                                │
│   │ • Tag: Service type     │                                                │
│   │ (Skip if product exists)│                                                │
│   └───────────┬─────────────┘                                                │
│               │                                                              │
│               │ Drawing situation?                                           │
│               ▼                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐    │
│   │                         DRAWING OPTIONS                             │    │
│   ├─────────────────────┬─────────────────────┬─────────────────────────┤    │
│   │  CUSTOMER PROVIDES  │  WE MAKE (PAID)     │  NO DRAWING (SPECS)     │    │
│   ├─────────────────────┼─────────────────────┼─────────────────────────┤    │
│   │ • Customer sends    │ • Create separate   │ • Work from specs/      │    │
│   │   drawing file      │   quotation for     │   description only      │    │
│   │ • Attach to Product │   design work       │ • Attach specs to       │    │
│   │                     │ • Quote → Won →     │   Product               │    │
│   │                     │   Deliver drawing   │                         │    │
│   │                     │ • Then continue     │                         │    │
│   │                     │   main flow         │                         │    │
│   └──────────┬──────────┴──────────┬──────────┴─────────────┬───────────┘    │
│              │                     │                        │                │
│              └─────────────────────┼────────────────────────┘                │
│                                    ▼                                         │
│       ┌────────────────────────────┴───────────────────────────┐             │
│       ▼                                                        ▼             │
│  Route: MAKE                                      Route: BUY/SUBCONTRACT     │
│       │                                                        │             │
│       │                                                        ▼             │
│       │                                ┌─────────────────────────┐           │
│       │                                │   RFQ TO SUPPLIERS      │           │
│       │                                ├─────────────────────────┤           │
│       │                                │ Purchase → RFQ → Create │           │
│       │                                ├─────────────────────────┤           │
│       │                                │ • Select suppliers by   │           │
│       │                                │   service tag           │           │
│       │                                │ • Attach drawing/specs  │           │
│       │                                │ • Send RFQ              │           │
│       │                                │ • Wait for responses    │           │
│       │                                └───────────┬─────────────┘           │
│       │                                            │                         │
│       │                                            │ Supplier quotes received│
│       │                                            ▼                         │
│       │                                ┌─────────────────────────┐           │
│       │                                │   SELECT BEST QUOTE     │           │
│       │                                ├─────────────────────────┤           │
│       │                                │ Compare supplier prices │           │
│       │                                ├─────────────────────────┤           │
│       │                                │ • DO NOT confirm PO yet │           │
│       │                                │ • Use price for your    │           │
│       │                                │   customer quote        │           │
│       │                                └───────────┬─────────────┘           │
│       │                                            │                         │
│       ▼◄───────────────────────────────────────────┘                         │
│   ┌─────────────────────────┐                                                │
│   │   QUOTE TO CUSTOMER     │                                                │
│   ├─────────────────────────┤                                                │
│   │ Opportunity → New Quote │                                                │
│   │ Quotation → Send Email  │                                                │
│   │ Drag to "Quote Sent"    │                                                │
│   ├─────────────────────────┤                                                │
│   │ • Price = supplier cost │                                                │
│   │   + your margin (if Buy)│                                                │
│   │ • Cost Price per line   │                                                │
│   │ • Schedule: Follow-up   │                                                │
│   └───────────┬─────────────┘                                                │
│               │                                                              │
│       ┌───────┴───────┐                                                      │
│       ▼               ▼                                                      │
│   ┌────────┐     ┌─────────────────────────┐                                 │
│   │  WON   │     │          LOST           │                                 │
│   ├────────┤     ├─────────────────────────┤                                 │
│   │ Drag   │     │ Opportunity →           │                                 │
│   │ to Won │     │      Mark as Lost       │                                 │
│   └───┬────┘     ├─────────────────────────┤                                 │
│       │          │ • Lost Reason           │                                 │
│       │          │ • Cancel supplier RFQ   │                                 │
│       │          └─────────────────────────┘                                 │
│       ▼                                                                      │
│   ┌─────────────────────────┐                                                │
│   │       SALE ORDER        │                                                │
│   ├─────────────────────────┤                                                │
│   │ Quotation → Confirm     │                                                │
│   ├─────────────────────────┤                                                │
│   │ • Team Members          │                                                │
│   │ • Confirm Cost Prices   │                                                │
│   └───────────┬─────────────┘                                                │
│               │                                                              │
│       ┌───────┴───────┐                                                      │
│       ▼               ▼                                                      │
│  Route: MAKE     Route: BUY/SUBCONTRACT                                      │
│       │               │                                                      │
│       │               ▼                                                      │
│       │    ┌─────────────────────────┐                                       │
│       │    │   CONFIRM SUPPLIER PO   │                                       │
│       │    ├─────────────────────────┤                                       │
│       │    │ Purchase → RFQ →        │                                       │
│       │    │   Confirm Order         │                                       │
│       │    ├─────────────────────────┤                                       │
│       │    │ • PO sent to supplier   │                                       │
│       │    └───────────┬─────────────┘                                       │
│       │                │                                                     │
│       │                ▼                                                     │
│       │    ┌─────────────────────────┐                                       │
│       │    │   RECEIVE FROM SUPPLIER │                                       │
│       │    ├─────────────────────────┤                                       │
│       │    │ Inventory → Receipts    │                                       │
│       │    │         → Validate      │                                       │
│       │    └───────────┬─────────────┘                                       │
│       │                │                                                     │
│       ▼◄───────────────┘                                                     │
│   ┌─────────────────────────┐                                                │
│   │   MANUFACTURING ORDER   │                                                │
│   ├─────────────────────────┤                                                │
│   │ Manufacturing →         │                                                │
│   │   Manufacturing Orders  │                                                │
│   │ (auto-created from SO)  │                                                │
│   │ (skip if Buy route)     │                                                │
│   └───────────┬─────────────┘                                                │
│               │                                                              │
│               │ Produce (if Make)                                            │
│               ▼                                                              │
│   ┌─────────────────────────┐                                                │
│   │       PRODUCTION        │                                                │
│   ├─────────────────────────┤                                                │
│   │ Manufacturing Order →   │                                                │
│   │   Work the order        │                                                │
│   ├─────────────────────────┤                                                │
│   │ • Log time if needed    │                                                │
│   └───────────┬─────────────┘                                                │
│               │                                                              │
│               │ Work complete                                                │
│               ▼                                                              │
│   ┌─────────────────────────┐                                                │
│   │     ATTACH PHOTOS       │                                                │
│   ├─────────────────────────┤                                                │
│   │ Sales → Products →      │                                                │
│   │   [Product] → Attach    │                                                │
│   ├─────────────────────────┤                                                │
│   │ • Photos of finished    │                                                │
│   │   product               │                                                │
│   │ • Mark MO as Done       │                                                │
│   └───────────┬─────────────┘                                                │
│               │                                                              │
│               ▼                                                              │
│   ┌─────────────────────────┐                                                │
│   │        DELIVER          │                                                │
│   ├─────────────────────────┤                                                │
│   │ Inventory → Deliveries  │                                                │
│   │         → Validate      │                                                │
│   └───────────┬─────────────┘                                                │
│               │                                                              │
│               ▼                                                              │
│   ┌─────────────────────────┐                                                │
│   │        INVOICE          │                                                │
│   ├─────────────────────────┤                                                │
│   │ Sale Order →            │                                                │
│   │   Create Invoice        │                                                │
│   │ Invoice → Send          │                                                │
│   └───────────┬─────────────┘                                                │
│               │                                                              │
│               │ Triggers TLX Survey                                          │
│               ▼                                                              │
│   ┌─────────────────────────┐                                                │
│   │          DONE           │                                                │
│   └─────────────────────────┘                                                │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Setup for suppliers:**
- `Purchase → Vendors` → Tag each with capabilities (3D Print, Laser, etc.)

**View your pipeline:** `CRM → Pipeline` (Kanban view — drag cards between stages)

---

## 🤖 Automated Lead Generation

The outbound process is automated via n8n workflow (`evolf-odoo-automation`).

**What it does automatically:**
1. Searches Google Maps for businesses by postal code + industry
2. Scrapes company websites for context
3. AI enriches lead data (industry, services, pain points)
4. Creates CRM lead in Odoo
5. Creates marketing campaign with 3 personalized emails:
   - **Day 0**: Initial outreach (mentions company name + industry)
   - **Day 5**: Case study follow-up
   - **Day 12**: Break-up email
6. Campaign created in **DRAFT** state (won't send until you approve)

**How to trigger:**
```bash
curl -X POST https://evolfn8n.skywalx.com/webhook/evolf-odoo-automation \
  -H "Content-Type: application/json" \
  -d '{"postal_code": "9000", "industry": "metal fabrication"}'
```

**Your manual steps:**
1. Go to `Marketing → Campaigns` in Odoo
2. Review the drafted emails (edit if needed)
3. Click "Start" to begin the email sequence
4. When they respond → You get notified → Convert lead to opportunity

---

## 🤖 Reply Detection & Notification

When a lead replies to a marketing email, the system automatically:

1. **Detects the reply** (Odoo tracks this in `mailing.trace`)
2. **Tags the lead** with "Replied" for easy filtering
3. **Stops the campaign** - no more follow-up emails sent to this contact
4. **Creates an urgent activity** (Call task with today's deadline)
5. **Sends you a phone notification** via Odoo mobile app

**What you see:**
- 📱 **Telegram push notification** with company name + direct Odoo link
- 📋 Activity in your CRM dashboard: "REPLY: [Company Name]"
- 💬 Chatter message on the lead with full context

**What you do:**
1. Check your phone notification or Odoo activities
2. Call the lead within 1 hour (best conversion rates)
3. Convert lead to opportunity when qualified

**Tech details:**
- Odoo automation: `Settings → Automations → "Reply Detection: Notify N8N"`
- n8n workflow: `reply-detection-handler` (webhook endpoint)
