# Some useful techniques

## Load seed file in test

```rb
load "#{Rails.root}/db/seeds.rb"
```

or

```rb
Rails.application.load_seed
```

## SimpleForm::Use button tag for the submit button
- [https://github.com/plataformatec/simple_form/issues/814](https://github.com/plataformatec/simple_form/issues/814)

```slim
= f.button :button, "Update", class: "submit btn btn-success",
  data: { disable_with: "<i class='fa fa-spinner fa-spin'></i> Processing..." }
```