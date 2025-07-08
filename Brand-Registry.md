<!-- brand-registry.md — GitHub Wiki page -->

# Brand Registry
> **Canonical directory of organizations & brands participating in the Commerce Mesh Protocol (CMP).**  
> *“If every product feed is a voice, the Brand Registry is the caller-ID.”*

---

## 1 ▪ What & Why
| Without a Registry | Pain | How the Brand Registry Fixes It |
|---|---|---|
| **Spoofed / look-alike stores** | Agents can’t verify the real brand. | One signed URN per brand, linked to domain & logo. |
| **Duplicate IDs across feeds** | Search pollution, listing collisions. | Deterministic URNs under a CMP namespace prevent collisions. |
| **Repeated KYC for every node** | Onboarding friction. | KYB done **once**; credentials attach to the URN. |
| **Trapped reputation** | Reviews locked in one marketplace. | Reputation proofs travel with the brand ID. |

The registry is hosted on **GitHub** as a simple JSON array: [`registry/brands.json`](https://github.com/commercemesh/commercemesh/blob/main/registry/brands.json).

---

## 2 ▪ Schema Snapshot
```jsonc
{
  "@context": {
    "schema": "https://schema.org",
    "cmp": "https://schema.commercemesh.ai/ns#"
  },
  "@type": "Organization",
  "name": "Example Brand",
  "description": "Brief description of the organization",
  "url": "https://example.com",
  "logo": "https://example.com/logo.png",
  "identifier": {
    "@type": "PropertyValue",
    "propertyID": "cmp:orgId",
    "value": "urn:cmp:orgid:123e4567-e89b-12d3-a456-426614174000"
  },
  "brand": {
    "@type": "Brand",
    "name": "Example Brand",
    "logo": "https://example.com/logo.png",
    "identifier": "urn:cmp:brandid:987fcdeb-51a2-43d1-b456-789012345678"
  },
  "cmp:category": ["coffee", "roastery"],
  "cmp:productFeed": {
    "@type": "DataDownload",
    "contentUrl": "https://example.com/cmp/product-feed/index.json"
  }
}
```

### Required Fields
| Field | Type | Description |
|------------------|--------|---------------------------------------------------|
| `@type`          | string | Must be `"Organization"`                           |
| `name`           | string | Public display name                                |
| `description`    | string | One-line summary                                   |
| `url`            | string | Canonical domain                                   |
| `logo`           | string | Logo URL                                           |
| `brand`          | object | Nested **Brand** object with logo & identifier     |
| `cmp:category`   | array  | Business categories                                |
| `cmp:productFeed`| object | URL to your **ItemList** index                     |

## 3 ▪ Generate Your URNs

CMP uses **UUID v5** with a shared namespace  
`4c2d9653-e971-4093-8d5b-82da447c2e85`, so anyone can recreate & verify your ID.

```python
import uuid

CMP_NS = uuid.UUID("4c2d9653-e971-4093-8d5b-82da447c2e85")

def org_id(domain: str) -> str:
    return f"urn:cmp:orgid:{uuid.uuid5(CMP_NS, domain)}"

def brand_id(name: str) -> str:
    return f"urn:cmp:brandid:{uuid.uuid5(CMP_NS, name.lower())}"
```

## 4 ▪ How to Register (Fork & PR)

1. **Fork** `commercemesh/commercemesh`.  
2. **Add** your entry to `registry/brands.json`.  
3. **Submit** a pull request.  
4. **Manual review** checks JSON validity, live URLs, and URN generation.

### 5 ▪ Programmatic Access
```javascript
// Fetch all brands
const brands = await fetch(
  'https://cdn.jsdelivr.net/gh/commercemesh/commercemesh@main/registry/brands.json'
).then(r => r.json());

// Find by domain
const acme = brands.find(b => b.url.includes('acme.com'));
console.log(acme);
```

### 6 ▪ Keeping Your Entry Updated
Submit a new PR whenever your URL, logo, product feed, or certificates change.

### 7 ▪ FAQ
<details> <summary>Isn’t this just DNS with extra steps?</summary>
DNS proves domain ownership but carries no business metadata. CMP needs a portable identifier that outlives domains and hosts compliance payloads.

</details> <details> <summary>What if two brands merge?</summary>
Create a new URN for the merged entity and mark predecessors with status: "MERGED" to maintain history.

</details> <details> <summary>Can I delete my record?</summary>
No. Records can be deprecated but never removed, preserving auditability.

</details