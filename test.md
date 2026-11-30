
```powershell
kubectl create namespace snap-test
```
```powershell
@"
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: snap-test-pvc
  namespace: snap-test
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: default
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: snap-test-pod
  namespace: snap-test
spec:
  containers:
  - name: pause
    image: mcr.microsoft.com/oss/kubernetes/pause:3.6
    volumeMounts:
    - mountPath: /data
      name: data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: snap-test-pvc
"@ | kubectl apply -f -
```
I used `mcr.microsoft.com`, which your dev Azure Policy allows (`allowed_registries` in the dev conf). The pod is needed because a disk is only created and attached once something uses the claim.

**4. Wait until the claim is `Bound` and the pod is `Running`**
```powershell
kubectl get pvc,pod -n snap-test
```


