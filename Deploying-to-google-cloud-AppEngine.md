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