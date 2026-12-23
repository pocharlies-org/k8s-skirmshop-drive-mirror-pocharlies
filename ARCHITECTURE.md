# ARCHITECTURE — k8s-skirmshop-drive-mirror-pocharlies

Tronco: `main`, el que lee la Application `skirmshop-drive-mirror` (path `k8s`, destino `backup-hub`, `prune: false`).

[DECISION: INFRA-1175 (23-12-2026): el almacén de objetos canónico de Skirmshop es OVH Object Storage
(`https://s3.sbg.io.cloud.ovh.net`, región `sbg`, bucket `skirmshop-drive`). La MinIO `skirmshop-drive-s3` de sauvage se retira.]

- Aquí solo queda el PVC `skirmshop-drive-mirror` (`nfs-cold` de sauvage), hasta borrar sus datos.
- Cada consumidor lleva su usuario de OVH y su ExternalSecret en su propio repo.
- Los enlaces públicos y de LAN los sirve `objectstore-edge` (k8s-objectstore-edge-pocharlies).
- CI: `ci.yml` renderiza `k8s/` y lo valida con kubeconform.
