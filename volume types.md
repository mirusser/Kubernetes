a compact cheat sheet of the volume types you’ll use most often in a Deployment’s Pod template. In a Deployment, volumes go under `spec.template.spec.volumes`, and containers attach them with `volumeMounts`.

## 1) `emptyDir`
**What it is:** a fresh, empty directory created when the Pod is scheduled to a node. All containers in the Pod can share it. It is deleted when the Pod is removed from that node.

**Use it for:** temp files, caches, or sharing files between containers.
```yaml
spec:  
  template:  
    spec:  
      volumes:  
        - name: workdir  
          emptyDir: {}  
      containers:  
        - name: app  
          image: busybox  
          volumeMounts:  
            - name: workdir  
              mountPath: /work
```

## 2) `configMap`
**What it is:** mounts ConfigMap data as files in a directory inside the container.

**Use it for:** non-secret (plain) configuration.
```yaml
spec:  
  template:  
    spec:  
      volumes:  
        - name: app-config  
          configMap:  
            name: my-config  
      containers:  
        - name: app  
          image: busybox  
          volumeMounts:  
            - name: app-config  
              mountPath: /etc/config
```

If `my-config` has a key `app.yaml`, the container will typically see `/etc/config/app.yaml`.

## 3) `secret`
**What it is:** mounts Secret data as files. Secret volumes are read-only and intended for sensitive data.

**Use it for:** passwords, tokens, certificates.
```yaml
spec:  
  template:  
    spec:  
      volumes:  
        - name: app-secret  
          secret:  
            secretName: my-secret  
      containers:  
        - name: app  
          image: busybox  
          volumeMounts:  
            - name: app-secret  
              mountPath: /etc/secret
```

## 4) `downwardAPI`
**What it is:** exposes Pod metadata or selected fields as files inside the container.

**Use it for:** letting the app know its own Pod name, namespace, labels, annotations, or resource info.
```yaml
spec:  
  template:  
    spec:  
      volumes:  
        - name: podinfo  
          downwardAPI:  
            items:  
              - path: "pod-name"  
                fieldRef:  
                  fieldPath: metadata.name  
      containers:  
        - name: app  
          image: busybox  
          volumeMounts:  
            - name: podinfo  
              mountPath: /etc/podinfo

```

This makes the Pod name available in `/etc/podinfo/pod-name`.

## 5) `projected`
**What it is:** combines multiple sources into one mounted directory. Kubernetes documents projected sources including `secret`, `downwardAPI`, `configMap`, `serviceAccountToken`, `clusterTrustBundle`, and `podCertificate`.

**Use it for:** one `/etc/config` directory containing config + secrets + metadata.
```yaml
spec:  
  template:  
    spec:  
      volumes:  
        - name: all-in-one  
          projected:  
            sources:  
              - configMap:  
                  name: my-config  
              - secret:  
                  name: my-secret  
      containers:  
        - name: app  
          image: busybox  
          volumeMounts:  
            - name: all-in-one  
              mountPath: /etc/config
```

## 6) `persistentVolumeClaim`

**What it is:** mounts storage requested through a PVC. This is the normal way to attach persistent storage to Pods.

**Use it for:** databases, uploads, anything that must survive Pod replacement.
```yaml
spec:  
  template:  
    spec:  
      volumes:  
        - name: data  
          persistentVolumeClaim:  
            claimName: my-pvc  
      containers:  
        - name: app  
          image: nginx  
          volumeMounts:  
            - name: data  
              mountPath: /data
```

## 7) `hostPath`
**What it is:** mounts a file or directory from the Kubernetes node’s filesystem into the Pod. The official docs warn about security risks and recommend avoiding it when possible.

**Use it for:** special node-level integrations only.
```yaml
spec:  
  template:  
    spec:  
      volumes:  
        - name: host-logs  
          hostPath:  
            path: /var/log  
            type: Directory  
      containers:  
        - name: app  
          image: busybox  
          volumeMounts:  
            - name: host-logs  
              mountPath: /host-logs
```

## 8) `nfs`
**What it is:** mounts an existing NFS share into the Pod.

**Use it for:** shared network storage across multiple Pods.
```yaml
spec:  
  template:  
    spec:  
      volumes:  
        - name: shared-nfs  
          nfs:  
            server: 10.0.0.10  
            path: /exports/app  
      containers:  
        - name: app  
          image: busybox  
          volumeMounts:  
            - name: shared-nfs  
              mountPath: /shared
```

## 9) `local`
**What it is:** node-local storage represented through a local PersistentVolume. It is tied to a specific node.

**Use it for:** fast local disk where node affinity is acceptable.

You usually consume it through a PVC, so your Deployment YAML often still looks like the `persistentVolumeClaim` example above. The `local` part is usually defined in the PersistentVolume, not inline in the Deployment.

## 10) `csi`
**What it is:** a volume provided by a CSI driver, which is Kubernetes’ standard storage plugin system.

**Use it for:** vendor/cloud storage integrations.
```yaml
spec:  
  template:  
    spec:  
      volumes:  
        - name: csi-vol  
          csi:  
            driver: example.csi.driver  
            volumeAttributes:  
              foo: bar  
      containers:  
        - name: app  
          image: busybox  
          volumeMounts:  
            - name: csi-vol  
              mountPath: /csi-data
```


Exact fields depend on the CSI driver you use.

## 11) `ephemeral`
**What it is:** a generic ephemeral volume created for the Pod from an inline `volumeClaimTemplate`. It follows the Pod lifetime, but still uses normal storage provisioning features.

**Use it for:** temporary per-Pod storage with StorageClass features.
```yaml
spec:  
  template:  
    spec:  
      volumes:  
        - name: scratch  
          ephemeral:  
            volumeClaimTemplate:  
              spec:  
                accessModes: [ "ReadWriteOnce" ]  
                resources:  
                  requests:  
                    storage: 1Gi  
      containers:  
        - name: app  
          image: busybox  
          volumeMounts:  
            - name: scratch  
              mountPath: /scratch
```

## 12) `image`
**What it is:** mounts files from an OCI image or artifact as a read-only volume. The current docs list this as stable in Kubernetes v1.36.

**Use it for:** shipping static read-only assets separately from the main container image.
```yaml
spec:  
  template:  
    spec:  
      volumes:  
        - name: assets  
          image:  
            reference: quay.io/example/assets:latest  
      containers:  
        - name: app  
          image: nginx  
          volumeMounts:  
            - name: assets  
              mountPath: /usr/share/assets  
              readOnly: true
```


---

## Fast decision guide

Use:
- `emptyDir` for temporary shared Pod-local data.
- `configMap` for plain config.
- `secret` for sensitive config.
- `projected` when you want multiple config-like sources in one folder.
- `persistentVolumeClaim` for durable app data.
- `hostPath` only for special node access.
- `nfs` for shared network files.
- `ephemeral` when you want temporary storage but with storage-class-backed provisioning.