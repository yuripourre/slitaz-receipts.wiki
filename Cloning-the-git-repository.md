Cloning a git repo (using https) will give you the following message: 

```bash 
    fatal: unable to access 'https://github.com/yuripourre/slitaz-receipts.git/': 
SSL certificate problem: unable to get local issuer certificate
```

You must disable SSL verification
```bash 
    git config --global http.sslVerify false
```

Then you can clone the repository.