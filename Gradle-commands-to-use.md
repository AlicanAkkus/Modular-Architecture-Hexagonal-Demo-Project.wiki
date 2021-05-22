**Build**
```
# Let gradle starts dockerized servers before integration tests

./gradlew clean build

# Starts dockerized servers independently before integration tests

./infra-setup.sh infra up
./gradlew clean build -PskipInfraSetup
./infra-setup.sh infra down
```
