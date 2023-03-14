## Rclone image download

In this example, we are downloading images from a DHuS instance at `https://dhr3.cesnet.cz/`. Replace URLs accordingly.

1. Install the rclone tool according to the [manual](https://rclone.org/install/).
2. Get the bearer token for authentization.
    1. Go to the [EGI Checkin-in Token Portal](https://aai.egi.eu/token/).
    2. Click authorise and use either the instituitonal or social sign-in.
    3. After the sign-in a page with the token string should pop up. Click copy on the field with the Access token.
3. Run the following command: `rclone config file` to get the location of the config file.
4. Open the config file in your preferred editor and paste the following into the file:

```
[dh3]
type = http
url = https://dhr3.cesnet.cz/
headers = Authorization, Bearer [YOUR_ACCESS_TOKEN]
```

Where [YOUR_ACCESS_TOKEN] is the copied token from the Check-in Portal.

5. Finally to download an image run: 

``` 
rclone copy dh3:[image_endpoint] [destination_folder]
```

Where the [image_endpoint] is the part of the url after the https://dhr3.cesnet.cz and the [destination_folder] is the local folder to copy the file to.

As an example downloading an image from https://dhr3.cesnet.cz/odata/v1/Products('07497cdd-e443-41dc-a717-6bccfd681b50')/$value to the /tmp directory would look as follows:

```
rclone copy dh3:"data/v1/Products('07497cdd-e443-41dc-a717-6bccfd681b50')/\$value/" /tmp
```

### Supplying list of files to download

1. Create a file to with the paths of the files to download. So for the above shown case we could create for example `files.txt` file with following content:

```
# Lines starting with this symbol will be ignored
odata/v1/Products('07497cdd-e443-41dc-a717-6bccfd681b50')/$value
odata/v1/Products('17497cdd-e443-81dc-a717-6bccfd681b51')/$value
```

The filenames are the endpoints of the file similar as in the case above.

2. Run the rclone command:

```
rclone copy dh3:/ [destination_folder] --files-from [your_input_file] --no-traverse
```

In the case above downloading the two files specified in the `files.txt` to the /tmp directory would be:

```
rclone copy dh3:/ /tmp --files-from input.txt --no-traverse
```