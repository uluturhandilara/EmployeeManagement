# Employee Management API

Çalışan (employee) kayıtlarını yönetmek için geliştirilmiş, Spring Boot tabanlı bir REST API. Çalışan ekleme, listeleme, güncelleme ve silme (CRUD) işlemlerini PostgreSQL veritabanı üzerinde gerçekleştirir.

## Kullanılan Teknolojiler

| Teknoloji | Sürüm / Not |
|---|---|
| Java | 21 |
| Spring Boot | 4.2.0 |
| Spring Web MVC | REST API katmanı |
| Spring Data JPA (Hibernate) | Veritabanı erişimi |
| PostgreSQL | Docker container üzerinde çalışır |
| Lombok | Getter, setter ve constructor kodlarını üretir |
| Maven | Bağımlılık yönetimi ve build (Maven Wrapper ile) |

## Mimari

Proje katmanlı mimari ile yazılmıştır. Her katmanın tek bir sorumluluğu vardır:

```
İstemci (Postman / Frontend)
        │  JSON (EmployeeDto)
        ▼
┌─────────────────────┐
│  Controller         │  HTTP isteklerini karşılar, cevabı döner
└─────────────────────┘
        │  EmployeeDto
        ▼
┌─────────────────────┐
│  Service            │  İş mantığı; DTO ↔ Entity dönüşümü (Mapper ile)
└─────────────────────┘
        │  Employee (Entity)
        ▼
┌─────────────────────┐
│  Repository         │  Veritabanı işlemleri (JpaRepository)
└─────────────────────┘
        │
        ▼
   PostgreSQL  →  employee_management tablosu
```

**Temel kural:** Entity (`Employee`) yalnızca Service ve Repository katmanları arasında dolaşır. Dış dünyaya (Controller ve istemci) her zaman `EmployeeDto` verilir. Böylece veritabanı yapısı API'nin dışına sızmaz ve API'de hangi alanların görüneceği DTO üzerinden kontrol edilir.

## Paket Yapısı

```
src/main/java/com/employee/employeemanagement
├── controller/
│   └── EmployeeController.java       # REST endpoint'leri (/api/employees)
├── dto/
│   └── EmployeeDto.java              # API'de taşınan veri modeli
├── entity/
│   └── Employee.java                 # Veritabanı tablosunu temsil eden JPA entity
├── exception/
│   └── ResourceNotFoundException.java# Kayıt bulunamadığında 404 dönen özel hata
├── mapper/
│   └── EmployeeMapper.java           # Entity ↔ DTO dönüşümleri
├── repository/
│   └── EmployeeRepository.java       # JpaRepository<Employee, Long>
├── service/
│   ├── EmployeeService.java          # İş mantığı arayüzü
│   └── impl/
│       └── EmployeeServiceImpl.java  # İş mantığının uygulaması
└── EmployeeManagementApplication.java
```

## Veri Modeli

### Entity: `Employee` → tablo `employee_management`

| Alan | Sütun | Tip | Kısıtlar |
|---|---|---|---|
| `id` | `id` | `Long` | Primary key, otomatik artan (`IDENTITY`) |
| `firstName` | `first_name` | `String` | Zorunlu, en fazla 50 karakter |
| `lastName` | `last_name` | `String` | Zorunlu, en fazla 50 karakter |
| `email` | `email` | `String` | Benzersiz (unique), en fazla 100 karakter |

### DTO: `EmployeeDto`

Entity ile aynı alanları taşır: `id`, `firstName`, `lastName`, `email`.

### Mapper: `EmployeeMapper`

- `mapToEmployeeDto(Employee)`: Veritabanından gelen entity'yi istemciye dönecek DTO'ya çevirir.
- `mapToEmployee(EmployeeDto)`: İstemciden gelen DTO'yu kaydedilecek entity'ye çevirir.

## İş Mantığı

Tüm işlemler `EmployeeServiceImpl` içinde yapılır:

| İşlem | Akış |
|---|---|
| **Çalışan ekleme** | DTO → Entity'ye çevrilir → `save()` ile kaydedilir → kaydedilen entity (artık `id`'si var) DTO olarak döner. |
| **ID ile getirme** | `findById()` ile aranır. Kayıt yoksa hata fırlatılır, varsa DTO olarak döner. |
| **Tümünü listeleme** | `findAll()` ile tüm kayıtlar alınır, stream ile her biri DTO'ya çevrilip liste olarak döner. |
| **Güncelleme** | Önce `findById()` ile kaydın var olduğu doğrulanır. Ardından `firstName`, `lastName` ve `email` yeni değerlerle güncellenip `save()` ile kaydedilir. |
| **Silme** | Önce kaydın var olduğu doğrulanır, sonra `deleteById()` ile silinir. |

## API Endpoint'leri

Temel adres: `http://localhost:8080/api/employees`

| Metot | URL | Açıklama | Başarılı Cevap |
|---|---|---|---|
| `POST` | `/api/employees` | Yeni çalışan ekler | `201 Created` + eklenen çalışan |
| `GET` | `/api/employees/{id}` | ID'ye göre çalışan getirir | `200 OK` + çalışan |
| `GET` | `/api/employees` | Tüm çalışanları listeler | `200 OK` + çalışan listesi |
| `PUT` | `/api/employees/{id}` | Çalışanı günceller | `200 OK` + güncel çalışan |
| `DELETE` | `/api/employees/{id}` | Çalışanı siler | `204 No Content` |

### Örnek istek: Çalışan ekleme

```http
POST /api/employees
Content-Type: application/json

{
  "firstName": "Ayşe",
  "lastName": "Yılmaz",
  "email": "ayse.yilmaz@example.com"
}
```

Cevap (`201 Created`):

```json
{
  "id": 1,
  "firstName": "Ayşe",
  "lastName": "Yılmaz",
  "email": "ayse.yilmaz@example.com"
}
```

## Kurulum ve Çalıştırma

### 1. PostgreSQL'i Docker ile başlat

İlk kurulumda (yalnızca bir kez):

```bash
docker run --name employee-postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=employee_db \
  -p 5432:5432 \
  -v employee-pgdata:/var/lib/postgresql/data \
  -d postgres:17
```

Sonraki her çalıştırmada:

```bash
docker start employee-postgres
```

### 2. Ortam değişkenlerini ayarla

Veritabanı bilgileri koda yazılmaz. Proje kök dizinindeki `.env` dosyasından okunur. Bu dosya `.gitignore` içinde olduğu için GitHub'a gönderilmez.

Proje kök dizininde bir `.env` dosyası oluştur:

```properties
DB_URL=jdbc:postgresql://localhost:5432/employee_db
DB_USERNAME=postgres
DB_PASSWORD=postgres
```

`application.yaml` bu değerleri şu şekilde okur:

```yaml
spring:
  config:
    import: optional:file:.env[.properties]
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
```

### 3. Uygulamayı başlat

```bash
./mvnw spring-boot:run
```

Ya da IntelliJ'de `EmployeeManagementApplication` sınıfını Run ile çalıştır.

Uygulama `http://localhost:8080` adresinde ayağa kalkar. `ddl-auto: update` ayarı sayesinde `employee_management` tablosu ilk açılışta otomatik oluşturulur.

### 4. Tabloyu kontrol et (isteğe bağlı)

```bash
docker exec -it employee-postgres psql -U postgres -d employee_db
```

```sql
\dt
\d employee_management
SELECT * FROM employee_management;
```

## Geliştirme Notları

- **Şema yönetimi:** `ddl-auto: update` yeni alanları tabloya ekler, ancak Entity'den silinen ya da adı değişen alanları veritabanından silmez. İleride şema değişikliklerini Flyway veya Liquibase ile yönetmek planlanabilir.
- **Hata yönetimi:** `ResourceNotFoundException` sınıfı (404 Not Found) oluşturuldu. Ancak Service katmanı şu an kayıt bulunamadığında genel `RuntimeException` fırlatıyor ve bu durumda API `500` dönüyor. Bir sonraki adımda Service içinde `ResourceNotFoundException` kullanılarak doğru `404` cevabı döndürülecek.

## Yapılacaklar

- [ ] Service katmanında `ResourceNotFoundException` kullanmak
- [ ] İstek doğrulaması (`@Valid`, `@NotBlank`, `@Email`)
- [ ] Global hata yönetimi (`@ControllerAdvice`)
- [ ] Unit ve integration testleri
- [ ] Flyway ile veritabanı migration
- [ ] `docker-compose.yml` ile tek komutla kurulum
