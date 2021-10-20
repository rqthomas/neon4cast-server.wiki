Welcome to the neon4cast-server wiki!

Go to Godaddy.com (or domain service)

Add subdomains: https://www.godaddy.com/help/create-a-subdomain-4080



Set environment variable

export EFI=/flare

To restart

`docker-compose restart rstudio`

added shiny user to staff group.  (apparently we did that for rstudio user but not shiny user).  try now
12:08
(and I didn't install gsubfn manually on the shiny container, so we'll see if the new mechanism handles that...)


(once you install the minio client and add the server credentials, this is quick:
```
mc mb ecoforecast/analysis
mc policy set download ecoforecast/analysis

mc mb ecoforecast/drivers
mc policy set download ecoforecast/drivers

mc mb ecoforecast/
mc policy set download ecoforecast/forecasts
```