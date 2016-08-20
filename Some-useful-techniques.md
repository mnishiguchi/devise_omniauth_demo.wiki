# Some useful techniques

## Load seed file in test

```rb
load "#{Rails.root}/db/seeds.rb"
```

or

```rb
Rails.application.load_seed
```