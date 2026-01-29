# DRS Question Step-1

## 🎯 Application layer topology
Application flow 

### 1. **Dependencies**
```
❓ Application Flow ve Dependency Topology
❓ API call GET-POST etc.

```

---

### 2. **MySQL Backup Alınıyor mu?**
```
❓ DB'nin appicationdaki önemi nedir? 

❓ Backup var mı? Günlük alınıyor ise RPO'ya etkisi
```

---

### 3. **Redis Ne İçin Kullanılıyor? Kritik mi?**
```
❓ Cache mi, session store mu, başka mı?
   → Cache ise: Data loss tolerable
   → Session ise: Data loss = user logout (kritik)

❓ Redis sentinel mı kullanılıyor? 
```

---

### 4. **RabbitMQ'da Queue Tipleri ve HA Durumu?**
```
❓ Quorum queues kullanılıyor mu?
   → Queues: ha_policy
   → Quorum queues: ha_policy:all olarak mı create edildi.

❓ Message loss kabul edilebilir mi?
   → Email/notification: Tolerable
   → Transaction/payment: INTOLERABLE

❓ HA policy var mı? 
```

---

### 5. **Application Dependency'ler Neler?**
```
❓ Startup sırası nedir?
   Örn: MySQL → Redis → RabbitMQ → Apps

❓ Hangi servis olmadan app çalışmaz?
   → MySQL mutlaka gerekli
   → Redis yoksa? 
   → RabbitMQ yoksa? 

❓ Servislerde healthcheck var mı?
```

---

### 6. **K8s Dışında Application var mı?**
```
❓ VM'de çalışan başka app var mı?
   → Legacy apps?
   → Cam software?

❓ K8s'teki app'ler VM servislerine nasıl bağlanıyor?
   → DNS ?
   → Direct IP?
```

---

### 7. **MinIO Data Volume ve Growth?**
```
❓ Toplam data: ? TB
❓ Günlük artış: ? GB/day
❓ Site replication var mı?
   ❌ YOK → Kurulacak
❌ Minio CE durum:
   https://github.com/minio/minio/commit/27742d469462e1561c776f88ca7a1f26816d69e2
   s3 bucket düşünülebilir, ürünlerin site to site replicationları var.
   
```

---

### 8. **Network: Bandwidth ve Latency?**
```
❓ DC arası bağlantı: Dedicated line mi VPN mi?
❓ Bandwidth: ? Mbps/Gbps
❓ Latency: ? ms (ping)
❓ Replication için yeterli mi?
```

---

### 9. **DR'da K8s Cluster Var mı?**
```
❓ DR K8s durumu:
   ❌ YOK → Kurulacak 

❓ GitOps kullanılıyor mu? (ArgoCD&GitLab)
   Çift site application deploy edilmeli her versiyon için
   ❌ YOK → Kurulacak
```

---

### 10. **DNS Failover Stratejisi?**
```
❓ DNS TTL ne kadar? (ideal: 60 sec)
❓ Failover otomatik mi manuel mi?
❓ Load balancer var mı?
   Citrix, F5 gibi bir ürünle site status ve DNS configuration yapılmalı.
   Primary site seçilebilir.
```

---

### 11. **Stateful Servisleri VM'e Taşıma Fikri?**
```
💡 ÖNERİMİZ:
   ✅ K8s → Sadece stateless apps
   ✅ VM → MySQL, Redis, RabbitMQ, MinIO

❓ Ekip bu yaklaşıma açık mı?
```

---

### 12. **Budget ve Resource Durumu?**
```
❓ VM provisioning için budget var mı?
   Tahmini: 15-20 VM (Primary + DR)

❓ Cross-DC network maliyeti doğacaktır.
```

---

### 13. **STS Memory&CPU Detayları ve Proda Etkisi**
```
→ Memory kullanımı: ? GB
→ CPU kullanımı: ? GB
```

---

### 14. **RabbitMQ Detayları**
```
→ Federation application logic'e uygun mu?
→ Yazılım detay
```

---

### 15. **Application Detayları**
```
→ Stateless mi gerçekten? Session nerede?
→ Microservice mi monolith mi?
```

---

### 16. **Kubernetes Kullanımı ve Production Incident Durumu?**
```
❓ Produ etkileyecek bir incident oldu mu?

❓ Kubernetes resource kullanımları ne durumda?

```

### 1. **RTO/RPO Hedefleri ve DR Strategy ne olmalı?**
```
❓ Maksimum kabul edilebilir downtime ne kadar?
   → 30 dakika? 2 saat? 1 gün?

❓ Maksimum kabul edilebilir data loss ne kadar?
   → Zero? 5 dakika? 1 saat?

❓ Aktif-Pasif/ Aktif-Aktif/ State Mirror
```
---

## 💡 Minio ve dış ürünler

```
→ K8s dışında başka application var mı? (Legacy apps?)
→ MinIO production'da stable mı? Incident yaşandı mı?
→ 1 yıl içinde data volume ne kadar artacak?
```

---


---

