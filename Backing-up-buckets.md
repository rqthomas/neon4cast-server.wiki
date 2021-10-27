`crontab -e`

add the following

```
0 0 * * * rsync -avzh /data/flare rqthomas@cascades1.arc.vt.edu:/groups/rqthomas_lab/flare_server > 'backup.log' 2>&1
```

