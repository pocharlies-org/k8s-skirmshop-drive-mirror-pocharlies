# Skirmshop object store (retired)

The MinIO `skirmshop-drive-s3` on `sauvage` was retired on 2026-12-23 (INFRA-1175). Its buckets live
in OVH Object Storage: `https://s3.sbg.io.cloud.ovh.net`, region `sbg`, path-style, same bucket names
(`skirmshop-drive`, `artifacts`, `facturas`, `personal-culturismo`, `omnivoice-assets`, `alphalink-backups`).
References `s3://skirmshop-drive/<key>` keep working: only the endpoint changed.

What is left here is the PVC `backup-hub/skirmshop-drive-mirror` (`nfs-cold`, PV with `Retain`), until its
data is deleted. Then this repo and its ArgoCD Application go too.

## Prefixes of `skirmshop-drive`

| Domain | Prefix |
| --- | --- |
| Skirmbooks invoices | `skirmbooks/invoicing/` |
| Accounting archive | `skirmbooks/accounting/archive/` |
| Incoming invoices | `invoices/incoming/` |
| Generated invoices | `invoices/generated/` |
| SII XML/PDF artifacts | `invoices/sii/` |
| Price lists | `price-lists/` |
| Catalog exports | `catalog/exports/` |
| Catalog/RAG source files | `catalog/rag/source/` |
| Catalog/RAG reports | `catalog/rag/reports/` |
| Generated images | `media/images/` |
| OpenClaw ephemeral images | `media/images/openclaw/ephemeral/` |
| OpenClaw legacy ephemeral images | `media/images/2026-06/openclaw-ephemeral-` |
| DGX Image Studio ephemeral images | `media/images/studio/ephemeral/` |
| Generated videos | `media/videos/` |
| Generated audio | `media/audio/` |
| Social media attachments | `socialmedia/attachments/` |
| Social media avatars | `socialmedia/avatars/` |
| Plugin-owned artifacts | `plugins/<plugin-name>/` |

Expiry rules live in the OVH bucket: `media/audio/` and the ephemeral image prefixes, 7 days; `clientes/`, 30 days.
