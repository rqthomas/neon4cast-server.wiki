```
docker pull minio/mc
docker run -it --entrypoint=/bin/sh minio/mc

mc alias set ecoforecast https://s3.flare-forecast.org <KEY> <PASSWORD>

mc mb ecoforecast/analysis
mc policy set download ecoforecast/analysis

mc mb ecoforecast/drivers
mc policy set download ecoforecast/drivers

mc mb ecoforecast/targets
mc policy set download ecoforecast/targets

mc mb ecoforecast/forecasts
mc policy set download ecoforecast/forecasts
```


