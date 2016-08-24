- [http://guides.rubyonrails.org/testing.html](http://guides.rubyonrails.org/testing.html)
- [http://docs.seattlerb.org/minitest/](http://docs.seattlerb.org/minitest/)

## Spec-style MiniTest

- `minitest-rails` [docs](https://github.com/blowmage/minitest-rails)


`test_helper.rb`

```rb
require 'minitest/rails'
```

`config/application.rb`

```rb
# Let the generator generates spec style code.
config.generators do |g|
  g.test_framework :minitest, spec: true
end
```

## References 
- [Minitest でテスト、Rails のテスト (その1)](http://qiita.com/5t111111/items/5bb86896f85ac9cfc43f)