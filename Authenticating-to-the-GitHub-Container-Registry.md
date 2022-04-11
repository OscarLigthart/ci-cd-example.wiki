Get a Personal Access Token (PAT) by following the [GitHub PAT instructions](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token#creating-a-token). 

**Important**: Select the `read:packages` scope for the token, with a duration not longer than **90 days**. **Deselect all other permissions** otherwise you might get problems with pulling the image.


Once you have it:

* Export your PAT as an environment variable
```
export CR_PAT=YOUR_TOKEN
```

* Export it permanently
```
echo "export $CR_PAT" >> /home/$USER/.bashrc
```


### Pulling an image
* Login to the Container Registry
```
echo $CR_PAT | docker login ghcr.io -u GITHUB_USERNAME --password-stdin
```

* Pull the desired image
```
docker pull IMAGE_NAME
```