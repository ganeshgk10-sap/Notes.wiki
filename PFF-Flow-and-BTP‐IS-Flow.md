┌──────────────────────────────────────────────────────────────┐
│ SAP S/4HANA                                                 │
│ User or background process creates / changes a PFF document │
└──────────────────────────────┬───────────────────────────────┘
                               │ Publish business or data event
                               ▼
┌──────────────────────────────────────────────────────────────┐
│ SAP Event Mesh                                               │
│ Topic → PFF Queue                                            │
└──────────────────────────────┬───────────────────────────────┘
                               │ AMQP
                               ▼
┌──────────────────────────────────────────────────────────────┐
│ SAP BTP Integration Suite                                    │
│ Generic Routing iFlow                                        │
│ • Validate event                                             │
│ • Read scenario / NextStep                                   │
│ • Route to business iFlow                                    │
└──────────────────────────────┬───────────────────────────────┘
                               ▼
┌──────────────────────────────────────────────────────────────┐
│ PFF Business iFlow                                           │
│ FOC PO / F-STO / SubK STO / AIC STO / SO / OBD / IBD / GR  │
│ • Enrich                                                     │
│ • Map                                                        │
│ • Transform                                                  │
│ • Call SAP API                                               │
└──────────────────────────────┬───────────────────────────────┘
                               │ SOAP / OData
                               ▼
┌──────────────────────────────────────────────────────────────┐
│ SAP S/4HANA API                                              │
│ Create, read, update, or post the required document          │
└──────────────────────┬───────────────────────┬───────────────┘
                       │ Success               │ Error
                       ▼                       ▼
          ┌──────────────────────┐  ┌─────────────────────────┐
          │ Update document and  │  │ Exception handling      │
          │ PFF status tables    │  │ Retry / reprocessing    │
          └───────────┬──────────┘  │ Notification / DLQ      │
                      │             └────────────┬────────────┘
                      ▼                          │
          ┌──────────────────────┐               │
          │ Trigger next PFF     │◄──────────────┘
          │ step when applicable │   after issue correction
          └──────────────────────┘