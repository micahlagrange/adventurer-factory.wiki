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
latest: digest: sha256:4983c52f140a22856623b090fa3b905bd57548681be7484b5c89a761caea43a6 size: 2206
DONE

Updating service [default] (this may take several minutes)...⠶
```

Port should be 8080, see [this commit](https://github.com/micahlagrange/adventurer-factory/commit/d2542bb875266dca5d406365fac7e1b993c2dafe)