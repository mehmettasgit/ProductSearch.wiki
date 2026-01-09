**Projenin amacı / akış**
Kullanıcı /api/products/search endpoint’ine query param’larla gelir → ProductService.search(...) çalışır → filtreler ProductSpecifications ile dinamik olarak birleşir → ProductRepository.findAll(spec, pageable) ile DB’den page’li sonuç döner → entity → ProductResponse DTO’ya map edilir.

**Project purpose / flow**
The user sends a request to the /api/products/search endpoint with query parameters → ProductService.search(...) is executed → filters are dynamically combined using ProductSpecifications → paginated results are fetched from the database via ProductRepository.findAll(spec, pageable) → entities are mapped to ProductResponse DTOs and returned.

**DataLoader (CommandLineRunner)**
DataLoader uygulama ayağa kalkınca örnek verileri DB’ye basıyor.

* CommandLineRunner ne işe yarar?

CommandLineRunner, Spring Boot uygulaması ayağa kalktıktan hemen sonra otomatik olarak çalışan bir arayüzdür.
Yani:
Spring context hazır olur
Bean’ler yüklenir
Uygulama başlar
run() metodu bir kere ve her restart'ta çalışır

Production ortamda:
Ya kapatılır
Ya @Profile("dev") ile sadece dev’de çalıştırılır
Alternatif:
ApplicationRunner (argümanları daha structured alır)

**DataLoader (CommandLineRunner)**
“The DataLoader inserts sample data into the database when the application starts.”

* What does CommandLineRunner do?
CommandLineRunner is an interface that runs automatically right after a Spring Boot application starts.

That means:
The Spring context is initialized
Beans are loaded
The application starts
The run() method is executed once and on every restart.
In a production environment:
It is either disabled, or
Restricted to run only in the dev profile using @Profile("dev")
Alternative:
ApplicationRunner (it handles application arguments in a more structured way)

**Entity**
Önemli noktalar:
@ManyToOne(fetch = LAZY) ile Brand ve Category bağlı
ProductStatus enum (ACTIVE, PASSIVE)

**Entity**
Key points:
Brand and Category are associated using @ManyToOne(fetch = LAZY)
ProductStatus is an enum (ACTIVE, PASSIVE)

Repository katmanı ve kritik detay: N+1 önleme
@EntityGraph(attributePaths = {"brand", "category"})
Page<Product> findAll(Specification<Product> spec, Pageable pageable);

* N+1 Problem
LAZY ilişkilerde, ana entity çekilirken ilişkili entity’ler hemen yüklenmez.
Örnek:
1 tane Product listesi çekilir → 1 sorgu
Her Product için ayrı ayrı Brand ve Category çağrılır → N tane ek sorgu
Toplam:
1 + N sorgu → N+1 problemi
Somut örnek:
10 ürün varsa
1 sorgu: ürünleri getir
10 sorgu: her ürünün brand/category’si
→ 11 sorgu çalışır
Neden kötü?
Gereksiz DB sorguları
Performans düşer
Prod ortamda ciddi yavaşlık yapar
N+1 problemi, LAZY yüklenen ilişkiler nedeniyle ana entity listesi çekildikten sonra her kayıt için ek sorguların çalışmasıdır.

* N+1 Problem
In LAZY relationships, related entities are not loaded immediately when the main entity is fetched.
Example:
A list of Product entities is fetched → 1 query
For each Product, Brand and Category are fetched separately → N additional queries
Total:
1 + N queries → N+1 problem
Concrete example:
If there are 10 products:
1 query: fetch products
10 queries: fetch brand/category for each product
→ 11 queries executed
Why is it bad?
Unnecessary database queries
Performance degradation
Can cause serious slowdowns in production environments

**Specification**

ProductSpecifications her filtre için bir Specification<Product> döndürür.
Filtre parametresi null ise null döndürür → Spring Data JPA bunu “bu filtreyi uygulama” gibi değerlendirir.
Uygulanan filtreler:
q → name contains (case-insensitive)
brandId, categoryId
minPrice, maxPrice (gte/lte)
inStock
true → stock > 0
false → stock == 0
minRating, maxRating
status (ACTIVE/PASSIVE)
İhtiyaca göre parametre verildiğinde filtre devreye giriyor, verilmezse devreden çıkıyor.
hasBrandId / hasCategoryId şu an root.get("brand").get("id") yapıyor. Bu bazı durumlarda implicit join yaratır; istersen açık join ile yazılabilir ama bu hali de çoğu projede kabul edilir.

**Specification**

ProductSpecifications returns a Specification<Product> for each filter.
If a filter parameter is null, it returns null → Spring Data JPA treats this as “do not apply this filter.”
Applied filters:
q → name contains (case-insensitive)
brandId, categoryId
minPrice, maxPrice (gte / lte)
inStock
true → stock > 0
false → stock == 0
minRating, maxRating
status (ACTIVE / PASSIVE)
Filters are activated only when the corresponding parameter is provided; if not, they are skipped.
hasBrandId / hasCategoryId currently use root.get("brand").get("id").
This can create an implicit join in some cases; it can be rewritten using an explicit join if needed, but this approach is commonly accepted in many projects.