# Implementierte Funktionen

1. Backend: CarController
a) Funktionale Verarbeitung mit Streams

``` Java
@Override
public void run(ApplicationArguments args) throws Exception {
    System.out.println("App Runner...");
    carRepository
        .save(new Car(0, "Dodge", "Challenger", 500));
    carRepository
        .findAll()
        .forEach(System.out::println); // Funktionale Iteration
}
```

Erklärung:
Hier wird die forEach-Methode eines Streams verwendet, um alle Autos aus dem Repository funktional zu verarbeiten. Anstelle von imperativen Schleifen (for/while) iteriert der Code direkt über die Ergebnisse und führt eine Aktion aus.

Warum spannend?
Es zeigt die Stärke der funktionalen Programmierung in Java 8+ durch Streams und Lambdas, um Code kompakt und leserlich zu gestalten.

b) Dynamisches Routing mit RESTful-Endpoints

``` Java
@GetMapping("cars/{id}")
public Car getACar(@PathVariable int id) {
    return new Car(id, "Ford", "Mustang", 450);
}
```

Erklärung:
Dieser Endpunkt nutzt einen dynamischen Pfadparameter ({id}), um ein Auto basierend auf der ID zu generieren oder (in der Realität) aus einer Datenbank zu laden.

Warum spannend?
Es zeigt, wie RESTful-APIs mit minimalem Boilerplate-Code in Spring Boot aufgebaut werden, und verdeutlicht die Flexibilität, die Annotationen wie @GetMapping bieten.

c) Funktionale Datenmanipulation im Delete-Endpunkt
``` Java
@DeleteMapping("cars/{id}")
public void deleteCar(@PathVariable int id) {
    if (carRepository.existsById(id)) {
        carRepository.deleteById(id);
        System.out.println("Car with ID " + id + " has been deleted.");
    } else {
        throw new IllegalArgumentException("Car with ID " + id + " does not exist.");
    }
}
```

Erklärung:
Hier wird geprüft, ob eine Entität existiert, bevor sie gelöscht wird. Es handelt sich um eine klare, funktionale Verarbeitung von Datenbankoperationen mit geeigneten Validierungen.

Warum spannend?
Die Methode zeigt einen einfachen und effektiven Umgang mit Datenbanken in einem CRUD-System und betont Best Practices bei der Fehlerbehandlung.

2. Frontend: page.js

a) Funktionale Filterung und Suche
``` Javascript
useEffect(() => {
    const filtered = cars.filter(
        (car) =>
            car.brand.toLowerCase().includes(searchField.toLowerCase()) ||
            car.model.toLowerCase().includes(searchField.toLowerCase()) ||
            car.horsePower.toString().includes(searchField)
    );
    setFilteredCars(filtered);
    setCurrentPage(1); // Zurück zur ersten Seite nach Suche
}, [searchField, cars]);
```

Erklärung:
Hier wird die filter-Funktion verwendet, um die angezeigten Autos auf Grundlage eines Suchfelds dynamisch zu aktualisieren.
Warum spannend?

Dies ist ein klassisches Beispiel für funktionale Programmierung in JavaScript. Die filter-Methode ermöglicht eine kompakte und effiziente Verarbeitung von Daten.

b) Sortieren mit funktionalen Operationen
``` Javascript

case "brandAsc":
    setFilteredCars(
        sortedCars.sort((c1, c2) => c1.brand.localeCompare(c2.brand))
    );
    break;
case "powerAsc":
    setFilteredCars(
        sortedCars.sort((c1, c2) => c1.horsePower - c2.horsePower)
    );
    break;
```

Erklärung:
Die sort-Funktion wird genutzt, um Autos dynamisch nach verschiedenen Kriterien wie Marke oder PS zu sortieren.
Warum spannend?

Sie zeigt die Stärke von JavaScript, komplexe Sortierlogiken mit rein funktionalen Methoden (wie sort) umzusetzen.

c) Zustand mit useState und dynamisches Laden mit useEffect
``` Javascript
useEffect(() => {
    buttonHandler();
}, []);
```

Erklärung:
Beim Laden der Komponente wird buttonHandler automatisch ausgeführt, um Daten vom Backend abzurufen und im Zustand zu speichern.
Warum spannend?

useEffect demonstriert die reaktive Programmierung in React, die asynchrone Datenabrufe und Benutzerinteraktionen elegant integriert.

Zusammenfassung der Highlights

Streams und funktionale Verarbeitung im Backend:
Zeigt moderne Java-Features wie Streams und forEach für sauberen, lesbaren Code.

Funktionale Filter- und Sortierlogik im Frontend:
Demonstriert die Nutzung von JavaScript-Funktionen wie filter und sort, um dynamisch auf Benutzerinteraktionen zu reagieren.

Reaktive Zustandshandhabung mit React-Hooks:
Veranschaulicht, wie Daten vom Backend geholt und in der UI dynamisch aktualisiert werden.