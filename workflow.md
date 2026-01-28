# Evolf CRM Workflow

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│   INBOUND (they contact us)              OUTBOUND (we contact them)          │
│              │                                      │                        │
│              ▼                                      ▼                        │
│   ┌─────────────────────────┐        ┌─────────────────────────┐             │
│   │      NEW OPPORTUNITY    │        │          LEAD           │             │
│   ├─────────────────────────┤        ├─────────────────────────┤             │
│   │ CRM → Pipeline → Create │        │ CRM → Leads → Create    │             │
│   ├─────────────────────────┤        ├─────────────────────────┤             │
│   │ • Name: [Company]-[Need]│        │ • Name                  │             │
│   │ • Customer (create new  │        │ • Company               │             │
│   │   or select existing)   │        │ • Email / Phone         │             │
│   │ • Email / Phone         │        │ • Tags: Campaign name   │             │
│   │ • Tags: Inbound         │        │ • Schedule: Call/Email  │             │
│   │ • Notes: what they need │        │                         │             │
│   └───────────┬─────────────┘        └───────────┬─────────────┘             │
│               │                                  │                           │
│               │ Qualify                          │ Contact them              │
│               ▼                                  ▼                           │
│   ┌─────────────────────────┐        ┌─────────────────────────┐             │
│   │       QUALIFIED         │        │       INTERESTED        │             │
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
│   │    CREATE PRODUCT?      │                    │     LOST (from lead)    │ │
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
