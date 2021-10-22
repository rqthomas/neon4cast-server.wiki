In your home directory

```
mkdir ~/eco4cast

## Clone over the repos, if they do not yet exist
cd ~/eco4cast
git clone https://github.com/rqthomas/neon4cast-server
cd ~/eco4cast/neon4cast-server
echo "MINIO_ACCESS_KEY=flare" > config/minio_env.sh
echo "MINIO_SECRET_KEY=<insert>" >> config/minio_env.sh
echo "PASSWORD=<insert>" > config/rstudio_env.sh
echo "root=TRUE" >> config/rstudio_env.sh
echo "S3BASE=/data/flare" > .env


cd ~/eco4cast
git clone https://github.com/eco4cast/neon4cast-shiny


mkdir ~/eco4cast/rstudio
#cd ~/eco4cast/scripts
## rsync'd these over fow now


## Make sure DNS mapping is up-to-date first
## Now we're ready to bring up the server!
cd ~/eco4cast/neon4cast-server
docker build -t eco4vast/cron .
docker-compose up -d
```