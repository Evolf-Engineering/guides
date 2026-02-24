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
│   │    👤 QUALIFIED         │        │    👤 INTERESTED        │             │
│   ├─────────────────────────┤        ├─────────────────────────┤             │
│   │ Drag to "Qualified"     │        │ Lead → Convert to       │             │
│   ├─────────────────────────┤        │        Opportunity      │             │
│   │ • Expected Revenue      │        ├─────────────────────────┤             │
│   │ • Notes: specs/deadline │        │ • Creates Contact auto  │             │
│   └───────────┬─────────────┘        └───────────┬─────────────┘             │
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
4. When they respond → Convert lead to opportunity
