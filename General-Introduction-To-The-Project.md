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