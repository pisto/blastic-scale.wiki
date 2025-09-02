Weight data is collected in three sinks:

## CSV on SD card

If a SD card is inserted and formatted correctly (MBR partition table, one fat16/32 partition), each weight operation will be appended to a file `DATA.CSV`. The CSV header is:

```csv
collectionPoint,collectorName,type,epoch,weight
```

## Official Precious Plastic upload form

Data is uploaded to [upload.preciousplastic.com](https://upload.preciousplastic.com/). By default this is off (see config value `config.submit.skipPPForm`).

## Custom Google Form

TODO [walkthrough on creating a form with the appropriate parameters and formatting]

