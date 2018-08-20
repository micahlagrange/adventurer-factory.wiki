```
$ cd adventurer-factory
```

Open app.yml and change whatever settings you need

```
$ gcloud app deploy app.yml
Services to deploy:

descriptor:      [/home/{you}/{your-project}/app.yml]
source:          [/home/{you}/{your-project}]
target project:  [{your-project}]
target service:  [default]
target version:  [20180819t230842]
target url:      [https://{your-project-thing}.appspot.com]


Do you want to continue (Y/n)?  y
```

... 10 minutes later ...

```
latest: digest: sha256:49c89a764bc89a766623fb098681bc89a769a76fa3b4aec89a76 size: 206
DONE

Updating service [default] (this may take several minutes)...⠶
```

Port should be 8080, see [this commit](https://github.com/micahlagrange/adventurer-factory/commit/d2542bb875266dca5d406365fac7e1b993c2dafe)