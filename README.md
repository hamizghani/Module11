# Module 11 - Deployment on Kubernetes

Repository ini berisi catatan refleksi dan Kubernetes manifest untuk tutorial Module 11: Deployment on Kubernetes.

## Tutorial: Hello Minikube

### Reflection

Sebelum `hello-node` diekspos sebagai Service, log aplikasi hanya menunjukkan proses awal container seperti HTTP server yang mulai berjalan pada port 8080 dan UDP server pada port 8081. Setelah Deployment diekspos dengan Service bertipe `LoadBalancer` dan diakses melalui `minikube service hello-node`, log aplikasi bertambah setiap kali ada request baru dari browser atau client. Ketika halaman dibuka beberapa kali, jumlah log request juga bertambah karena traffic dari luar cluster sudah diteruskan ke Pod melalui Service dan tunnel Minikube. Dengan kata lain, sebelum Service dibuat aplikasi sudah berjalan di dalam cluster, tetapi belum mudah diakses dari luar cluster; setelah Service dibuat, akses dari host lokal menghasilkan request nyata yang terlihat di log Pod.

Opsi `-n` pada command seperti `kubectl get pods,services -n kube-system` digunakan untuk memilih namespace Kubernetes tertentu. Tanpa opsi tersebut, `kubectl get` membaca resource dari namespace aktif, yang secara default biasanya bernama `default`. Resource yang dibuat pada tutorial seperti `hello-node` berada di namespace `default`, sedangkan komponen internal cluster seperti `coredns`, `metrics-server`, dan `kube-dns` berada di namespace `kube-system`. Karena namespace memisahkan resource secara logis, command dengan `-n kube-system` tidak menampilkan Pod atau Service yang dibuat eksplisit di namespace `default`.

## Tutorial: Rolling Update Deployment

### Manifest Files

Manifest utama untuk Spring Petclinic REST:

- `deployment.yaml`: Deployment `spring-petclinic-rest` dengan 4 replica, image `docker.io/springcommunity/spring-petclinic-rest:3.2.1`, dan strategi `RollingUpdate`.
- `service.yaml`: Service `LoadBalancer` untuk mengekspos aplikasi pada port 9966.

Manifest alternatif untuk strategi Recreate:

- `deployment-recreate.yaml`: Deployment dengan konfigurasi aplikasi yang sama, tetapi menggunakan strategi `Recreate`.
- `service-recreate.yaml`: Service pendamping untuk menjalankan manifest Recreate dari kondisi cluster kosong.

Untuk menjalankan versi rolling update:

```shell
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

Untuk menjalankan versi Recreate dari cluster kosong:

```shell
kubectl apply -f deployment-recreate.yaml
kubectl apply -f service-recreate.yaml
```

Jika ingin mengganti Deployment rolling update yang sudah ada menjadi Recreate, cukup apply `deployment-recreate.yaml` karena nama resource Deployment-nya sama.

### Reflection

Rolling Update mengganti Pod lama dengan Pod baru secara bertahap, sehingga sebagian replica lama masih dapat melayani request ketika replica baru sedang dibuat. Strategi ini cocok untuk aplikasi yang perlu tetap tersedia selama proses deployment karena Kubernetes mengontrol pergantian Pod sesuai parameter seperti `maxUnavailable` dan `maxSurge`. Recreate berbeda karena seluruh Pod lama dihentikan terlebih dahulu sebelum Pod versi baru dibuat. Strategi Recreate lebih sederhana, tetapi dapat menimbulkan downtime karena ada jeda ketika tidak ada Pod aplikasi yang siap melayani request. Recreate biasanya lebih masuk akal untuk aplikasi yang tidak bisa menjalankan dua versi berbeda pada waktu yang sama, misalnya karena migrasi data atau state yang tidak kompatibel.

Percobaan Recreate dapat dilakukan dengan mengubah bagian `strategy.type` pada Deployment menjadi `Recreate`, lalu menjalankan `kubectl apply -f deployment-recreate.yaml`. Setelah manifest diterapkan, `kubectl rollout status deployment/spring-petclinic-rest` dapat digunakan untuk memantau proses rollout. Saat image diperbarui, perilakunya berbeda dari Rolling Update karena ReplicaSet lama diturunkan sampai 0 terlebih dahulu, kemudian ReplicaSet baru dinaikkan. Dalam skenario ini, Service tetap ada, tetapi untuk beberapa saat tidak memiliki Pod ready sebagai endpoint. Setelah Pod baru selesai start dan ready, akses ke `/petclinic` kembali berjalan melalui Service yang sama.

Kubernetes manifest file bermanfaat karena konfigurasi deployment menjadi deklaratif, konsisten, dan mudah diulang. Saat deployment dilakukan manual dengan command seperti `kubectl create`, `kubectl expose`, `kubectl scale`, dan `kubectl set image`, hasil akhir cluster bergantung pada urutan command yang dijalankan dan lebih mudah terjadi perbedaan antar mesin. Dengan manifest, konfigurasi penting seperti jumlah replica, image, port, selector, dan strategi deployment tersimpan sebagai file yang bisa direview, di-commit, dan dipakai ulang. Penggunaan `kubectl apply -f` juga membuat setup lebih cepat direproduksi setelah cluster dihapus atau dibuat ulang. Manifest file terasa lebih aman untuk kerja tim karena perubahan infrastruktur dapat dilacak melalui Git seperti perubahan kode aplikasi.
