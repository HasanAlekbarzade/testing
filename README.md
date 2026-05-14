# GeoParkFinder Java Proof Code

This is actual runnable Java code for the GeoParkFinder thesis/testing proof.
It demonstrates the main system functions from the Testing and Evaluation chapter:

- User registration and login validation
- Nearby parking search using geographic distance
- Haversine geolocation calculation
- Parking occupancy update and validation
- Intelligent recommendation ranking
- Route travel-time estimation
- Automated proof tests

## Option 1: Run without Maven

```bash
cd geoparkfinder-java-proof
javac -d out src/main/java/com/geoparkfinder/*.java
java -cp out com.geoparkfinder.GeoParkFinderManualTest
java -cp out com.geoparkfinder.GeoParkFinderDemo
```

## Option 2: Run JUnit tests with Maven

```bash
mvn test
```

## Main files

- `ParkingZone.java` — parking entity/model
- `ParkingRepository.java` — sample parking dataset and nearby search
- `GeoUtils.java` — geolocation distance calculation
- `RecommendationService.java` — intelligent parking ranking
- `AuthService.java` — registration/login proof
- `RouteService.java` — route duration estimation
- `GeoParkFinderDemo.java` — executable demonstration
- `GeoParkFinderManualTest.java` — dependency-free proof tests
- `GeoParkFinderTest.java` — JUnit test version
