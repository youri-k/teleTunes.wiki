## Docker Setup
### Docker:
Googelt einfach wie man docker auf eurem System installiert.

### Docker-Compose installieren
https://docs.docker.com/compose/install/#prerequisites

## App installieren
zuerst clont das git-repo:
```
git@github.com:philipphoberg/teleTunes.git
cd teleTunes/webapp
```

Dann erstellt ein Docker image (wie ein eigenes OS-Image): Dabei werden alle dependecys aus der `package.json` gelesen. Wenn ihr die verändert müsst ihr diesen Schritt also wiederholen.
```
docker-compose build teletunes
```

und anschließend könnt ihr die app starten mit:
```
docker-compose up teletunes
```

wenn ihr wollt dass sie im hintergrund startet könnt ihr auch die `-d` Option ergänzen:
```
docker-compose up -d teletunes
```

