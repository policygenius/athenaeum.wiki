- Download the svg icon.
- Make a copy of the svg file.
- Gzip the copy (`gzip <filename>`)
- Rename the gzipped icon to \<name\>.svgz
- Upload svg and svgz to [Pg Static Assets](https://console.cloud.google.com/storage/browser/pg-static-assets) in Google cloud.
- Ensure you are in the `pg-shared-v1` project in Google Cloud
- Navigate to the `svg` bucket in the `pg-static-assets` bucket linked above.
- For the gzip file, Select "Edit Metadata" from the "options menu".
<img width="259" alt="Screen Shot 2019-09-18 at 1 32 31 PM" src="https://user-images.githubusercontent.com/819213/65171416-cf176d00-da18-11e9-999a-1481510c37d5.png">

- Set `Content-Encoding` to "gzip"
- Click on the public link to confirm that the icon displays properly.
