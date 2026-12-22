# Skirmshop object store

Internal MinIO for Skirmshop, backed by `sauvage`. The repo, the app and the PVC
keep the name `skirmshop-drive-mirror` from the Google Drive mirror that lived
here until 2026-12-22 (INFRA-1722): Drive needs no copy on disk.

The stack uses:

- namespace `backup-hub`
- StorageClass `nfs-cold` (`sauvage:/srv/nfs/k8s-cold`)
- PVC `skirmshop-drive-mirror`
- internal MinIO service `skirmshop-drive-s3`
- LAN MinIO API and console routes for operators

This intentionally avoids Longhorn/ks5 disks. Velero skips this PVC
(`velero-fsb-volume-policy`, INFRA-1222).

## Deploy

```sh
kubectl apply -k /home/dibanez/k8s/k8s-skirmshop-drive-mirror-pocharlies/k8s
kubectl -n backup-hub get pvc,deploy,svc,job -l app.kubernetes.io/name=skirmshop-drive-mirror
```

ArgoCD tracks this repo from `deploy/prod`:

- repo: `https://github.com/pocharlies-org/k8s-skirmshop-drive-mirror-pocharlies`
- app: `skirmshop-drive-mirror`
- path: `k8s`
- destination namespace: `backup-hub`

CI renders `k8s/` with Kustomize and validates the resulting manifests on every
push and pull request.

## Internal S3

Cluster services can write to the LAN-only S3 endpoint:

- endpoint: `http://skirmshop-drive-s3.backup-hub.svc.cluster.local:9000`
- bucket: `skirmshop-drive`
- region: `us-east-1`
- addressing: path-style / MinIO-compatible
- Kubernetes Secret: `backup-hub/skirmshop-drive-s3-app`

Operators can inspect the same bucket from LAN/Tailscale:

- S3 API: `https://skirmshop-s3.e-dani.com`
- Console: `https://skirmshop-s3-console.e-dani.com`

The app Secret has also been copied to namespace `skirmshop` for store
workloads. Secrets are intentionally not stored in these manifests; recreate or
rotate them with `kubectl create secret generic ... --dry-run=client -o yaml |
kubectl apply -f -`.

After creating Secrets with `kubectl apply`, remove
`kubectl.kubernetes.io/last-applied-configuration` from those Secret objects so
the encoded payload is not retained in object annotations.

S3 credentials for the bucket consumers are the exception to the `kubectl`
flow above: each consumer has its own MinIO user and its own 1Password item
`skirmshop-drive-s3-<consumer>` (vault `k8s-pocharlies`), read into its
namespace by the `ClusterExternalSecret` of the same name
(`k8s/s3-consumer-externalsecrets.yaml`): affiliate, collections-tree, sii and
skirmbooks in `skirmshop`, socialmedia in `whatsapp-mcp` (the brain consumer in
`skirmshop-brain-prod` was retired with the Brain on SC-5827). Rotate one with `mc admin user add` on
skirmshop-drive-s3 plus `op item edit skirmshop-drive-s3-<consumer> ...`.
The shared `skirmshop-drive-s3-app` ClusterExternalSecret was retired on
24-09-2026; the item and `backup-hub/skirmshop-drive-s3-app` remain only for
`s3-bootstrap.yaml`.

The MinIO data directory is stored on the same Sauvage-backed PVC under
`/mirror/s3-data`. The bucket is no longer exported to Google Drive: the
`skirmshop-drive-s3-to-drive` CronJob (every 15 minutes to
`skirmshop/k8s-object-store`) was removed on 2026-10-03, and what it had copied
stays in Drive.

Use this for documents, generated files, imports, exports and other artifacts
that should be durable. It is not intended for hot databases or
high-IO application state.

See:

- `docs/s3-architecture.md` for the application contract and prefix standard.
- `docs/storage-audit-2026-06-07.md` for the first audit of Skirmbooks,
  socialmedia, video, Brain/RAG and Shopify plugin storage usage.
