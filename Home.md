Welcome to the neon4cast-server wiki!

Go to Godaddy.com (or domain service)

Add subdomains: https://www.godaddy.com/help/create-a-subdomain-4080

You'll point all the subdomains to {public IP address}, Caddy will handle figuring out which container to talk to by the subdomain it sees in the request, it's quite nice!

Caddy (in this context) is being used as a reverse proxy, it sits on port 80 and 443 and waits for requests, then as requests come in, it looks at the details and routes them accordingly to backend services.  Details of the routing are in https://github.com/eco4cast/neon4cast-server/blob/master/config/Caddyfile and information on what the directives mean can be found in the Caddy docs https://caddyserver.com/docs/caddyfile

Use the /data folder for anything you're mounting into the container, you own that directory and it has 1TB of storage mounted.

I dropped a very basic example using the data directory into the folder compose-example in your home directory.

Named volumes will also be stored on /data if you want to use those instead https://docs.docker.com/compose/compose-file/compose-file-v3/#volumes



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