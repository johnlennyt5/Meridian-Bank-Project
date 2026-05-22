┌─────────────────────────────────────────────────────┐
│  TRUSTED EXTERNAL POLICY SOURCES                    │
│  • CMS reimbursement guidance (claims)              │
│  • CFPB Fair Lending guidance (loans)               │
└──────────────────┬──────────────────────────────────┘
                   │ MCP protocol (outbound only)
                   │ — no PHI/PII leaves the boundary
                   ▼
┌─────────────────────────────────────────────────────┐
│  COMPLIANCE BOUNDARY (Meridian + Cascade)           │
│                                                     │
│  ClaimsAgent  ──── MCP tool ──→ CMS_Policy_Lookup   │
│  LoanAgent    ──── MCP tool ──→ CFPB_Policy_Lookup  │
│                                                     │
│  Internal data NEVER exposed outbound               │
│  Decisions grounded in citable external sources     │
└─────────────────────────────────────────────────────┘